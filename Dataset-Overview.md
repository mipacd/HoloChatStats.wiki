# HoloChatStats Analytics Pages Guide

This guide explains the user-facing datasets in HoloChatStats: the pages,
charts, graphs, and tables available from the site navigation. It is intended
to help readers choose the right page, understand what each result means, and
avoid drawing conclusions that the underlying data cannot support.

For implementation and infrastructure details, see
[Architecture](Architecture.md). For the virtual assistant, see
[Eri Virtual Assistant](Eri-Virtual-Assistant.md).

## Before interpreting the charts

HoloChatStats measures **observed public chat activity**. Unless a page says
otherwise, a "user" is a YouTube account that posted at least one qualifying
message in an available chat replay. The site does not know about silent
viewers, private account information, deleted messages that were unavailable
to the replay, or memberships that never appeared in chat.

Keep these rules in mind:

- Monthly chat results use the UTC month in which a stream ended. A stream that
  crosses a month boundary is treated as one video and belongs to its ending
  month.
- A month becomes historical only after its chat logs have been processed and
  the month has been published. Pages may temporarily show no result for a
  month that is still being assembled.
- Channel groups are editorial groupings used by HoloChatStats. A comparison
  using a group includes only the channels assigned to that group.
- Membership status and duration come from badges and events visible in chat;
  they are not official subscriber or revenue reports.
- Language categories use character-set rules, not a machine-learned language
  detector. Japanese includes messages containing Hiragana, Katakana, or Han
  characters; Korean uses Hangul; Russian uses Cyrillic; and the English
  option is a broad fallback for text that did not match the other categories.
- Emoji-only messages include Unicode emoji and supported YouTube-style emote
  messages where noted. They are excluded from some language denominators.
- Rounded percentages can differ slightly from calculations made from the
  displayed rounded values.
- Results based on small channels, short months, or few streams will naturally
  be more volatile than results based on large samples.

## Page index

| Area | Page | Main question answered |
| --- | --- | --- |
| Overview | Home / Data Coverage | How much data is currently available? |
| Users | Common Users / Members | How much do two channel audiences overlap? |
| Users | Common User Heatmap | Which audiences overlap within a group? |
| Users | Channel Clustering | Which channels have similar chat audiences? |
| Users | Chat Leaderboards | Who posted the most messages? |
| Users | User Message Counts | Where and how often did one user chat? |
| Users | Active User Gains / Losses | Which channels gained or lost active chatters? |
| Users | Exclusive Chat Users | What share of chatters appeared only in one channel? |
| Users | Engagement Rates | How many messages did the average chatter post? |
| Users | Recommendation Engine | Which unfamiliar channels fit a user's activity? |
| Memberships | Membership Counts | How many chatters had each badge duration? |
| Memberships | Membership Percentages | What share of participating chatters were members? |
| Memberships | Membership Gain / Loss | How did observed membership status change? |
| Language | Chat Makeup | How quickly did each language/message category move? |
| Language | Message Percentages and Rates | How did one language change over time? |
| Language | JP User Percentages | What share of chatters primarily used Japanese? |
| Streaming | Total / Average / Longest Hours | How much did channels stream in a month? |
| Streaming | Streaming Hour Change | How did hours change from the prior month? |
| Streaming | Monthly Streaming Hours | What is one channel's history and forecast? |
| Streaming | Stream Frequency | On which days and times does a channel stream? |
| Content | Content Similarity Graph | Which channels use similar stream-title topics? |
| Content | Live Chat Viewer | What is happening in a live chat right now? |
| Content | Funniest Timestamps | Where did chat show the strongest humorous reaction? |
| Demos | AI Video Highlights | What moments were summarized for a stream? |
| Demos | AI Highlight Search | Which summarized moments are semantically relevant? |
| Operations | Live Site Metrics | How is the HoloChatStats site being used? |

## Overview

### Home and Data Coverage (`/`)

The home page combines featured links, site news, and a Data Coverage card.
The coverage card reports the available date range, processed chat-log count,
and processed message count.

When the latest completed month has not yet been published, the card also
shows an approximate number of chat logs remaining before the **next** month
can be published. If the site is several months behind, this is the amount of
known work needed for the earliest unpublished month, not the whole backlog.
The number can rise when a later discovery scan finds another eligible video.

Use this card before interpreting a missing recent month. A missing selection
may mean ingestion is still underway rather than that the channel had no data.

## Users and memberships

### Common Users / Common Members (`/common_users_members`)

This comparison table accepts Channel A and month A plus Channel B and month B.
It can therefore compare two different channels, two different months, or a
channel with itself across time.

The page returns the shared count and two directional percentages:

