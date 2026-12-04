# Decodo tools for CrewAI

![Python](https://img.shields.io/badge/python-3.10%20%E2%80%93%203.13-green)
![License](https://img.shields.io/badge/license-MIT-blue)

[Decodo Web Data API](https://help.decodo.com/docs/web-data-api-introduction) tools for [CrewAI](https://www.crewai.com). Give your agents live web pages and search results.

Full guide: [**help.decodo.com/docs/crewai**](https://help.decodo.com/docs/crewai)

| Tool | Name shown to the agent | What it does |
| --- | --- | --- |
| `DecodoWebScraperTool` | `Decodo Web Scraper` | Scrapes any public URL and returns the page as Markdown. |
| `DecodoSearchTool` | `Decodo Search` | Searches Google or Amazon and returns the parsed results as JSON. |
| `DecodoEcommerceTool` | `Decodo Ecommerce` | Gets product details or search results from Amazon, Walmart or Target as JSON. |
| `DecodoSERPTool` | `Decodo SERP` | Gets Google or Bing results pages, with paging, or a Google AI Mode answer as JSON. |

## Requirements

- Python 3.10 to 3.13
- A Decodo Web Data API key. Basic authentication tokens from older plans don't work with these tools.
- An LLM key for CrewAI itself, since the crew calls its own model. See [Usage](#usage).

## Installation

```bash
pip install decodo-crewai
```

This pulls in `crewai` 1.15.9 or newer (the first version with `ToolFailure`) and the Decodo [Python SDK](https://help.decodo.com/docs/python-sdk) (`decodo-sdk`) 2.5.0 or newer.

## Credentials

Copy your API key from your Web Data API subscription on the [Decodo dashboard](https://dashboard.decodo.com/web-data/playground) and set it as an environment variable:

```bash
export DECODO_API_KEY="<api_key>"
```

Or pass it to each tool:

```python
DecodoWebScraperTool(api_key="<api_key>")
```

A tool raises `ValueError` as soon as you create it if no key is found, so a missing key fails at startup rather than on the crew's first web request.

> **Warning:** These tools take an API key only. The basic authentication token from older plans (a base64-encoded `username:password`) is not supported, even though the Python SDK accepts one.

## Usage

CrewAI calls its own LLM, so you need a key for that as well as the Decodo key. CrewAI defaults to OpenAI's `gpt-4.1-mini`:

```bash
export DECODO_API_KEY="<api_key>"
export OPENAI_API_KEY="<openai_api_key>"
```

```python
from crewai import Agent, Crew, Task

from decodo_crewai import DecodoSearchTool, DecodoWebScraperTool

researcher = Agent(
    role="Researcher",
    goal="Find and summarize up-to-date information from the web",
    backstory="You search the web, read the most relevant pages and report what they say.",
    tools=[DecodoSearchTool(), DecodoWebScraperTool()],
)

task = Task(
    description="Find the three most recent announcements about {topic} and summarize each one.",
    expected_output="Three bullet points, each with a one-sentence summary and the source URL.",
    agent=researcher,
)

crew = Crew(agents=[researcher], tasks=[task])
print(crew.kickoff(inputs={"topic": "solid-state batteries"}))
```

To use another model, set `MODEL`, for example `MODEL=gpt-4.1`. Other providers need their CrewAI extra and key, for example `pip install "crewai[anthropic]"` with `ANTHROPIC_API_KEY` and `MODEL=anthropic/<model>`.

The tools can also be called directly, without an agent:

```python
from decodo_crewai import DecodoSearchTool, DecodoWebScraperTool

print(DecodoWebScraperTool().run(url="https://ip.decodo.com"))
print(DecodoSearchTool().run(query="mechanical keyboard", source="amazon"))
```

For a complete multi-agent example, see the [research crew](https://github.com/Decodo/crewAI/tree/main/examples/research_crew): a researcher, an analyst and a writer that turn any topic into a cited report.

## Which tool to give an agent

The four tools overlap on purpose, but an agent handed all of them has three ways to search Google. Narrow the list to what the task needs:

- **Reading a known URL:** `DecodoWebScraperTool`. It is the only tool that returns Markdown, and the only one that truncates.
- **Broad research:** `DecodoSearchTool` with `source="google"`. The lightest of the three JSON tools.
- **Deeper or non-Google results:** `DecodoSERPTool`, for paging past the first page, for Bing, or for a Google AI Mode answer.
- **Product data:** `DecodoEcommerceTool`, for Walmart and Target, for one product by ID, or for a US ZIP code. For Amazon delivery outside the US, reach for `DecodoSearchTool` with `source="amazon"`: its `geo` accepts a two-letter country code, while `DecodoEcommerceTool` describes `zip_code` as a US ZIP, so an agent will not think to put a country code there.

## Tools

Every tool takes `api_key` when you create it, defaulting to `DECODO_API_KEY`. The arguments below that are the ones the agent fills in on each call.

### DecodoWebScraperTool

| Argument | Type | Description |
| --- | --- | --- |
| `url` | `str` | Full URL of the page to scrape. |
| `geo` | `str`, optional | Country to send the request from, e.g. `United States`. |
| `js_render` | `bool`, optional | Open the page in a headless browser. Needed for pages that load content with JavaScript, and worth retrying with when a page returns a challenge or a near-empty body. |

Returns the page as a Markdown string.

| Constructor option | Default | Description |
| --- | --- | --- |
| `api_key` | `DECODO_API_KEY` | Decodo Web Data API key. |
| `max_chars` | `45000` | Markdown longer than this is truncated to keep the page within the agent's context. |

When a page is truncated the tool adds a last line giving the kept and the full character counts, so the agent knows it did not get the whole page. Lower `max_chars` when an agent reads several pages in one task:

```python
DecodoWebScraperTool(max_chars=15_000)
```

### DecodoSearchTool

| Argument | Type | Description |
| --- | --- | --- |
| `query` | `str` | Search query. |
| `source` | `"google"` or `"amazon"`, optional | `google` (default) for web results, `amazon` for product listings. |
| `geo` | `str`, optional | Google: a country name, e.g. `United States`. Amazon: a US ZIP code, e.g. `10001`, or a two-letter country code for delivery outside the US, e.g. `DE`. |

### DecodoEcommerceTool

Arguments the agent fills in. Pass either `product_id` or `query`, not both:

| Argument | Type | Description |
| --- | --- | --- |
| `store` | `"amazon"`, `"walmart"` or `"target"` | Store to look up. |
| `product_id` | `str`, optional | One product's details. Amazon: the ASIN, e.g. `B09H74FXNW`. Walmart or Target: the product ID from the product URL. |
| `query` | `str`, optional | Search the store's products instead. |
| `zip_code` | `str`, optional | US ZIP code for prices and availability at that delivery location, e.g. `10001`. |

Target pages are rendered in a headless browser and can take close to a minute.

### DecodoSERPTool

| Argument | Type | Description |
| --- | --- | --- |
| `query` | `str` | Search query. |
| `engine` | `"google"`, `"bing"` or `"google_ai_mode"`, optional | `google` (default) or `bing` for a results page; `google_ai_mode` for Google's AI-written answer and the sources it cites. |
| `page` | `int`, optional | Results page to fetch, starting at 1. Ignored by `google_ai_mode`. |
| `geo` | `str`, optional | Country to search from, e.g. `United States`. |

Bing results are rendered in a headless browser and can take over a minute.

## Response size

> **Note:** The three JSON tools return the full parsed response, with no truncation. An Amazon search comes back as roughly 117,000 characters, which is enough to crowd a small context window and show up on your LLM bill. `max_chars` only applies to `DecodoWebScraperTool`.

Give the JSON tools to an agent whose task needs the whole result set, and keep broad research on `DecodoSearchTool` with `source="google"`.

## Errors

When a request fails, for example because of an invalid API key, a rate limit, a page that returns `404` or a network error that keeps the request from reaching Decodo, the tools return a CrewAI `ToolFailure` instead of raising. The agent sees what went wrong and can retry or change course, and CrewAI records the failure according to the agent's `tool_failure_policy`.

Each failure carries a `code`, and the ones worth retrying are marked `retryable`:

| `code` | When it happens | Retryable |
| --- | --- | --- |
| `authentication_failed` | Decodo rejected the API key | No |
| `invalid_params` | Decodo rejected the request parameters | No |
| `rate_limited` | You hit the rate limit for your subscription | Yes |
| `timeout` | The request to Decodo timed out | Yes |
| `network_error` | The request never reached Decodo | Yes |
| `empty_response`, `empty_content` | Decodo returned no results, or a result with no content | No |
| An HTTP status, e.g. `404` or `503` | The target responded with that status | `429` and `5xx` only |

## Contributing

See [CONTRIBUTING.md](https://github.com/Decodo/crewAI/blob/main/CONTRIBUTING.md). Releases are automated from PR titles.

## License

[MIT](https://github.com/Decodo/crewAI/blob/main/LICENSE)
