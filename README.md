# Clausage

**Optimize your AI tool usage — plan, model & budget — never hit rate limits again.**

Clausage is a client-side planning tool that helps you find the optimal combination of subscription plan, model, and budget for your Claude (Anthropic) usage. It answers the questions every Claude user eventually asks:

- **Will I hit rate limits?** — See exactly when your 5-hour window or weekly cap runs out at your actual pace.
- **Which model fits my workload?** — Get a recommendation for the highest-quality model your plan can sustain.
- **Am I getting value for money?** — Compare your subscription cost against API pay-as-you-go pricing.
- **Can I be smarter about it?** — Explore a multi-model agent team strategy that maximizes quality within your token budget.

![The preview of Clausage](preview.png)

Click here to access the [Clausage website tool](https://h2nguyen.github.io/Clausage/www/).

## Features

- **5 plan profiles** — Free, Pro, Max 5x, Max 20x, and API pay-as-you-go, each with realistic defaults
- **8 model × effort combinations** — Opus, Sonnet, and Haiku at different effort levels with estimated token costs
- **Live gauges** — Token usage (subscription) or cost burn rate (API) updating in real time as you adjust sliders
- **Cost comparison** — Monthly API equivalent cost vs. subscription price with savings percentage
- **Single-model recommendation** — Auto-picks the highest quality model that fits, with reality check at your pace
- **Multi-model strategy** — Agent team optimizer that assigns different models to different roles (executor, planning, review, utility)
- **Per-model breakdown table** — All 8 models compared side-by-side with safe rates, bottlenecks, and window fill times
- **Responsive sidebar** — Push layout with toggle, works on desktop and mobile
- **Zero dependencies** — Single HTML file, no build step, no server, no data collection

## How It Works

All calculations run entirely in your browser. You configure:

| Parameter             | What it controls                                               |
|-----------------------|----------------------------------------------------------------|
| **Plan**              | Token budget (5-hour window + weekly cap) or API budget        |
| **Hours / Day**       | How many hours you actively use Claude per day                 |
| **Days / Week**       | How many days per week                                         |
| **Reqs / Hour**       | Your actual request pace — the key reality-check input         |
| **Context / Request** | Extra input tokens from conversation history, files, and tools |

The planner then calculates safe request rates per model at an 80% safety margin and shows whether your pace fits within the plan's limits.

## Important Disclaimer

This tool is for **informational and planning purposes only**. All calculations are based on heuristic estimates and publicly available information. Anthropic does not publish exact token quotas for subscription plans. Actual usage may differ significantly depending on task complexity, conversation length, model behavior, and prompt caching. **No guarantee is made regarding the accuracy, completeness, or reliability of the results.** This tool is not affiliated with, endorsed by, or officially supported by Anthropic.

## Tech Stack

- Single-file HTML/CSS/JS — no frameworks, no build tools
- [DM Sans](https://fonts.google.com/specimen/DM+Sans) via Google Fonts
- Responsive design with CSS `clamp()` for adaptive font scaling
- Deployable to GitHub Pages, Netlify, or any static hosting

## Usage

Open `clausage.html` in any modern browser — or visit the hosted version:

👉 **[Live Demo](https://h2nguyen.github.io/Clausage/www/index.html)**

## Local Development

No setup required. Just open the file:

```bash
# Clone the repo
git clone https://github.com/h2nguyen/Clausage.git
cd clausage
 
# Open in browser
open clausage.html
```

## Data Sources

- **API pricing**: [platform.claude.com](https://platform.claude.com/docs/en/about-claude/pricing)
- **Plan details**: [claude.ai/pricing](https://claude.ai/pricing), [support.claude.com](https://support.claude.com)
- **Model benchmarks**: Anthropic documentation, Artificial Analysis, community tools

## License

MIT

## Author

**Viet Hai Nguyen** — [me@viethainguyen.de](mailto:me@viethainguyen.de)