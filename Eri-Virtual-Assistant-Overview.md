# Eri Virtual Assistant

Eri is the conversational interface for HoloChatStats. She combines an
OpenRouter-compatible language model with the site's analytics API, constrained
read-only database queries, a small retrieval system, and chart generation.
Her role is to make the same datasets available through natural-language
questions without presenting model-generated answers as a replacement for the
underlying data.

## Personality and scope

Eri has a polite, deadpan, slightly snarky personality and an interest in
VTubers, games, anime, and manga. She is intended to discuss HoloChatStats,
Hololive, selected indie VTubers, and casual adjacent topics.

Her grounded data coverage is limited to channels tracked by HoloChatStats.
For the exact current range and channel list, she can query the application
rather than relying on a static description.

## What Eri can do

### Chat and audience analytics

- Report chat totals, activity, engagement, and messages-per-minute results.
- Produce chat leaderboards and look up a public YouTube chat user's activity.
- Compare common chatters or members between channels.
- Build small overlap matrices and answer one-to-many overlap questions.
- Find viewers exclusive to a channel and analyze audience attrition.
- Compare message-category makeup and Japanese-message participation.

### Membership analytics

- Summarize membership counts and rank distribution by channel or group.
- Compare membership changes between months.
- Find common members between two channels.

Membership values come from public badges observed in chat. They are not
billing, revenue, or private membership records.

### Streaming analytics

- Show monthly streaming hours and group totals, averages, or maxima.
- Compare month-over-month streaming hours.
- Retrieve current, upcoming, or recent stream metadata.
- Retrieve public channel metrics such as subscriber, view, and video counts
  when available from YouTube.

### Discovery and highlights

- Recommend channels from audience similarity.
- Find funny timestamps derived from chat reactions.
- Retrieve and semantically search stored video-highlight summaries.
- Search official Hololive merchandise pages in English or Japanese.

### Custom analysis

When no specialized tool fits, Eri can execute a bounded read-only SQL query.
This is useful for cross-channel rankings, multi-month aggregation, and
questions about raw video titles. Results are limited to 200 rows by default
and queries time out after 15 seconds by default. The planner is instructed to
include a SQL `LIMIT`; the response is truncated to 200 rows, although that
truncation happens after PostgreSQL executes the query.

### Charts

If explicitly asked, Eri can turn returned data into a bar, horizontal bar,
line, or pie chart. Charts use actual tool results, are rendered as PNG files,
and are served through `/llm/charts/`. Generated files become eligible for
cleanup after one hour; cleanup runs when another chart is generated or the
service shuts down.

Example questions:

- “Compare Pekora and Miko's streaming hours for July 2026.”
- “Which channels shared the most chatters with Kiara last month?”
- “Chart the monthly chat activity for this channel.”
- “What percentage of this channel's messages were Japanese?”
- “Find highlights about a boss fight.”
- “Which games appear most often in these stream titles?”

## How an answer is produced

```mermaid
flowchart LR
    Prompt[User prompt and optional page context]
    Guard[Client identity, quota, and prompt sanitization]
    Translate[Language and entity structuring]
    Retrieve[Relevant tools and knowledge via pgvector]
    Plan[LLM produces a validated tool plan]
    Decide{Data tools needed?}
    Tools[Execute approved tools concurrently]
    API[HoloChatStats API]
    SQL[Read-only PostgreSQL query]
    Compose[LLM composes grounded response]
    Chart{Chart requested?}
    Render[Render temporary PNG]
    SSE[Stream statuses and answer with SSE]

    Prompt --> Guard --> Translate --> Retrieve --> Plan --> Decide
    Decide -->|yes| Tools
    Decide -->|no| Compose
    Tools --> API --> Compose
    Tools --> SQL --> Compose
    Compose --> Chart
    Chart -->|yes| Render --> SSE
    Chart -->|no| SSE
```

The frontend may attach the current page's structured context. This helps Eri
interpret phrases such as “this channel,” “this month,” or “chart these
results.” Conversation history is supplied by the client with each request.

