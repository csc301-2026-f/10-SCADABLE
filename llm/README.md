# SWOT analysis LLM

Python package that turns the scraper's exported Markdown pages into cited company analysis
and a SCADABLE-versus-competitors SWOT. It uses the OpenAI Responses and Conversations APIs
with Pydantic structured outputs and never crawls by itself: collection belongs to the
[scraper](../scraper/README.md).

How the scraper and this package fit together, including setup of both, shared
configuration and failure handling, is in the
[pipeline guide](../docs/research-pipeline.md).

## How it works

```text
scraper export: crawl_summary.json + pages/*.md
  -> load_analysis_input()           read and validate the bundle
  -> Analyzer.extract_information()  summary, claims, job postings, conflicting data
  -> Analyzer.compare()              SWOTs, feature scores and pairs, competitor notes
```

Each step generates an output, which a separate validator call and code checks review.
Problems are sent back for a revision, and only the flagged fields are replaced
(`scores` and `features` are replaced together).

`OPENAI_CALL_LIMIT` caps generation attempts per step. Validator calls are extra, so the
default of 3 means 2 to 6 model calls per step, unless an error stops it early.

Each step uses its own OpenAI conversation, so its messages are stored by OpenAI. Later
attempts are billed for the earlier history as input. Validator calls use no conversation.

When a `session_id` is passed, each step (extraction or comparison) records all of its model
calls, including retries and validations, under one parent span. Both steps tag their spans
with the same session ID, so Langfuse groups them in one session and adds up the cost of
their calls.

If problems remain after the last attempt, out-of-range extraction citations and SWOT code
violations raise an error. Remaining validator feedback does not.

## Setup

Use Python 3.12. From the repository root, install the scraper first (it is not on PyPI),
then this package:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install ./scraper -e "./llm[dev]"
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

On macOS/Linux, activate with `source .venv/bin/activate`. `-e` (editable) makes your edits
to `llm/` take effect without reinstalling; `[dev]` adds the test tools. The package installs
as `scadable-llm`, but imports stay `llm.*`.