- **A to B** is the percentage of A's selected audience also found in B's
  selected audience.
- **B to A** reverses that denominator.

The two percentages need not match. If a small channel's entire audience also
chats in a large channel, A-to-B can be high while B-to-A remains low.

Common Users considers observed chat participants. Common Members limits the
comparison to participants observed with membership status. Comparing a
channel with itself in adjacent months is useful as a simple retention view,
but it remains chat participation retention rather than viewer retention.

### Common User Heatmap (`/heatmap`)

The heatmap expands audience overlap to every pair of channels in a selected
channel group and month. Each off-diagonal cell answers: "What percentage of
the audience named on one axis also appeared in the channel on the other
axis?" Hover a cell to see the exact direction and value.

Because the percentage is directional, the two cells for a channel pair can
be different. Color intensity represents the displayed percentage, while the
diagonal is intentionally suppressed. Channels without usable data for that
month are omitted.

The **Members only** switch changes the population from all observed chatters
to observed members. Use the page to spot broad overlap patterns; use Common
Users / Members when exact pairwise counts and both denominators matter.

### Channel Clustering (`/channel_clustering`)

This page has two complementary tabs.

#### Channel Similarity

Each node is a channel. An edge means the channels' monthly user-activity
profiles were sufficiently similar under cosine similarity. Node positions
are a visual layout, so proximity is meaningful as a pattern but is not a
physical scale or an additional metric. Colors represent communities detected
from the similarity network.

The threshold is percentile-based:

- **High (Top 5%)** keeps only the strongest relationships.
- **Medium (Top 10%)** reveals more relationships.
- **Low (Top 20%)** produces the densest graph.

Channels with no edge above the chosen threshold do not appear. Switching
between 2D and 3D changes presentation, not the source data. Use a higher
threshold for strong affinity and a lower threshold for ecosystem structure.

#### Community Graph

This is a bipartite network of channels and individual chat users for a month.
Channel placement is guided by audience-overlap similarity; user dots connect
to channels where they participated and are assigned to detected communities.
The group filter can reduce a graph that would otherwise be visually dense.

The graph is best for exploring communities and cross-channel bridges. It is
not a precise audience-size chart: layout position, line length, and community
color are analytical aids rather than counts.

### Chat Leaderboards (`/chat_leaderboards`)

Select a channel and month to see users ranked by qualifying message count.
The table contains rank, most recently observed username, and message count.

A username may change and need not be unique; the underlying YouTube channel
ID is the stable identity. High placement indicates posting volume, not watch
time, sentiment, influence, or membership status. Automated-looking behavior
is not removed merely because it posts frequently.

### User Message Counts (`/user_info`)

Enter a YouTube channel ID or `@handle` and select a month. The result lists
each tracked channel in which that user participated, their message count, and
their percentile within that channel.

The percentile is the share of that channel's observed users whose message
count was less than or equal to the selected user's count. For example, a
90th-percentile result means the user posted at least as many messages as about
90% of observed chatters; it does not mean they wrote 90% of the messages.

Handles must resolve to a public YouTube channel. Old or changed handles may
not resolve even when historical activity exists under the stable channel ID.

### Active User Gains / Losses (`/user_change`)

For each channel in the selected group, this chart compares a month with the
previous month. A user is considered active after reaching the page's
five-message threshold. Gains are users active in the selected month but not
the prior one; losses are users active in the prior month but not the selected
one. Loss bars are drawn below zero for visual comparison.

Channels that did not stream in either comparison month are omitted. A loss
does not prove that a person stopped watching: they may have watched silently,
missed the streams, or simply posted fewer than five messages.

### Exclusive Chat Users (`/exclusive_chat`)

This time-series chart shows, for each month, the percentage of a selected
channel's observed chatters who were not observed in another tracked channel
in the same channel group anywhere in the available activity history.

"Exclusive" is therefore scoped to the tracked group and available chat data;
it does not mean the user watches no other creator or platform. A rising value
can reflect audience change, different streaming schedules, missing replays,
or changes to which channels are tracked.

### Engagement Rates (`/engagement`)

This bar chart shows average qualifying messages per distinct observed user
for each channel in a selected group and month:

`engagement rate = channel messages / distinct chat participants`

It measures chat intensity among people who spoke. It is not an engagement
rate for all viewers and does not incorporate likes, watch time, concurrent
viewership, or silent viewers. A small number of prolific chatters can raise
the average, so compare it with audience and message-volume pages.

### Membership Counts (`/membership_counts`)

This stacked bar chart groups observed chatters by their latest usable
membership badge duration for each channel in the selected group and month.
Click legend entries to show or hide categories. Non-members are hidden by
default so membership-duration differences remain readable.

