# HoloChatStats Architecture

This page describes the production architecture of the AWS-native
HoloChatStats rewrite. The application uses AWS APIs and service boundaries,
but production currently runs on a single self-hosted machine through the
Floci AWS emulator.

## Design goals

- Replace permanently running application containers with AWS-style managed
  services and event-driven workers.
- Keep deployment reproducible and idempotent through GitHub Actions.
- Process YouTube chat history in strict calendar-month order.
- Make interrupted downloads and ingestion safe to resume.
- Publish a month only when the system has evidence that it is complete.
- Keep the public application available while ETL work is running.
- Preserve a LAN-only administrative surface.

## System diagram

```mermaid
flowchart LR
    User[Public visitor]
    Operator[LAN operator]
    GitHub[GitHub repository]
    Actions[Self-hosted GitHub Actions runner]
    Cloudflare[Cloudflare Tunnel]

    subgraph Host[Production Docker host]
        Floci[Floci AWS API edge]

        subgraph Presentation[Presentation tier]
            Frontend[ECS task: nginx and React SPA]
            Web[EC2 guest: Flask analytics API]
            Eri[EC2 guest: Eri FastAPI service]
            Admin[API Gateway: admin Lambda]
        end

        subgraph Pipeline[Event-driven ETL]
            Events[EventBridge schedules]
            Discover[discover Lambda]
            ScanQ[SQS scan queue]
            Scan[scan Lambda]
            DownloadQ[SQS download queue]
            Download[download Lambda]
            IngestQ[SQS ingest queue]
            Ingest[ingest Lambda]
            Merge[merge Lambda]
            Refresh[refresh Lambda]
            Reap[reaper Lambda]
            DLQ[Dead-letter queues]
        end

        subgraph Data[Data services]
            RDS[(RDS PostgreSQL 16 and pgvector)]
            Redis[(ElastiCache-compatible Valkey)]
            Raw[(S3 raw chat parts)]
            Config[(S3 configuration and deployment artifacts)]
            Secrets[Secrets Manager]
            Params[SSM Parameter Store]
        end
    end

    YouTube[YouTube APIs and chat replay]
    OpenRouter[OpenRouter-compatible LLM API]
    Shop[Hololive Shop]

    GitHub --> Actions --> Floci
    User --> Cloudflare --> Frontend
    Operator -->|private network only| Frontend
    Frontend -->|/api and /socket.io| Web
    Frontend -->|/llm| Eri
    Frontend -->|/admin| Admin

    Events --> Discover --> ScanQ --> Scan
    Scan --> YouTube
    Scan --> RDS
    Scan --> DownloadQ --> Download
    Download --> YouTube
    Download --> Raw
    Download --> IngestQ --> Ingest --> RDS
    Events --> Merge --> RDS
    Events --> Refresh --> RDS
    Events --> Reap --> RDS
    Reap --> DownloadQ
    ScanQ -. failed messages .-> DLQ
    DownloadQ -. failed messages .-> DLQ
    IngestQ -. failed messages .-> DLQ

    Web --> RDS
    Web --> Redis
    Eri --> Web
    Eri --> RDS
    Eri --> Redis
    Eri --> OpenRouter
    Eri --> Shop
    Admin --> RDS
    Admin --> Floci
    Floci --> Secrets
    Floci --> Params
    Floci --> Config
```

All emulated services share the `chat-ingest_default` Docker network. Floci
uses the host Docker socket to launch the containers that implement Lambda,
RDS, ElastiCache, EC2, and ECS resources.

## Request path

The frontend is a React/Vite single-page application served by nginx from an
ECS task. Its container binds host port 80, which is the origin used by
cloudflared.

nginx is also the application gateway:

| Path | Destination | Notes |
| --- | --- | --- |
| `/` | React SPA | Static assets and client-side routes |
| `/api/` | Flask API | Analytics and supporting data |
| `/socket.io/` | Flask API | Live site-metrics WebSocket transport |
| `/llm/` | Eri FastAPI service | Chat, quota, health, and generated charts |
| `/admin/` | API Gateway/admin Lambda | Allowed only from loopback or RFC 1918 LAN addresses |

The Flask API and Eri run on the same emulated EC2 guest on separate ports.
During deployment, the provisioner discovers Floci's host-forwarded ports,
health-checks both services, and publishes only verified backend addresses to
the frontend task definition.

## ETL flow