The planner retrieves semantically relevant tool definitions and knowledge
items from PostgreSQL using 384-dimensional `all-MiniLM-L6-v2` embeddings.
If vector retrieval is unavailable during startup or reindexing, Eri falls
back to the statically registered tool list and can continue answering.

Status events—translating, planning, running tools, and responding—are streamed
to the browser with Server-Sent Events. Tool calls are executed concurrently
when the plan contains more than one independent lookup.

## Available data tools

| Area | Representative tools |
| --- | --- |
| Coverage | Channel names, date range, processed log count, message count |
| Streaming | Monthly hours, group total/average/maximum, monthly difference |
| Audience overlap | Common users, overlap matrix, common members, exclusive users |
| Chat | Leaderboards, engagement, message categories, Japanese-user percentage |
| Membership | Rank summaries and month-to-month changes |
| Recommendations | Channel/user recommendations and attrition analysis |
| Users | Public username/channel-ID activity lookup |
| Videos | Streams, public channel metrics, funny timestamps, highlights |
| External | Official Hololive merchandise search |
| Flexible analysis | Constrained read-only SQL |

Specialized tools call the Flask API and inherit its definitions and cache.
Direct SQL is used when a single database aggregation is clearer or safer than
many API calls.

## Grounding and retrieval

Eri's vector store has two logical datasets:

- `tool_definitions` contains tool names, parameters, descriptions, and
  embeddings used to select a compact tool set for the planner.
- `knowledge_base` contains capability statements, limitations, name aliases,
  and other curated context.

The local embedding model is used only for retrieval. The configured remote
language model performs planning, translation/structuring, and response
generation.

## Safety and privacy controls

- Routine requests log a truncated hash of the client IP, prompt length,
  status, and a diagnostic reference rather than the prompt or injected page
  context. One current exception is the sanitization warning: if a denylisted
  injection phrase is detected, that warning includes the original input.
  Access to service logs should therefore be treated as sensitive.
- Public usage is limited by a daily Redis counter. The default is 10 prompts
  per client per UTC day.
- Requests arriving directly from a trusted private network are quota-exempt.
  A constant-time-checked administrator key also enables privileged diagnostic
  behavior and quota exemption.
- Prompt sanitization removes configured prompt-injection phrases before the
  workflow runs.
- Planned tools must match an indexed, registered tool name.
- The SQL validator permits one `SELECT` or `WITH` statement, rejects writes,
  DDL, locking, system-catalog access, and dangerous PostgreSQL functions, and
  applies a server-side timeout and truncates returned results.
- Chart filenames are reduced to a safe basename before serving to prevent
  path traversal.

SQL validation should be treated as defense in depth. Production should also
provision `llm_user` as a database role with read-only access to only the
documented analytics relations.

## Model health

`/llm/model-status` reports green, yellow, or red based on recent real request
outcomes and a periodic check of the provider's model catalog. The check does
not generate tokens. Optional email alerts can report a removed model or a
model that remains degraded beyond the configured threshold.

The status light reflects provider and recent-call health; it does not prove
that every HoloChatStats endpoint or every possible query will succeed.

## Limitations

- Eri cannot watch or interpret video/audio content.
- HoloChatStats does not provide Super Chat, donation, or revenue data.
- Chat analytics are aggregate observations, not access to arbitrary original
  chat messages or social-media posts.
- Game/topic analysis is best-effort analysis of mixed-language video titles;
  there is no authoritative game/category column.
- Current/upcoming stream and public channel metrics depend on live YouTube API
  availability and quota.
- Merchandise search depends on the external shop's markup and availability.
- Answers may be incomplete when a tool result is truncated or when the newest
  month is still being ingested.
- The explicit language-structuring step currently detects Japanese script;
  other languages rely primarily on the model and supplied conversation
  context.
- Generated responses can still contain model mistakes. Charts and numerical
  claims should be traceable to returned HoloChatStats data.

## Runtime configuration

Production configuration is supplied through Secrets Manager rather than a
committed `.env` file. Important settings include the provider URL/key/model,
daily quota, SQL timeout and row limit, administrator key, prompt sanitization,
database/cache endpoints, and optional SMTP alert settings.

The frontend reverse-proxies Eri beneath `/llm/`; Eri is not intended to
require a separate public origin.