Categories include new members, month/year badge-duration buckets, non-members,
and **Gift Only** when a gift event was observed without a known badge rank.
Membership renewals and gifts are included from November 2025 onward, subject
to the events available in chat. Badge durations depend on the badges each
channel exposes and may not form identical buckets across channels.

This is a count of chat participants with observed states, not the creator's
total member count. The page supports CSV and PNG export.

### Membership Percentages (`/membership_percentages`)

This chart shows the percentage of observed chat participants who were
identified as members for each channel in the selected group and month. It is
useful for comparing the member composition of active chats.

The denominator is participating chatters, not all subscribers, viewers, or
official channel members. Members who never chat are invisible, and badge/event
availability can affect the result. The page supports CSV and PNG export.

### Membership Gain / Loss (`/membership_change`)

This page compares each user's last observed membership state in the selected
month with the previous month. Gains and losses are displayed on opposite
sides of zero, and the underlying result also contains the net differential.

Because the calculation depends on the last recorded chat message, it measures
**observed membership-state transitions**. A user absent from chat can look
different from a continuously observed user, and the chart should not be read
as official joins, cancellations, or revenue. CSV and PNG export are available.

### Recommendation Engine (`/recommendation_engine`)

Enter a YouTube channel ID or `@handle` to receive channels whose recent
audience-activity patterns resemble the user's own participation. The score is
normalized to a 0-100 similarity scale. The calculation uses the previous six
months and offers channels in which the user has posted no more than three
messages, keeping already-frequented channels out of the recommendations.

This is a discovery tool, not a prediction that the user will like a creator.
Sparse recent history may produce no recommendations, and calculation can take
around 30 seconds.

## Language statistics

### Chat Makeup (`/chat_makeup`)

For a selected group and month, this chart compares channels by average
messages per minute across the available chat categories. Categories include
the broad English/fallback bucket, Japanese, Korean, Russian/Cyrillic, and
emoji-only messages.

Rates make channels with different total streaming hours easier to compare,
but they can still be influenced by event type, audience size, slow mode, or
missing chat replays. The emote category includes both Unicode and supported
YouTube-style emote-only messages. CSV and PNG export are available.

### Message Percentages and Rates by Language (`/message_types`)

Select a channel and a language category to see two monthly lines:

- **Percentage** is the selected category's share of non-emoji messages.
- **Rate** is selected-category messages per minute of streams with available
  chat logs.

Reading both lines distinguishes a compositional change from a volume change.
For example, the percentage can rise while the rate falls if other categories
decline faster. The English option means "English or none of the other script
categories" and is not a precise English-language classification.

### JP User Percentages (`/jp_user_percents`)

For each month, this line shows the percentage of a selected channel's observed
users whose non-emoji messages in that channel were primarily Japanese (more
than 50%).

This is not nationality, residence, or native-language data. Han-character
text may be classified as Japanese, and users with little text activity can
move across the 50% threshold easily.

## Streaming activity

The streaming pages count public, archived, non-members-only YouTube streams.
Private, deleted, unarchived, members-only, or otherwise undiscoverable videos
may be absent.

### Total Streaming Hours (`/streaming_hours`)

Shows the sum of stream durations for each channel in a selected group and
month. Use it to compare total output. A high value can come from many streams,
a few very long streams, or both. CSV and PNG export are available.

### Average Streaming Hours (`/streaming_hours_avg`)

Shows the mean duration per included stream for each channel in a selected
group and month. It describes typical stream length, not monthly output. A
channel with one unusual stream can have a volatile average. CSV and PNG
export are available.

### Longest Stream Duration (`/streaming_hours_max`)

Shows each channel's single longest included stream in the selected month. It
is an extreme-value comparison and says nothing about the duration of the
remaining streams. CSV and PNG export are available.

### Streaming Hour Change (`/streaming_hours_diff`)

Compares total streaming hours in the selected month with the previous month.
Positive bars mean more hours and negative bars mean fewer. Check the Stream
Frequency and Average pages before attributing a change to any one cause.
CSV and PNG export are available.

### Monthly Streaming Hours (`/monthly_streaming_hours`)

Select one channel to view its historical monthly streaming hours as a line.
If forecast records are available, the page can add a forecast line and an
uncertainty band. The last historical point joins the forecast visually so the
transition is easy to follow.

Forecasts are model estimates, not scheduled stream commitments. Wider bands
mean greater modeled uncertainty, and future special events or breaks may not
be represented. Only public archived YouTube streams count in the history.

### Stream Frequency (`/stream_freq`)

This page has Heatmap and Calendar tabs. Both are timezone- and DST-aware and
can exclude shorts under ten minutes.