```mermaid
flowchart TD
    Tick[EventBridge discovery tick]
    Gate{Paused or pipeline above backpressure threshold?}
    Fanout[Enqueue eligible active channels]
    Playlist[Scan uploads playlist]
    Known[Upsert videos and pending jobs]
    Sweep{Discovery sweep drained?}
    Oldest[Select oldest unfinished month]
    One[Acquire single-download advisory lock]
    Replay[Read chat replay pages]
    Parts[Write gzip JSONL parts to S3]
    Checkpoint[Commit continuation and heartbeat]
    Parse[Parse and aggregate messages]
    Route{Month already merged?}
    Stage[(user_data_current)]
    Live[(user_data)]
    Close{Month-close gates satisfied?}
    Publish[Atomic monthly merge]
    Derived[Refresh summaries and materialized views]
    Cache[Invalidate affected Redis caches]

    Tick --> Gate
    Gate -->|yes| Tick
    Gate -->|no| Fanout --> Playlist --> Known --> Sweep
    Sweep -->|no| Playlist
    Sweep -->|yes| Oldest --> One --> Replay --> Parts --> Checkpoint
    Checkpoint -->|more pages or Lambda budget exhausted| One
    Checkpoint -->|complete| Parse --> Route
    Route -->|open or unpublished month| Stage
    Route -->|late data for finalized month| Live
    Stage --> Close
    Close -->|not ready| Tick
    Close -->|ready| Publish --> Derived --> Cache
    Live --> Derived
```

### 1. Discovery

`discover` runs every two hours. It imports channel additions and name/group
updates from `channels.json`, applies configured concurrency, checks pipeline
backpressure, and sends one scan message per eligible active channel.

`scan` walks the channel's uploads playlist newest-first. A completed scan
updates `channel_watermarks`; an interrupted scan checkpoints its page token
without advancing that successful watermark. Ordinary discovery uses a
configurable lookback window so recently live streams are revisited.

Replay-dependent skipped videos on the first playlist page are reconsidered.
This bounded late-arrival check can recover a replay that YouTube publishes
after the original scan without repeatedly walking channel history. Removed
or deleted videos remain terminal.

### 2. Month-ordered dispatch

Discovery creates database jobs but does not directly enqueue downloads. The
dispatcher waits for the current scan sweep to drain and then selects the
oldest month containing unfinished work. Only that month is released to the
download queue. Download and ingest workers independently recheck the active
month, protecting ordering from stale or manually inserted queue messages.

The production backlog floor is `2026-07-01 00:00:00 UTC`.

### 3. Resumable download

Only one chat replay is downloaded at a time. Reserved Lambda concurrency and
a PostgreSQL advisory lock both enforce this limit.

The downloader writes batches to S3 as gzip-compressed JSON Lines. After an
object is durable, it commits the next YouTube continuation token, part count,
message count, offset, and heartbeat to `ingest_jobs`. If the Lambda nears its
runtime limit, it re-enqueues itself and resumes from the last durable token.
The continuation is never advanced for messages that exist only in memory.

### 4. Ingestion and staging

The ingest worker reads each raw part, classifies message text, derives
membership state, and aggregates to one row per user/video observation. It
upserts users, analytics rows, video status, and job completion in one database
transaction.

Unpublished months go to `user_data_current`. Finalized months reside in
`user_data`. The `user_data_all` view unions both, so readers can see in-progress
data without depending on its physical location.

### 5. Month publication

A closed month is eligible for publication only when:

1. The UTC month has ended and `merge_grace_hours` has elapsed (24 hours by
   default).
2. Every known job whose video ended in that month is `done` or `skipped`.
3. Failed jobs have been resolved, unless the explicit
   `merge_ignore_failed` override is enabled.
4. Every active channel has completed a successful scan after month end.

A channel does not need to stream during the month or at the boundary. It only
needs a successful post-boundary scan. An inactive channel is excluded from the
barrier.

Publication is a transactional delete-from-staging/upsert-into-live operation.
It records the result in `monthly_merge_state`, rebuilds the monthly membership
summary, invalidates rolling and newly finalized cache keys, and requests a
low-priority cache-warming pass.

Late data for a finalized month is written directly to the live table. A
durable marker asks the scheduled refresh job to rebuild derived datasets and
invalidate that month's otherwise permanent analytics caches.

## Job lifecycle and recovery

