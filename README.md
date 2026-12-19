# chord-models

[中文](README_CN.md)

A model catalog for [Chord](https://github.com/keakon/chord): choose a coding
model and configure it without copying API URLs or token limits by hand.
The maintenance target is **all frontier models suitable for coding released
in the last six calendar months**, including official APIs, hosted open
weights, and self-hosted deployments.

## Use in Chord

```bash
chord config add
chord config add openai/gpt-6.1-sol
```

In an interactive terminal, run `chord config add` to browse managed providers
and their verified models, or pass an exact catalog ID to add a model directly.
Chord creates your first config if needed, fills the documented connection,
and tells you which API key variable to set. For example:

```bash
export OPENAI_API_KEY="your-api-key"
chord config add openai/gpt-6.1-sol
chord
```

Existing providers keep their URL and credentials. OAuth models also print
the login command. A workspace-specific or self-hosted connection needs your
own `--url`; a custom wire model name can borrow facts explicitly:

```bash
chord config add local/my-model \
  --url https://your-server.example/v1/chat/completions \
  --catalog cohere/north-mini-code-1-0 --api-key-env LOCAL_API_KEY
```

Fetch a published update with `chord config refresh-catalog`. Ordinary viewing
and adding are offline. Use `chord doctor config` to see the active catalog
version and source. See [`models.yaml`](models.yaml) for model facts, sources,
release dates and pricing scope, and [`coverage.json`](coverage.json) and
[`candidates/`](candidates/) for discoveries and remaining checks.
These commands require a Chord build supporting the schema pinned in
[`validator-revision`](validator-revision).
Input budgets reserve the requested output from the total context window unless
the provider documents a separate input cap. Compaction thresholds instead use
a fixed baseline: a documented input cap if present, otherwise
`context - output`, otherwise the whole window. They do not move with a
request's planned output. Prices include scope notes; for example, long-context
requests can cost more than the listed base rate.

The Haiku 5.5 profile targets small coding tasks and subtasks: it recommends a
reminder near 70K tokens and compaction near 87K, leaving headroom below the
100K prompt pricing boundary. This cost-first starting point is not a hard
billing cap; raise the model's threshold when more retained context is needed.
Chord builds with shared compaction thresholds apply the threshold to both main
agents and subagents; reminders apply only to the main agent. Explicit user
settings take precedence.
Qwen3.8-Max documents 991,808 input tokens in ordinary mode and 983,616 in
thinking mode. Its catalog entry uses the smaller cap across modes.

For guided gateway setup, run:

```bash
chord config add mygw/gpt-6-sol
```

In an interactive terminal, press a number to select a suggested verified model without Enter (`m` enters a full catalog ID), fill any missing provider URL and API-key environment variable, choose an existing pool or create one, and optionally configure the reasoning variant and request compression. Review and confirm before saving. Existing providers reuse their URL and credentials. Numbered menus and `y/n` respond immediately; text input still needs Enter. Press Esc, `q` or `0` in menus, enter `q` in text prompts, or decline saving to cancel without changing configuration or credential files. YAML anchors and `<<` merges are supported; editing shared settings leaves other references unchanged.

For scripts, pass `--no-interactive` with explicit arguments. Redirecting stdin or stdout also disables prompts; an unmatched model shows suggestions and returns an error without adopting one automatically.

Custom endpoints selected with `--catalog` inherit model behavior and compat
when they expose the same protocol as the official connection. Limits,
modalities and context compaction hints also transfer across protocols.
Request-body compression is disabled by default. After confirming endpoint support, choose `gzip` or `zstd` in the guide, pass `--compress gzip` / `--compress zstd`, or set provider `compress: gzip` / `compress: zstd` manually. Adding models preserves compression settings unless you explicitly change them.

The Opus 5.5 profile starts at its documented default effort, `medium`.
Compaction thresholds are adjustable Chord starting recommendations; tune them
for task quality, latency and cache reuse. Documented reasoning capabilities
can be broader than the variants verified on a particular managed endpoint.

## Coverage and evidence

As of 2026-12-19, the catalog contains **52 model fact records** and **104 discovery
candidates**, with a release inventory across **38 vendors**. This is a
starting coverage audit, **not a claim that every eligible model is already
verified**. [`coverage.json`](coverage.json) records each model, candidate,
exclusion, reported release date, and remaining checks. Official release
proof is still missing for many entries; registry dates are discovery hints.
The 2026-10-09 update rechecks selected configuration profiles, input limits
and pricing scopes; it does not repeat the full vendor inventory review.
The 2026-10-10 update adjusts Haiku 5.5's cost-first compaction guidance and
aligns the Gemini endpoint contract with the API version root.
The 2026-10-13 update adds Muse Wonder and Muse Wonder Full as candidates after
checking their official release and coding evidence. Their notes retain access
restrictions, missing output limits, and provisional compaction recommendations
(`threshold: 0.70`, `reminder: 0.60`) for sustained coding. Candidate notes do
not apply runtime defaults; Full is available only through Muse Code subscriptions.
The 2026-10-14 update adds the verified `google/gemini-4-argon` model and its
documented API connection. Input, thinking and output share a 1,048,576-token
window. Model facts retain the long-decode output capacity up to that window;
the Gemini binding caps current streaming requests at 65,536 tokens because
longer output requires continuation handling. Pricing records the $4/$20 standard rates and
the $2/$10 introductory rates through November 30, 2026 (per million input/output
tokens). The live connection check reached the API but returned HTTP 429
because the credential's free-tier quota is zero; no completion was verified.
The 2026-10-17 update records Meta's Muse Spark Open as a candidate after the
daily discovery screen flagged it. The open-weight 816B/42B model (1M context,
tool calling, reasoning default xhigh) is registry-reported only: Meta's
official pages were unreachable, so release, coding suitability, hard output
limit, serving route, pricing and license terms remain unverified. The
registry's 131072 output follows the Muse Spark lab convention, not a
documented cap for Open.
The 2026-10-17 DeepSeek review verified DeepSeek-V4.1-Flash-1017 under the
existing `deepseek-flash` wire ID with unchanged calling conventions; the entry
recorded the official release date and the announcement's DeepSWE v1.1 coding
evidence. The 2026-12-14 update supersedes that version with
DeepSeek-V4.1-Flash-1214 under the same wire ID and price, and replaces the
release date and coding evidence from the newer official change log and model
card. Documented facts stay a 1M context, a 384K hard output maximum, text and
image input plus PDF file parsing, `low`/`high`/`max` reasoning, and peak
uncached pricing of $0.3/$1.2 per million input/output tokens (off-peak half,
cache hits priced separately). The registry's `deepseek-v4.1-flash` alias, the
dated 1017 and 1214 version aliases, and the retired V4-Flash line
(`deepseek-v4-flash`, `deepseek-v4-flash-vision-exp` and the dated 0423/0731
snapshots) receive explicit exclusion decisions: the legacy names route to the
current Flash release at the Flash price.

The 2026-10-24 update adds `moonshotai/kimi-k3.1-pro` and
`moonshotai/kimi-k3.1-pro-highspeed` as verified models. The official release,
API guide and pricing pages document a 1M-token context, a 1,048,576-token hard
output maximum, text/image/video input, low/high/max reasoning with thinking
always enabled, and Chat Completions at
`https://api.moonshot.ai/v1/chat/completions`. Standard rates are $2/$10 per
million input/output tokens for K3.1 Pro and $4/$20 for the 2-3x faster
Highspeed variant. Access requires a minimum $1 top-up; full open weights are
planned by November 4, 2026. No managed binding or live request was verified.

The 2026-10-27 update adds `openai/gpt-6.1-terra` as a verified model with
codex and openai bindings. The official announcement (dated October 26, 2026
on the OpenAI news index), model documentation and Codex model documentation
record a 1,050,000-token context, a 128,000-token hard output maximum,
text/image input, none/low/medium/high/xhigh/max reasoning with `medium` as
the default, and standard rates of $1/$5 per million input/output tokens
(cached input $0.05; prompts over 272K input tokens reprice the whole request
at 2x input and cache, 1.5x output). Coding evidence is the official
Terminal-Bench 4.0 score of 50.3% at max effort, more than double GPT-5.6
Terra's 21.5%; OpenAI notes GPT-6.1 Sol and GPT-6 Astra remain preferable for
the hardest coding tasks. The compaction profile mirrors gpt-6.1-sol
(0.25/0.20, below the 272K tier). The live codex smoke check reached the API
but returned HTTP 401 on expired OAuth credentials — the existing
gpt-6.1-sol failed identically — so no completion was verified; no live check
was run on the openai route (no API credential).

The 2026-11-05 update is a pricing and modality completeness backfill driven
by a revised maintenance SOP. Cache hit/write rates were verified against
official pages and recorded for DeepSeek (DeepSeek-V4.1-Flash-1017 $0.006 hits,
deepseek-v4-pro $0.044 hits; no write fee), Kimi K3 ($0.30 hits, $3/$6 writes
by TTL), xAI Grok 4.6/4.7 ($0.50/$1.00 hits, batch 20% off), GLM-5.3 and its
Flash/FlashX variants, Qwen3.8 Max/Flash, Muse Spark 1.2/1.3 ($0.15 hits),
Gemini 3.8 Flash and 3.1 Pro Preview, Inception Mercury 2.5 ($0.02 hits), and
StepFun step-5-preview (new cost block; cache writes bundled). The OpenAI
GPT-5.6/6/6.1 families gained complete pricing details — the three 5.6
entries had no cost block at all and now record their cached-input, cache
write and Batch/Flex rates. Promotional windows are not recorded: GPT-5.6
Sol is recorded at its standard $5/$30 rates even though the official pages
currently display a time-limited lower rate — and Cohere north-mini-code-1-0 was
confirmed officially "free until rate limits are reached" with no published
per-token price, so its cost block stays omitted under the unknown-pricing
rule. PDF input was added to every Claude and GPT entry from
the official PDF-support and PDF-files guides (per-model pages list only
"text, image" while the guides document PDF for vision-capable models);
Mercury 2.5's expired promotional rate was corrected to the standard
$0.20/$0.75. No new models were added; the catalog version is 2026-11-05.1.

The 2026-11-10 update adds `anthropic/claude-fable-5-2` as a verified model
with a binding on the existing anthropic endpoint. The official launch post,
model overview, release notes, pricing, effort and PDF-support pages record
the `claude-fable-5-2` wire ID, the November 9, 2026 release, official coding
benchmarks (FrontierCode 2.0 49.1% at xhigh effort versus Fable 5.1's 32.4%;
FrontierSWE v2 69.9%), a 1M-token context, a 128,000-token hard output
maximum, text/image/PDF input, adaptive always-on thinking with all five
effort levels (`high` default), and $8/$40 per million input/output tokens
(cache reads $0.20; 5m/1h cache writes $10/$16; fast mode `speed: "fast"` at
$16/$80; US-only inference 1.1x; Batch API 50% off). The compaction profile
mirrors Fable 5.1's 0.70/0.60 family hint because no 5.2-specific reliability
window or pricing-tier boundary is documented — the full 1M window bills at
standard pricing — and omitting it would hand the successor the global 0.8
default. Claude Mythos 5.2, jointly announced with verification-gated access,
is added as a candidate: its official pages document Fable-identical
specifications and pricing, but no serving route is verifiable for general
use. No live endpoint check was run; the catalog version is 2026-11-10.1.

The 2026-11-11 update adds `google/gemini-4-carbon` and `tencent/hy4` as
verified models. Carbon's official announcement (October 28, 2026),
availability post, API model page, latest-model guide and pricing page record
the `gemini-4-carbon` wire ID, general API availability on November 10, 2026,
official coding benchmarks (first on CursorBench 4.0, WANDR and
AutomationBench; SEC-bench Pro 88.2%, CWE-bench 71.0%, ExploitGym 54.8%), a
unified 1,048,576-token window with 65,536 synchronous output and long decode
to the window, text/image/video/audio/PDF input, low/medium/high thinking
with `medium` as the default, and $4/$20 per million input/output tokens from
December 1, 2026 ($2/$10 introductory through November 30; implicit cache
hits $0.10/$0.20 across the same boundary). The compaction profile is
deliberately omitted: no Carbon-specific reliability window or pricing-tier
boundary is documented, so the entry inherits the global default like Argon.
The live gemini smoke check reached the API but returned HTTP 429 with
free-tier quota limit 0; no completion was verified. Tencent Hy4 (the Hunyuan
family's official release, November 4, 2026) is verified from the launch
post, Hy research page, Hy API guide, TokenHub pricing doc and deep-thinking
doc: long-horizon software-engineering and GameDev/GameLogic coding evidence,
the guide's 1M/960k/64k limits recorded as the binary reading
1048576/983040/65536, text/image input, thinking enabled by default with
`high` default effort and `no_think` to disable, and Singapore TokenHub rates
of $0.834/$2.501 with $0.042 cache hits (Guangzhou ¥6/¥18/¥0.3; a 50%
promotion through December 31 is not the recorded price). Hy4 documents an
OpenAI Chat Completions connection but no managed binding was added; no live
TokenHub check was run. The same pages backfill the hy4-preview candidate
(text-only, same limits and pricing) which stays a candidate because
announcement 2559 retires it on December 7, 2026, and the hy3 candidate with
documented limits and pricing. The catalog version is 2026-11-11.1.

The 2026-11-12 update records Alibaba's Qwen4-Max-Preview as a candidate
after checking the official Model Studio model page and the release
inventory. The preview flagship (`qwen4-max-preview`, released November 11,
2026) documents a 1M context, a 393,216-token output budget shared by
thinking and the final answer, text/image/video input, thinking on by
default with `low`/`medium`/`xhigh` reasoning (`xhigh` default), and OpenAI
Chat Completions, Responses and Anthropic Messages compatibility through the
Token Plan base URL. It stays a candidate: the preview is Token Plan only
with no per-token pricing, closes on November 25, 2026 at 24:00 (UTC+8), and
no official coding evaluation is published. Candidate notes do not apply
runtime defaults; watch for the official Qwen4 release under a new model ID.

The 2026-11-13 update adds `google/gemini-4-hydrogen` as a verified model with
a binding on the existing gemini endpoint. The official launch post (November
12, 2026), model card, DeepMind benchmark table, API model page, migration
guide, thinking, long-decode, caching, document-processing and pricing pages
record the stable `gemini-4-hydrogen` wire ID, global availability on the Gemini
API and AI Studio (including a rate-limited free tier), official coding evidence
(Terminal-Bench 4.1 57% versus 18.2% for Gemini 3.8 Flash; SWE-sweep 13.5%), a
unified 1,048,576-token window shared by input, thinking and output, 65,536
synchronous output with long decode to the remaining window,
text/image/video/audio/PDF input, four thinking levels (`low`, `medium`,
`high` default and `xhigh`, with thinking always on), and flat $1.50/$7.50 per
million input/output tokens across the whole window (implicit cache hits
$0.075/MTok; explicit caching unsupported; no separate cache-write or storage
fee listed). The compaction profile is deliberately omitted: no
Hydrogen-specific reliability window or pricing-tier boundary is documented, so
the entry inherits the global default like Argon and Carbon. No live endpoint
check was run because no Gemini API credential was available in this session;
the binding's 65,536-token cap is documentation-backed. The same pricing page
backfills Argon's exact cache rates and Gemini 3.6 Flash's pricing, while
Gemini 3.7 Flash has no pricing row and keeps its deliberate cost omission.
The catalog version is 2026-11-13.1.

The 2026-11-16 update adds `tencent/hy4-flash` as a verified model. Tencent's
official Hunyuan release (November 16, 2026) describes a 224B-total/12B-active
efficient variant for everyday work, with WorkIndex and seven public agent
benchmarks including DeepSWE, ProgramBench and Terminal-Bench 4.0; it recommends
flash for deep search, documents, PPT, simple frontend display and computer use,
while reserving long-horizon software engineering for Hy4. The official model
list and Hy API guide record the `hy4-flash` wire ID on Chat Completions,
Responses and Anthropic Messages with 1M context, 960k max input and 64k max
output, recorded as 1048576/983040/65536 like Hy4, and text/image input. The
thinking docs list `high`/`no_think` with preserved reasoning backfill, recorded
as `openai_visible` replay with all history. Standard TokenHub list rates are
$0.07/$0.281 per million input/output tokens with $0.003 cache hits in
Singapore (¥0.5/¥2/¥0.02 in Guangzhou); the 50% discount until 12:00 Beijing
time on November 30 is not the recorded price. No compaction profile is added:
no long-context reliability window or pricing-tier boundary is documented, so
the global default is inherited. No managed binding or live TokenHub check was
added. The same review backfills Hy4's preserved-thinking contract and corrects
the hy4-preview candidate's `reasoning_effort` disable value to `none`.
The catalog version is 2026-11-16.1.

The 2026-11-17 update adds `alibaba/qwen4-max` as a verified model. Alibaba's
official Model Studio model page, model pricing page, release inventory and
press announcement record the `qwen4-max` wire ID, the November 16, 2026 GA
release (pay-as-you-go API plus Token Plan; the Token-Plan-only preview
retires November 25, 2026 and stays a candidate), official coding evidence
(Code Arena WebDev rank 6 and the launch post's coding and agentic benchmark
claims), a 1M-token context, a 262,144-token output budget shared by thinking
and the final answer (131,072 in non-thinking mode) with the 983,616
thinking-mode input cap recorded across modes, text/image/video input,
thinking on by default with `low`/`high`/`xhigh` effort (`high` default) and
preserved-thinking replay, and $1.50/$4.50 per million input/output tokens in
the Singapore international scope (other global regions $1.413/$4.24; Beijing
bills ¥10/¥30) with 5% cache hits ($0.075/MTok) and 125%/200% explicit cache
creation. No connection or managed binding was added: Alibaba Model Studio
base URLs are region-specific and the qwen3.8-max family precedent records no
general endpoint. The compaction profile is deliberately omitted — no
reliability window or pricing-tier boundary is documented, so the entry
inherits the global default. The catalog version is 2026-11-17.1.

The 2026-11-18 update adds `openai/gpt-6.2-astra` and `openai/gpt-6.2-sol` as
verified models with codex and openai bindings. OpenAI's launch post (dated
November 17, 2026 on the news index), API model pages, reasoning and PDF guides,
pricing page and Codex model documentation record the exact wire IDs, the
release date, official coding evidence (complex-change implementation and
testing for Astra; FrontierCode 2.0 within 0.5 points of Astra at about one-fifth
the cost for Sol), a 1,050,000-token context with documented 922,000 max input
and 128,000 max output tokens, text/image/PDF input, `low`/`medium`/`high`/
`xhigh`/`max` reasoning with `none` rejected, and standard rates of $8/$40 and
$2/$10 per million input/output tokens. Both retain the 272K whole-request
pricing boundary: above it, input and cache rates double and output costs 1.5x;
Astra's cached input is $0.40/MTok with $10/$20 cache writes, and Sol's is
$0.10/MTok with $2.50/$5 writes. Batch is 50% off, Fast is 2x, Ultrafast is 3x
through February 28, 2027 and 6x afterward, and eligible background windows
are 30%/40% below Standard. The compaction profile mirrors the GPT-6 family's
0.25/0.20 heuristic, now based on the documented 922,000 input cap; no separate
long-context reliability window is published. No live completion was verified
for the new routes. The catalog version is 2026-11-18.1.

The 2026-11-19 update adds `google/gemini-4-neon` as a verified model with a
binding on the existing gemini endpoint. Google's launch post (November 18,
2026), model card, API model page, what's-new migration guide, thinking and
long-decode pages record the stable `gemini-4-neon` wire ID, the release date,
official coding evidence (CursorBench 4.1 65.4%, SWE-sweep 39.0%, Terminal-bench
4.1 65.2% cheating-adjusted and AA Index v5.0.1 61 at xhigh), a unified
1,048,576-token window shared by input, thinking and output, a 65,536-token
default synchronous output cap with long decode to the remaining window,
text/image/video/audio/PDF input, and `low`/`medium`/`high`(default)/`xhigh`
thinking with `high` as the documented default. Pricing is flat at $3/$15 per
million input/output tokens across the full 1M window, with $0.15 implicit
cache hits (a 95% discount on prompts of at least 4,096 tokens), no separate
cache-write or storage fee, and no Free tier; Batch, Flex and Priority rates
differ and grounding is billed per query. The compaction profile is
deliberately omitted — no Neon-specific reliability window or pricing-tier
boundary is documented — so the entry inherits the global default like the
other Gemini 4 models; the config profile records the documented default
`high` thinking level. No live endpoint check was run because no Gemini API
credential was available to the tooling. The catalog version is 2026-11-19.1.

