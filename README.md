# My fitness coach

A personal calorie, nutrition and training coach, built as a single-page web app.

**Live app:** https://claude.ai/artifact/JhrtvB1bxNBrwRUBPA6z5V (private; sign in to claude.ai)

## What it does

| Area | Features |
| --- | --- |
| Dashboard | Budget − food = remaining hero, quick add row, macro donuts, steps, weight trend with goal projection, calories, protein, streak heatmap |
| Plan | Daily calorie budget, protein, carbs, fat, steps and water from your profile and goal; optional goal date; pace capped at 1% of body weight a week |
| Food | One-tap tiles for fixed foods, AI estimate from text or a photo, quick add, copy yesterday, undo |
| Train | Strength A/B plan by equipment and days a week, cardio and rest days, progression rules |
| Streaks | Calendar with strength, cardio, good-diet and cheat-day marks; diet and training streaks |
| Progress | Weight trend chart, goal date, weekly adaptive check-in (max ±100 kcal a week) |
| Coach | AI coach that reads your plan and last 14 days of logs |

## How it runs

`index.html` is the whole app: HTML, CSS and JavaScript in one file, no build step.

It is designed to run as a **Claude artifact**. Three features come from the Claude artifact runtime (`window.claude.use(...)`):

| Capability | Used for |
| --- | --- |
| `db` + `user` | Private storage of your profile and daily logs, synced across devices |
| `sample` | AI meal estimates and the coach |

Opened outside claude.ai (for example from a local file), the app falls back to the browser's `localStorage` and the AI features are switched off.

## Calculation engine

- BMR: Mifflin-St Jeor. Starting daily burn = BMR × activity factor (1.2–1.9).
- Planned deficit = weekly loss (kg) × 7,700 ÷ 7.
- Food budget = daily burn − deficit, never below BMR or 1,200 kcal.
- Trend weight: exponential smoothing, α = 0.1.
- Weekly check-in: observed burn = average intake − (trend change × 7,700 ÷ days); the plan moves 25% of the gap, capped at ±100 kcal.

All defaults are engineering estimates for personal use, not medical advice.

## Docs

- [`docs/PRD.md`](docs/PRD.md): product requirements and architecture for the full iOS product (v0.1).
