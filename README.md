# Deep Research for Open WebUI

A toggle filter for [Open WebUI](https://github.com/open-webui/open-webui) that adds a **Deep Research** button to the chat input. Turn it on and your question goes through several rounds of reasoning, searching and reading before the model you have selected writes a cited report. Turn it off and chat behaves normally.

It uses the web search engine and model connections you have already set up in Open WebUI, so there are no extra API keys.

## How it works

1. The model looks at what is known and what is missing, then picks the searches for this round. Its reasoning is shown in the chat status.
2. Each query runs through Open WebUI's configured search engine.
3. The full text of the top pages is fetched with Open WebUI's own page loader. If a page can't be loaded, its search snippet is used instead.
4. This repeats until the model decides it has enough evidence or the round limit is reached.
5. The numbered sources go into the prompt and are attached as clickable citations. Your selected model writes the report.

The current date is added to the prompts so that words like "latest" and "this year" are not read against the model's training cutoff.

Pressing Stop or deleting the chat ends the research.

## Requirements

- Open WebUI 0.6.0 or later
- A web search engine configured under **Admin Panel > Settings > Web Search**

## Install

1. In Open WebUI, go to **Admin Panel > Functions** and create a new function.
2. Paste in the contents of [`main.py`](main.py) and save.
3. Enable the function, then either make it global or turn it on for specific models in the model settings.
4. In a chat, switch on **Deep Research** and ask your question.

## Settings

Edit these from the function's Valves.

| Valve | Default | What it does |
| --- | --- | --- |
| `MODEL` | blank | Model used to plan the searches. Blank uses the model selected in the chat, which always writes the final report. |
| `MAX_ITERATIONS` | 4 | Maximum research rounds |
| `MIN_ITERATIONS` | 2 | Rounds to run even if the model thinks it has enough |
| `QUERIES_PER_ITERATION` | 4 | Searches per round |
| `RESULTS_PER_QUERY` | 5 | Results kept per search |
| `FETCH_FULL_CONTENT` | true | Read full pages instead of only search snippets |
| `MAX_PAGES_TO_FETCH` | 10 | Pages read per round |
| `CONTENT_CHAR_LIMIT` | 4000 | Characters kept from each page |
| `TEMPERATURE` | 0.3 | Temperature for the planning calls |

At the defaults, a full run can put up to about 160,000 characters of page text into the prompt. For a local model with a small context window, lower `MAX_ITERATIONS`, `MAX_PAGES_TO_FETCH` or `CONTENT_CHAR_LIMIT`.

## Troubleshooting

- **"no web search engine configured"**: set an engine in the Web Search settings. The status message also lists what the filter found in each place it looked.
- **"reasoning step returned nothing"**: the planning model failed or did not return valid JSON. The filter carries on with template queries, but results are usually better with a different `MODEL`.
- **"Open WebUI internals not found"**: this version of Open WebUI has moved the internal functions the filter relies on.

## License

MIT