The 2026-11-23 update records `zhipuai/glm-5.4` as a discovery candidate. Z.ai's
official announcement on November 23 confirms availability to all GLM Coding
Plan users, new vision capabilities, stronger all-round coding performance and
50% more weekly quota than GLM-5.3; the official follow-up gives the wire ID
`glm-5.4` for most tools and `glm-5.4[1m]` for Claude Code. No official model
page, context or hard output limit, reasoning levels, per-token price, general
API endpoint or open-weight release was available when checked, so the entry
stays a candidate and third-party figures are not recorded. No live endpoint
check was run. The catalog version is 2026-11-23.1.

The 2026-12-02 update adds Meta Muse Ember, Amazon Ergo-1.0, Baidu ERNIE 5.5
Flash Preview, StepFun Step 5, and MiniMax M3/M3.1-Flash as model facts. Muse
Ember's compaction recommendation stays below its documented 200K input
pricing tier. The update corrects Qwen3.8 Flash's input cap and Alibaba
regional-price notes, adds DeepSeek reasoning defaults, and updates GLM-5.4,
Mistral Large 4, Nemotron 3.5 Lightning and Ling 3.1 Flash candidate evidence.
xAI documents no text output limit for Grok 4.6 and 4.7. OpenRouter's endpoint
API lists a 450K completion cap for its xAI routes, while models.dev lists
500K by deriving it from context. The endpoint figure is recorded on each
candidate; neither source confirms a model-wide hard cap.