#### Heatmap

Add one or more channels to compare their streaming pattern over the latest
year of available metadata. Cells aggregate activity by local day of week and
hour (or half-hour when 30-minute resolution is enabled).

**Start** mode counts when streams began. **Span** mode counts the time slots
occupied while streams were live, so long streams fill more cells. Options
control timezone, week start, clock style, resolution, and short-stream
exclusion. Use Start mode to answer "When do streams begin?" and Span mode to
answer "When is this channel usually live?"

#### Calendar

Select a channel and year to see stream counts by local calendar date. Darker
days indicate more stream starts. The timezone can move a late-night UTC start
to a different local date, which is why it should be selected before comparing
with a personal calendar. Calendar data can be exported as CSV.

## Content and live data

### Content Similarity Graph (`/content_similarity`)

This network compares channels using the words and phrases in their stream
titles for a selected month. Titles are converted into TF-IDF text features,
and channel similarity is calculated with cosine similarity. As on Channel
Clustering, High, Medium, and Low retain the top 5%, 10%, or 20% of pairwise
relationships, and isolated channels are omitted.

An edge means title vocabulary was similar; it does not prove that the streams
had the same content or that one creator influenced another. Repeated series
names, common event labels, language, and naming style can dominate the graph.

### Live Chat Viewer (`/viewer`)

Enter a currently live YouTube stream URL to embed the stream and chat and
track statistics from that point forward. VODs are not supported. Chat metrics
require the companion userscript described by the page/README, and the
HyperChat extension must be disabled.

The live panel shows:

- messages and messages per minute;
- unique observed users;
- observed members and their percentage;
- Japanese-classified messages and their percentage;
- membership gifts/purchases;
- estimated revenue;
- current concurrent viewers (CCV), trend, and elapsed time.

These values describe events observed after the viewer connects, not the full
stream. Revenue is explicitly an estimate: membership events use fixed
reference prices and displayed paid-message amounts may require currency
conversion/interpretation. It is not creator earnings or an accounting record.

### Funniest Timestamps (`/funniest_timestamps`)

For a channel and month, this page links to the timestamp in each stream with
the highest concentration of chat reactions associated with humor. Clicking a
thumbnail opens YouTube at that point.

The result is a reaction-density heuristic, not an understanding of the joke;
raids, surprises, spam, or unavailable messages can affect it. CSV export
includes `HH:MM:SS` timestamps suitable for clipping workflows with tools such
as yt-dlp or FFmpeg.

## AI highlight demos

These pages depend on separately generated highlight records and may not cover
every channel, month, or video. Generated summaries can contain errors or miss
context; always watch the linked segment before quoting or relying on one.

### AI Video Highlights (`/highlights`)

Select a channel and month to browse videos with generated highlight topics,
summaries, and timestamps. Expanding a video reveals its moments; selecting a
moment opens the embedded player at the relevant timestamp.

The moments were selected and summarized from chat-reaction analysis. They
should be treated as navigation aids, not authoritative descriptions of what
happened in the stream.

### AI Highlight Search (`/highlight_search`)

Search uses semantic similarity, so a result can match the meaning of a query
without containing its exact words. Results show topic, generated summary,
video title/date, and a playable timestamp.

Optional filters can be included in the query:

- `channel:<name>` restricts results to a channel.
- `from:<YYYY-MM-DD>` sets the earliest date.
- `to:<YYYY-MM-DD>` sets the latest date.

For example: `paper boat channel:saba from:2025-08-01`. Semantic rank is
relevance-like similarity, not a factual confidence score.

## Site operations

### Live Site Metrics (`/site_metrics`)

This dashboard updates over a WebSocket and reports HoloChatStats usage rather
than VTuber activity. It includes unique visitors over the last 30 days, daily
page views, unique visitors over time, country distribution, top countries,
and application-cache hits versus misses.

Internal and health endpoints are excluded from public page metrics. Visitor
and geographic counts are approximate: proxies, shared networks, changing
addresses, privacy tools, and missing location headers can change attribution.
Cache hits/misses measure application performance and should not be combined
with page views as if they represented people.

## Downloads and reproducibility

Many bar and line charts offer PNG and/or CSV download controls. PNG captures
the selected visualization. CSV is better for checking exact values or doing a
separate analysis. Record the selected month, group, channel, language,
timezone, threshold, and hidden legend series alongside an export; those
controls define the result being viewed.

Results can change if a missing replay becomes available later and a finalized
month receives a correction. HoloChatStats invalidates affected rolling cache
entries and retains finalized-month results unless underlying data is
corrected. For a formal citation or repeatable analysis, keep the export and
the date on which it was downloaded.
