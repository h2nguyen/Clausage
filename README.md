# Clausage

**Pick the right Claude model for the job, within your plan or budget.**

Clausage is a planning tool for people who use Claude in the apps, in Claude Code or through the API. Choose what you're working on, and it answers:

- **Which model and effort level should I start with?** Ten scenarios, each with a recommendation, the reason, and when to step up or down.
- **Should I combine models?** When a team of models pays off, when it doesn't, and what the split saves.
- **How do I set it up?** Files to copy for Claude Code (`settings.json`, subagents) and Python code for the API.
- **Will I hit my limits?** Your pace against the 5-hour window, the weekly limit or a monthly API budget.
- **What does my plan save?** The same work at API prices per request, day, week and month, compared with your subscription.

![Preview of Clausage](preview.png)

**[Open Clausage](https://h2nguyen.github.io/Clausage/www/)**

## Models covered

Data checked on December 22, 2026.

| Model | Best for | Input / output per million tokens |
|---|---|---|
| Fable 5.2 | The hardest reasoning and sessions that run for hours, when Opus falls short | $8 / $40 |
| Opus 5.6 | Default starting point: complex coding, refactors, long analysis, vision | $4 / $20 |
| Sonnet 5.6 | Well-scoped work: bug fixes, data analysis, documents | $2 / $10 |
| Haiku 5.5 | High-volume work with short prompts, subagents | $0.10 / $0.50 up to 100K prompt tokens, then $0.50 / $2.50 |

Each model comes in five effort levels, so the tool compares 20 combinations. Plans: Free, Pro, Max, Ultra, Team Standard, Team Premium and API.

## What's inside

The key figures come first. Everything else opens on demand.

- **Scenarios:** everyday coding, complex features, architecture, code review, long autonomous runs, research, documents, UI and vision, high-volume jobs, live chat
- **Orchestration:** a suggested team per scenario, plus a table of six patterns with Anthropic's measured results
- **Limits and costs:** always in view, with plan use, API cost per request, day, week and month, and what your plan saves
- **Quality against cost:** an interactive chart with two benchmarks
- **All options:** every model and effort level at your pace, in one table
- **Upgrade table:** what changes when you come from an older model
- **Shareable views:** the address keeps plan and scenario, for example [`#plan=pro&task=review`](https://h2nguyen.github.io/Clausage/www/#plan=pro&task=review)

## How the numbers are calculated

**API cost per request** covers cached input, new input with the cache-write price, and output, multiplied by an effort factor. That factor is the model's measured cost per task at the chosen effort, relative to medium.

**Plan use is an estimate.** Anthropic publishes plan sizes as multiples of Pro, not in tokens. The token budgets start from one real reading on the $200 plan (600M tokens per week) and follow the published multiples. A usage plugin's estimate points to the same size: about 600M per week, 300M of it for Fable. Models are weighted by API price, which is an assumption. Compare the result with `/usage` in Claude Code and adjust the budgets in the settings.

**Team savings** depend on an assumed split of requests between the roles.

## Run it locally

There is nothing to build or install. Open the file in a browser:

```bash
git clone https://github.com/h2nguyen/Clausage.git
cd Clausage
open www/index.html
```

`open` is for macOS. On Linux use `xdg-open`, on Windows `start`.

## Update the data

Everything that ages is in the `DATA` block at the top of the script in [`www/index.html`](www/index.html):

| Constant | Content |
|---|---|
| `VERIFIED` | Date of the last check. After 60 days the page shows a notice. |
| `PROMO` | Temporary notice with an end date |
| `MODELS` | Names, IDs, prices, release dates |
| `BENCH`, `BENCH_INFO` | Benchmark scores and costs per effort level, chart axes |
| `PLANS` | Prices, estimated token budgets, defaults |
| `SCENARIOS`, `AGENTS`, `PATTERNS` | Recommendations, subagents, orchestration patterns |
| `OLDER` | Upgrade table |

A few texts in the HTML also name models and numbers: the three findings below the chart, the "Models and prices" row, and the footer.

## Sources

- [Models overview](https://platform.claude.com/docs/en/models/overview), [choosing a model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) and [effort](https://platform.claude.com/docs/en/build-with-claude/effort)
- [API pricing](https://platform.claude.com/docs/en/about-claude/pricing), [plans](https://claude.com/pricing) and [the Ultra plan](https://claude.com/changelog/ultra-plan)
- [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) for the orchestration measurements
- [Opus 5.6 and Sonnet 5.6 launch post](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) for FrontierCode 2.0
- [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models) for the Intelligence Index
- Claude Code docs: [model configuration](https://code.claude.com/docs/en/model-config) and [subagents](https://code.claude.com/docs/en/sub-agents)

## Privacy

All calculations run in your browser. The page has no analytics, no tracking and no cookies. Fonts load from Google Fonts.

## Disclaimer

This tool is for information and planning only. Limits, budgets and cost projections are estimates and can differ from your actual usage. No guarantee is made for accuracy or completeness. Clausage is not affiliated with, endorsed by or supported by Anthropic.

## License

MIT

## Author

**Viet Hai Nguyen**, [me@viethainguyen.de](mailto:me@viethainguyen.de)