New candidates cover three current ByteDance Seed API IDs, Grok 4.6 and 4.7,
GigaChat 4 37B and 708B, Mellum2.1 Instruct, MAI Code 2 Flash, Mercury 3,
LongCat-2.5 and Ling-3.2-air. Mercury's API wind-down is scheduled after December 28, 2026;
MAI Code 2 Flash is limited preview, and the latter candidates retain unresolved
serving or output-limit details. The inventory excludes retired
Qwen4-Max-Preview, Grok Build 0.1, Gemini 3.5 Flash and Gemini 3.7 Flash
identities, as well as prior Seed and LongCat IDs whose current alias mapping
is unverified. SWE-2.1 has no verified standalone wire ID or general API route.
GPT-5.6 Sol and Terra carry a December 23 retirement reminder on Codex only;
the notice does not retire their standard API records. Gemini 3.5 Flash Lite
remains a candidate because current limits and pricing could not be verified.
Coverage remains partial. No live endpoint, account or regional availability
check was run. The catalog version is 2026-12-02.2.

The 2026-12-04 update adds `minimax/MiniMax-M4` as a verified model. MiniMax's
official release notes date it to 2026-12-03; the launch article, model guide
and API references verify the `MiniMax-M4` wire ID, 1M context, a hard
262,144-token output maximum (131,072 recommended), text/image/video input,
always-on adaptive thinking with low/medium/high/xhigh/max effort (default
max), and long-horizon software-engineering evidence. Standard pricing is
$0.80/$3.10 per million input/output tokens with $0.05/MTok cached input and no
separate cache-write rate. Weights were still pending when checked; no live
endpoint check was run, and no Chord connection or managed binding was added.
The catalog version is 2026-12-04.1.