```mermaid
stateDiagram-v2
    [*] --> pending: discovered
    pending --> downloading: worker lease acquired
    downloading --> pending: checkpoint or retry
    downloading --> downloaded: replay complete
    downloaded --> ingesting: ingest transaction starts
    ingesting --> done: database commit
    pending --> skipped: replay permanently unavailable
    downloading --> skipped: permanent replay error
    downloading --> failed: retry limit reached
    ingesting --> failed: parse or database error
    failed --> pending: operator or automatic repair
    done --> [*]
    skipped --> pending: first-page late replay recovered
```

The reaper runs every five minutes. It uses database heartbeats and lease IDs
to recover workers lost to restarts, out-of-memory termination, expired queue
visibility, or abandoned messages. Lease fencing prevents an old worker from
committing after a replacement has taken ownership. Queues have dead-letter
queues for messages that repeatedly fail delivery.

## Data services

### PostgreSQL

Floci RDS runs PostgreSQL 16 from `pgvector/pgvector:pg16`. PostgreSQL is the
authority for channel inventory, job state, publication state, normalized
analytics, summaries, forecasts, and Eri's vector indexes. Schema changes are
ordered SQL migrations protected by an advisory lock.

### S3

- `chat-ingest-raw-chat` stores resumable raw chat parts. Objects expire after
  90 days.
- `chat-ingest-config` stores channel/news configuration, Lambda artifacts,
  and web/LLM deployment bundles.
- `chat-ingest-frontend` supports frontend bootstrap/image workflows.

### Redis-compatible cache

Analytics responses are cached without TTLs. A finalized month's qualified
keys are treated as immutable, while rolling aggregates are invalidated when a
new month is published. Late corrections explicitly invalidate the affected
month. Operational keys—LLM quotas, traffic metrics, locks, and similar
state—may expire because their time bounds are part of their semantics.

## Scheduled work

| Task | Schedule | Responsibility |
| --- | --- | --- |
| Discovery | Every 2 hours | Channel fan-out, backpressure, dispatcher kick |
| Reaper | Every 5 minutes | Recover stalled downloads and ingests |
| Refresh | Daily at 09:30 UTC | Refresh materialized views and late-month corrections |
| Merge | Daily at 10:15 UTC | Evaluate and publish eligible closed months |

## Deployment lifecycle

Pushes to `main` run on the persistent self-hosted runner. Markdown-only
changes under `docs/` are excluded from deployment.

The initial bootstrap can be authorized manually to erase Docker state and
stream a verified PostgreSQL custom-format dump from a LAN URL. The restore is
rendered with a PostgreSQL 18 client and loaded into PostgreSQL 16, after which
migrations reconcile the schema. A persistent bootstrap marker makes later
pushes code-only deployments unless a full provision or forced restore is
explicitly requested.

Application secrets enter through the protected GitHub `production`
environment and are written to Secrets Manager. Runtime discovery values such
as queue mapping IDs, internal service URLs, and the resolved admin endpoint
are stored in SSM Parameter Store. Secrets and populated `.env` files are not
committed.

## Security boundaries

- Public traffic reaches only nginx on port 80 through cloudflared.
- `/admin/` permits loopback and private LAN ranges and rejects tunnel-origin
  requests carrying Cloudflare headers.
- Eri's direct SQL tool accepts only a single `SELECT`/`WITH` statement,
  rejects mutation, system catalogs, dangerous functions, and locking clauses,
  and enforces query time and row limits.
- Public Eri use has a per-client daily Redis quota. LAN and authenticated
  administrator requests are exempt.
- Routine Eri request logs record metadata and diagnostic IDs rather than
  prompt contents or page context. Prompts matching the sanitization denylist
  are currently included in security-warning logs, so log access remains
  sensitive.
- The emulator deployment uses a wildcard IAM policy for compatibility. A
  deployment to real AWS should replace it with scoped roles and private
  network controls.

## Scaling characteristics

The current settings intentionally favor stability on a modest host:

- Up to three channel scans may run concurrently.
- Exactly one chat download and one ingest run at a time.
- Expensive cache warming is sequential, delayed, and yields to foreground or
  ETL load.
- Raw objects provide a durable buffer between network-bound download and
  database-bound ingestion.
- PostgreSQL materialized views move recurring aggregation cost away from
  interactive requests.

These service boundaries can map to real AWS, but the present Floci deployment
still shares one machine's CPU, memory, disk, Docker daemon, and failure domain.
