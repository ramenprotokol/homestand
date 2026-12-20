# Homestand

**Checks a minor league team's theme nights against what its own town likes, then proposes swaps that keep every date and sponsor.**

**[Try it in your browser](https://homestand-6az.pages.dev)** (pick a sample club, no sign-up) · [How it works](#how-it-works) · [The study](#the-study) · [What it does not show](#what-it-does-not-show) · [Run it yourself](#run-it-yourself)

[![The Homestand landing page: an illustrated ballpark at night under floodlights, with the line "Theme nights your town will actually like" and the buttons Try a sample club and Use your own](docs/demo.gif)](https://homestand-6az.pages.dev)

<sub>A recording of the live landing page. "Try a sample club" opens a made-up team's calendar in the app.</sub>

A promotions director sells dozens of theme nights a season, and nothing says whether the club's own market likes Bluey more than Margaritaville. Homestand rates each night as a strong, average or weak fit for the town using [Qloo's Taste AI](https://docs.qloo.com/docs/interpreting-affinity-scores) (a service that scores how much people in a place like things), and the director approves or rejects each swap.

Homestand describes local taste. It never forecasts attendance, and [the study](#the-study) explains why.

## What you can do

- **Check** a calendar as a board of cards, one per night, each marked Strong, Average or Weak fit for the town, with the reason one tap away.
- **Fix** weak nights. Each swap shows the new theme, the reason and both scores, and nothing changes until you approve it. Locked nights and sponsors never move, and a kids night only becomes a kids or family theme.
- **Send** the revised calendar as CSV or ICS, plus a one-page memo with the reasoning for sponsors.
- **Use your own** city and calendar (any US or Canadian city), for baseball, basketball, hockey or soccer clubs, or a concert venue's summer dates.
- **Ask from an AI assistant** through the [MCP server](docs/details.md#use-homestand-from-an-ai-assistant-mcp), with no sign-in.

## How it works

```mermaid
flowchart LR
  A[Calendar and city] --> B[Qloo lookup]
  B --> C[Score against 40 towns]
  C --> D[Swap search under the rules]
  D --> E[Director approves]
  E --> F[CSV, ICS and memo]
  G[Language model] -. words the reasons .-> D
```

| Step | Code | What it does |
|---|---|---|
| Qloo lookup | [`client.ts`](src/qloo/client.ts) | Asks how much people within 80 km like each theme, cached on the server for 120 days |
| Scoring | [`score/`](src/app/score) | Compares the town with 40 reference towns and subtracts the town's own average, so a town that likes everything does not light up every card |
| Swaps | [`propose/`](src/app/propose) | Plain TypeScript rules for locks, audience and genre, choosing the best set of swaps together |
| Reasons | [`agent.ts`](src/worker/agent.ts), [`guard.ts`](src/app/guard.ts) | A language model words each reason, and every number it writes must come from the computed facts, or template text is used |
| Exports | [`export/`](src/app/export) | CSV, ICS and the sponsor memo |

Code computes, the model explains. Scoring, constraints and ranking never go through the model. The full rules, the call-by-call Qloo method and the agent loop are in [docs/details.md](docs/details.md#how-homestand-uses-qloo).

## The study

The question was whether, at the same ballpark, the theme with the stronger local Qloo lean drew the bigger crowd. The hypotheses, sample and pass bar were committed before any Qloo request ([pre-registration](study/PREREGISTRATION.md)), and the scores were frozen with a hash before any attendance data was opened ([pull record](study/PULL_RECORD.md)).

- **Result: not proven.** Qloo's local score picked the bigger crowd in 49.1% of 521 pairs (95% interval 43.2% to 54.9%) across 89 baseball clubs. The bar was 55% with the interval's low end above 50%. A guess from a language model with no local data scored 50.6%, mostly ties. This means not detected at this sample size, not disproved. ([results](study/RESULTS.md))
- **Data:** 385 theme nights from 2025 (378 had every score). The MLB schedule data is fetched locally and never stored in this repo ([data rights](DATA_RIGHTS.md)).

## What it does not show

- **It does not predict crowds.** The study covered Minor League baseball only. Basketball, hockey, soccer and venue mode have no sealed test behind them, and no swap is a booking recommendation.
- **Qloo's scores sit near 1 for popular things,** so gaps between towns can be tiny. Gaps under 0.01 are shown as a slight lean, with no pushed swap.
- **16 of the 41 recognised themes are not scored,** because Qloo had no local signal for them.
- **The sample calendars are made up,** with fictional sponsors, for a made-up team and amphitheatre. Homestand is not affiliated with any team, league, artist or brand it names.
- **Live lookups for new cities use the hackathon Qloo key** and stop when it ends. Samples and cities already checked keep working.

The [complete limits](docs/details.md#known-limitations) also cover shared readings between nearby clubs and the free-plan caps.

## Run it yourself

You need Node and npm. A clean clone needs no keys: the Worker uses made-up stand-in data and says "Synthetic demo data".

```bash
npm ci
npm run worker:dev                               # Worker with synthetic Qloo answers, no network
VITE_API_BASE=http://127.0.0.1:8788 npm run dev  # front end, in a second terminal
npm test && npm run typecheck && npm run lint && npm run build
```

Real Qloo data, the browser tests and deployment are in [docs/details.md](docs/details.md#run-it-locally).

## Credits

Built for the Qloo Agentic Hackathon 2026. Qloo's Taste AI supplies the local taste readings, shown with Qloo attribution. MLB schedule data is used for the study only, under the notice in [DATA_RIGHTS.md](DATA_RIGHTS.md). Who did what is in the [build log](BUILD_LOG.md).

Built by [Ramen Protocol](https://ramenprotokol.pages.dev) with AI agents. [MIT license](LICENSE).