The 2026-12-12 update adds `openai/gpt-6.3-astra` as a verified model with a
documented Responses connection. OpenAI's news index dates the launch to
December 11, 2026; the launch post, API model page, pricing page and file-inputs
guide record the `gpt-6.3-astra` wire ID, a 1,050,000-token context with
officially documented 922,000 max input and 128,000 max output tokens,
text/image/audio/PDF input with text-only output, and
`low`/`medium`/`high`/`xhigh`/`max` reasoning. The model supports Fast mode but
not Ultrafast. Standard pricing is $8/$40 per million input/output tokens with
$0.40 cached input and $10/$20 cache writes (30-minute/12-hour); above 272K
input tokens the whole request costs $16/$60 with $0.80 cached input and
$20/$40 cache writes. Batch is 50% of Standard, Fast is 2x, eligible background
windows are 30%/40% below Standard, and regional processing and FedRAMP add 10%
each (10% total for this model when both apply). Audio understanding bills at
input token rates (20 tokens per second, 1,200 per minute including the 2x
multiplier). Coding evidence is the launch post's Terminal-Bench 4.1 67.3% and
Vals Code Migration v1.1 89.6%. PDF input rests on the file-inputs guide's
`gpt-6.3-astra` `input_file` example; video understanding is a Responses tool
capability, not a native input modality. The compaction profile mirrors GPT-6.2
Astra's 0.25/0.20 heuristic to stay below the 272K pricing boundary, with the
documented 922,000 input cap as its baseline; no separate long-context
reliability window is published. The connection records the Responses URL, wire
ID and `OPENAI_API_KEY`. No managed OpenAI binding or Codex binding was added
because the project SOP requires a route smoke check and no live doctor check
was available; no live endpoint check was run. The catalog version is
2026-12-12.1.