`llm/pyproject.toml` packages this folder. For how it fits with the scraper package and the
root project, see the [pipeline guide's setup section](../docs/research-pipeline.md#setup).

## Configuration

Settings come from the repository-root `.env` (see [.env.example](../.env.example)) or the
process environment.

| Variable | Purpose |
| --- | --- |
| `OPENAI_API_KEY` | Required.      |
| `OPENAI_MODEL` | Required. Analysis model; must support Responses API structured outputs |
| `OPENAI_TIMEOUT_SECONDS` | Request timeout, default 30 |
| `OPENAI_CALL_LIMIT` | Maximum generation attempts per step, including the first; default 3 |
| `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` | Optional. Cost tracking is on only when both are set |
| `LANGFUSE_BASE_URL` | Langfuse region URL, e.g. `https://us.cloud.langfuse.com` |

Never commit `.env`. Only `.env.example`, with empty key values, belongs in git.

## Running it

Analyze one or more companies, crawling first (see the
[pipeline guide](../docs/research-pipeline.md#setup) for browser setup):

```powershell
python examples/research_pipeline.py https://cluely.com/ --max-pages 3
```

Analyze a crawl that is already saved, without crawling again:

```powershell
python examples/research_pipeline.py --export scraper/output/<run>/<site>/crawl_summary.json
```

Both print JSON results and run extraction only.

To run extraction and then `compare()`, use `examples/compare_companies.py`. With saved
crawls, it skips crawling but runs extraction again:

```powershell
python examples/compare_companies.py --scadable-export <SCADABLE crawl_summary.json> --export <competitor crawl_summary.json>
```

To analyze a company whose data has already been scraped, here is the skeleton code (summary_path is the path to the crawl summary of the crawled website):

```python
from llm.analyzer import Analyzer
from llm.client import OpenAIClient
from llm.config import Settings
from llm.pipeline import analyze_export

async def analyze(summary_path):
    client = OpenAIClient(Settings())
    try:
        return await analyze_export(summary_path, analyzer=Analyzer(client))
    finally:
        await client.close()
```

Run it with `asyncio.run(analyze("path/to/crawl_summary.json"))` from a script.

| Function (`llm.pipeline`) | Does |
| --- | --- |
| `analyze_export(summary_path, analyzer=...)` | Analyze a saved bundle; returns `CompetitorResearchResult` |
| `run_pipeline(competitors, output_directory=..., analyzer=...)` | Crawl, export and run extraction for several companies in one go. |
| `run_competitor(...)` / `run_scadable(...)` | The same for one company. |
| `run_comparison(scadable, competitors=..., ...)` | Crawl and analyze everyone, then `compare()`; returns `SWOTAnalysisByURL` |

## Output

- `ExtractedInformationByURL`: `company_name`, `summary` with `summary_page_urls`,
  `job_postings`, `claims_cited` (each with a category and page URL), `conflicting_data`,
  and `crawl_time_string` (the crawl's finish time as `YYYY-MM-DD HH:MM:SS`). The extraction
  prompt asks for the categories `feature`, `target_customers`, `pricing`, `integrations`
  and `differentiator`.
- `SWOTAnalysisByURL`: `SWOT_entries` (strength, weakness, opportunity or threat, each with
  supporting page URLs), `scores` (0-10, for SCADABLE and competitor features), `features`(contains the feature and its company, as well as SCADABLE's equivalent feature), `competitor_swots`(SWOT from the competitor's perspective), `competitor_notes`(why the competitor matters), and `conflicting_data`(scraped data that seemed to be inconsistent).

## Use By Backend
`pipeline.py` is intended to be used for standalone testing and scripting, not by the backend. The backend runs its own crawl (not discussed here), and the main LLM functions needed are in `analyzer.py`, specifically, `extract_information()` and `compare()`. `extract_information()` is called once per company, and returns `ExtractedInformationByURL` (see [ExtractedInformationByURL](./README.md#Output)) for that company. To compare SCADABLE against competitor(s), `compare()` is called only once and it returns `SWOTAnalysisByURL` (see [SWOTAnalysisByURL](./README.md#Output)). Both calls are made through an `OpenAIAdapter` object, passing a `trace_prefix` and `session_id`(optional, see [Session Tracking](./README.md#Cost-tracking)).  The backend also uses
`load_analysis_input`, `deduplicate_analysis_pages`, `to_swot_entries` and the schemas.

## Citations

The model cites pages by number instead of URL. Extraction numbers the scraped pages from 0.
Comparison numbers each company's claim and job posting pages separately, and a SWOT entry
can cite either. Code checks the cited numbers before converting them to URLs for the output. The validator
reviews whether the sources support the output, but it can miss problems. Schema classes
come in pairs: `...ByIndex` uses page or company numbers for prompts and model output, and
`...ByURL` is what callers get.

Schemas must stay compatible with OpenAI strict mode: every field required, no open-ended
dicts, and numeric limits checked with validators rather than `Field(ge=..., le=...)`.

## Cost tracking

`OpenAIClient` records each model response as a Langfuse generation with its model and token
usage (input, cached input, output and reasoning tokens). Langfuse computes the cost from its
model prices, in USD. 

Each call is named `{trace_prefix}:{step}-{attempt}`, for example `run-42:vanta-inc:extraction-1`
or `run-42:comparison-validation-2`. The caller supplies `trace_prefix` when it creates the
`Analyzer`. Without one, extraction names use `{company}-{step}-{attempt}-{crawl time}`. Comparison names
have no company: they start with `comparison-{attempt}-` for the first attempt or
`SWOT-{attempt}-` for retries and validations, followed by SCADABLE's crawl time.

The backend can pass a `session_id` to `Analyzer` for Langfuse session tracking (this is optional but helps to group multiple API calls into one), using the
same ID for extraction and comparison in a run. Without one, the analyzer sets no session ID.
This also applies to standalone scripts. The code does not require `session_id`, though.

Only validator requests set an explicit prompt cache breakpoint.

`close()` flushes pending data, so always close the client. Without Langfuse keys, tracing
is off and nothing is sent. For cost tracking of the scraper's own calls, see the
[pipeline guide](../docs/research-pipeline.md#cost-tracking).

## Tests

From the repository root:

```powershell
python -m pytest tests
```

The tests make no real OpenAI or Langfuse requests. Most use stub clients; the client and
integration tests run the real `OpenAIClient` against a mocked network transport.

## Files

| File | Contents |
| --- | --- |
| `analyzer.py` | `Analyzer`: extraction and comparison (with validation and retries).  |
| `validators.py` | Citation and score checks, and the LLM validator call |
| `client.py` | `OpenAIClient`: structured-output requests, conversations, prompt caching, Langfuse tracking |
| `config.py` | `Settings` read from `.env` |
| `inputs.py` | `load_analysis_input()`: reads a scraper export |
| `pipeline.py` | Crawl-then-analyze orchestration |
| `schemas.py` | Pydantic input and output models |
| `swot_entries.py` | Flattens `ExtractedInformationByURL` into rows for the backend |
| `prompts/` | System and user prompts for each step and its validator |
| `pyproject.toml` | Package definition (`scadable-llm`) and dependencies |

## Known gaps
- Without a `trace_prefix`, comparison names are inconsistent: the first attempt is named
  `comparison-{attempt}-...`, but retries and validations use `SWOT-...`. The comparison
  parent span is always `comparison-session`, even when a prefix is given. The naming inconsistency must be fixed within the next update.
- Full page Markdown is sent without truncation; very large sites can exceed the model's
  context limit.
- Every extraction validation call resends the scraped pages, which adds to its cost.
- `to_swot_entries()` keeps only strength and weakness claims, which the extraction prompt
  does not ask for.