The 2026-12-14 update adds `meta/muse-ember-1.1` as a verified model from
Meta's launch, API and pricing documentation: a 1,048,576-token context,
524,288-token output, text/image/video/audio/PDF input, max reasoning by
default, and standard rates of $0.07/$0.35 per million input/output tokens
with $0.002 cached input. The introductory free period through December 15 is
not recorded as the standard price. Muse Spark 1.3 now records documented
audio input with Meta's warning that audio understanding is incomplete and
quality may be degraded. Qwen3.8 Omni-Flash's candidate records its official
audio/video modalities and mode-specific input limits but remains a candidate
because coding suitability and an official release date are unresolved.
GPT-6.3 Astra's video-understanding capability is now represented for the
upcoming Chord integration as a Responses `video_read` capability, not direct
video content input; no managed binding or live endpoint check was added.
The catalog version is 2026-12-14.1.

The 2026-12-14 DeepSeek refresh updates `deepseek/deepseek-flash` to
DeepSeek-V4.1-Flash-1214. DeepSeek's official change log, model card, pricing
page and model list confirm the same `deepseek-flash` wire ID, the 2026-12-14
release, a 1M context with a 384K hard output maximum, text/image input plus
PDF file parsing, `low`/`high`/`max` reasoning, and unchanged peak/off-peak and
cache-hit rates. The coding evidence is the model card's Terminal-Bench 4.1
61.1 and SWE-sweep 13.1 scores measured with the Claude Code harness; the
Computer Use guide documents long-horizon desktop operation for 1214 and later
models, but Chord does not claim to execute those actions. The dated
`deepseek-v4.1-flash-1214` registry alias is excluded as a duplicate of the
same API model. No managed binding or live endpoint check was added. The
catalog version is 2026-12-14.2.

The 2026-12-19 update adds `google/gemini-helium` as a verified model with a
binding on the existing gemini endpoint. Google's model card (published
December 18, 2026), API model page and what's-new guide record the stable
`gemini-helium` wire ID, the release date, official agentic-coding evidence
(SWE-sweep 9.1%, Terminal-Bench 4.1 60.0% cheating-adjusted, Antigravity CLI
18.9% and AA Index v5.1 55, all above Hydrogen), a unified 1,048,576-token
window shared by input, thinking and output, a 65,536-token default
per-request output cap with long decode to the remaining window,
text/image/video/audio/document input, and `minimal`/`low`/`medium`/
`high`(default)/`xhigh` thinking (adding `minimal` for Gemini 3.8 Flash
migration). Pricing is flat at $1.50/$7.50 per million input/output tokens —
unchanged from Hydrogen — with $0.075 implicit cache hits, a rate-limited
Free tier and differing Batch/Flex/Priority rates. Helium is adapted from
Gemini 4 Hydrogen and the official name drops the generational number; the
compaction profile is deliberately omitted (no documented reliability window
or pricing-tier boundary) so the entry inherits the global default, and the
config profile records the documented default `high` thinking level. The
binding caps single requests at 65,536 tokens, consistent with Hydrogen and
Neon. No live endpoint check was run because no Gemini API credential was
available to the tooling.

The same update records `google/gemini-titanium` as a candidate. Google's
December 16 cyber-defense announcement documents security-engineering
evidence (SEC-bench Pro 92.2% pass@1, SRE-Bench 99.2%, CWE-Bench v2 patching
and Chrome/CodeMender integration), $6/$30 per million input/output pricing
and restricted access through the Fairwind Beacon tier, but discloses no API
wire ID, context window, output limit, modalities, reasoning levels or
general route. The candidate therefore records the product-name slug and a
Gemini 4 family reference only — no Neon facts are borrowed — with no runtime
defaults, connection or cost block. The catalog version is 2026-12-19.1.

- Model facts are checked against cited documentation and may exist without
  a managed binding. Unknown facts stay absent.
- A documented `connection` supplies an API URL, wire ID and credential
  variable after the user selects an exact catalog model. It is a setup
  recipe, not a live request test or a source of route send defaults.
- Managed endpoint bindings carry route-specific behavior. Changes require
  endpoint evidence and a recorded smoke test in the contribution.
- Candidates are unverified observations. They never become runtime defaults.
  Partial official evidence can be retained here while a hard output limit,
  access restriction, release date, or coding suitability remains unresolved.

Six months means calendar months, not 180 days. Older facts remain available
for existing configurations. Retired routes, duplicates, and unsuitable models
receive an explicit inventory decision rather than silently disappearing.

## Maintain the catalog

```bash
# Local Chord checkout; offline with cached Go dependencies. Does not alter embedded data.
./scripts/validate.sh ../chord
```

Without a checkout argument the script resolves the fixed Chord validator
commit through the Go module proxy. CI runs the same schema/candidate checks, verifies version bumps on
PRs and tag/version identity on releases. Daily discovery produces an
artifact listing possible omissions from models.dev and missing official
release evidence; it never silently promotes registry data. An inventory
review is not subject to a time-based failure gate. A new watch-listed discovery
without an inventory decision fails the workflow to notify the maintainer.

See [CONTRIBUTING.md](CONTRIBUTING.md) for scope, evidence, discovery review,
pricing and release instructions. Chord owns the schema; this repository owns
the data. Local validation does not establish that GitHub CI, published tags,
or live provider requests have succeeded.

| File | Purpose |
| --- | --- |
| `catalog.yaml` | Immutable release identity (`YYYY-MM-DD.N`) |
| `models.yaml` | Model facts, coding/release evidence, documented connections, pricing scope |
| `endpoints.yaml` | Managed API protocol, URL and authentication contracts |
| `bindings.yaml` | Exact wire IDs, route limits/modalities, variants and send rules |
| `candidates/` | Partial discoveries, never used as defaults |
| `coverage.json` | Rolling inventory, exclusions, unresolved evidence and vendor watch list |
| `validator-revision` | Full Chord commit SHA used by validation (resolved via the Go module proxy) |
