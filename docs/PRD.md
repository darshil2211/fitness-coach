# AI fitness companion — PRD and architecture v0.1

Dec 13, 2026 · @Ramesh Patil

## Executive summary

Build a native iOS app (SwiftUI + Supabase/PostgreSQL + Claude API) around one trusted daily number: how much you can still eat today, calculated from a single energy ledger that never double-counts wearable calories and adapts to your real weight trend. The MVP ships with Apple Health. Fitbit follows in v1.1, after Google's verification. The target is a TestFlight beta about 21 weeks after kickoff.

Figures marked **ENGINEERING ESTIMATE** are mine and need validation. Figures with a link come from the source named.

### Five corrections to the brief

| # | Brief says | Problem | Decision |
| --- | --- | --- | --- |
| 1 | Integrate Fitbit through its official API and OAuth | The legacy Fitbit Web API was switched off in autumn 2026. Its replacement, the Google Health API, uses Google OAuth. Most of its scopes are restricted: unverified apps are capped at 100 users, and an annual third-party security assessment (CASA) is required ([Google](https://developers.google.com/health/app-verification)). | Build on the Google Health API, never the old Fitbit API. Apple Health is the MVP integration. Fitbit ships in v1.1, once verification passes. |
| 2 | Sync Apple HealthKit data automatically | HealthKit has no server API. Data lives on the iPhone, is encrypted while the phone is locked, and background delivery stops after 1–2 weeks of not opening the app ([Apple DTS](https://developer.apple.com/forums/thread/761045)). | The iPhone app is the sync agent. Every screen shows a "last updated" time. Sync runs on app open, on background delivery and on refresh. |
| 3 | Dashboard example: deficit = 2,500 − 1,450 = 1,050 kcal | That compares a whole day's expenditure with a half day's eating. Mid-afternoon, it would show a 1,050 kcal deficit when the planned deficit is 300. | Show *planned* deficit and *projected end-of-day* deficit. Never show deficit computed from partial intake. |
| 4 | MVP includes Fitbit, photo AI, workouts, AI coach, analytics | That is 12+ months of work for a small team and delays learning whether people return every morning. | MVP = onboarding, engine, food logging (search, barcode, natural language), Apple Health, weight trend, dashboard, basic coach. Photo AI, workout programs and Fitbit come in v1.1–v1.2. |
| 5 | "AI coach" as the differentiator | Every major tracker now sells AI features, so it doesn't set the app apart. | The differentiator is the trustworthy energy ledger + adaptive targets + Indian and Canadian food coverage. The AI explains and logs; it never invents numbers. |

### Decisions you need to make

1. Launch market: Canada first (recommended), or Canada + India together?
2. Team and budget: who builds it (in-house hire, contractors, agency)? This sets the cost (section 15 gives person-weeks, not rates).
3. Working name and brand, needed before App Store and Google verification submissions.

## Product definition

The product answers one question each morning: "What do I do today to stay on track?". It answers in one screen, from data the user didn't have to type.

### Problem

| Problem | Root cause | What the product does |
| --- | --- | --- |
| Users juggle 3–5 apps (watch, food log, gym log, scale) | Each app owns one slice of data and no one reconciles them | One ledger pulls food, activity, workouts and weight into one daily view |
| Calorie targets feel wrong after a few weeks | Static formulas miss individual metabolism, and wearable burn estimates are noisy | Targets adapt weekly to the actual weight trend |
| "Eat back your exercise" causes stalls | Apps add wearable active calories on top of a TDEE that already counts typical activity | One source of truth for expenditure. Only activity *above* the user's baseline can earn extra food, capped and opt-in |
| Indian and other non-US meals are hard to log | Databases are US-centric; home-cooked dishes have no barcode | Indian dish library (built on IFCT 2017) + natural-language logging ("2 rotis, 1 katori dal") |
| Users quit after a bad day | Red numbers and streak loss feel like failure | Weekly trend framing, no guilt messages, "tomorrow plan" after a miss |

### Target users (recommended for launch; validate in beta)

| Segment | Profile | Why first |
| --- | --- | --- |
| Primary | Adults 25–50 in Canada with a fat-loss or recomposition goal who already own an Apple Watch or iPhone | HealthKit gives activity data on day one; iOS users pay for subscriptions |
| Wedge | South Asian households in Canada (and later India) | Food logging for their cuisine is poorly served; word of mouth within communities |
| Later | Fitbit / Pixel Watch owners | Needs Google Health API verification (v1.1) |

Out of scope at launch: under-18 users, pregnancy, clinical conditions needing medical nutrition therapy, competitive athletes.

### Unique selling proposition

**One honest number.** The app tells you how much you can still eat today and what to do next. Its expenditure figure comes from one reconciled ledger that learns from your weight trend. It handles the food your family actually cooks.

Three supporting promises:

1. **No double counting.** Each calorie figure shows its source and how it was calculated.
2. **Adaptive, but calm.** Targets move weekly, by small steps, based on the trend rather than the daily scale reading.
3. **Your food, your watch.** Indian and Canadian foods, Apple Health now, Fitbit next.

## Competitive analysis

No current product combines adaptive nutrition targets, wearable activity and workout tracking in one free-core app with strong Indian food coverage. That combination is the opening. The strengths and gaps below are my product assessment, not measured data.

| Product | What it does best | Gap we exploit | What we borrow (concept, not UI) |
| --- | --- | --- | --- |
| MyFitnessPal | Largest food database, many integrations | Crowdsourced entries vary in accuracy; busy UI; adds exercise calories to the food budget by default | Fast barcode and meal-copy flows |
| MacroFactor | Adaptive expenditure algorithm that recalculates TDEE from intake and weight trend ([review](https://nutrola.app/en/blog/how-much-does-macrofactor-cost-now-2026)) | No free tier at all; workouts sold as a separate app/bundle from 2026 ([NutriScan](https://nutriscan.app/blog/posts/macrofactor-cost-2026-free-version-29f5edc98b)) | Weekly check-in, trend weight, small target steps |
| Cronometer | Micronutrient depth, verified data | Dense, dated interface; no adaptive targets | Data-quality badges on food entries |
| Lose It! | Simple onboarding for beginners | Premium price doubled in 2026 ([NutriScan](https://nutriscan.app/blog/posts/best-calorie-tracker-app-pay-for-2026-01645f5ab5)); static targets | Friendly onboarding tone |
| Fitbit app | Hardware-linked activity, sleep, heart rate | Food logging is secondary; data tied to one device family | Daily activity summary layout |
| Apple Fitness | Activity rings: one glance, clear closure | No nutrition, no weight goal | Ring metaphor for daily completion |
| Strava | Social cardio, routes, segments | No nutrition or body goal | Personal records and milestones |
| WHOOP | Recovery and strain framing | Needs its own band and membership; no food | Plain-language recovery context (without claiming a clinical score) |

### Where we position

| Dimension | MFP | MacroFactor | Cronometer | Fitbit | **Ours** |
| --- | --- | --- | --- | --- | --- |
| Adaptive calorie target | No | Yes | No | No | **Yes, free** |
| Wearable activity in the same view | Partial (sync) | Partial | Partial | Yes | **Yes** |
| Workout logging | Basic | Separate app | Basic | Yes | **Yes (v1.1)** |
| Indian dishes, home portions | Crowdsourced | Limited | Limited | Limited | **Curated** |
| Free core plan | Yes | No | Yes | Yes | **Yes** |

The comparison cells are my assessment from public descriptions. Confirm them during the beta research sprint (M6) before using any in marketing.

## Feature breakdown and MVP scope

The MVP holds 13 features, chosen to prove one behaviour: users open the app each morning and log at least two meals a day. Everything else waits until retention data justifies it.

| Area | Feature | Release | Tier | Why this release |
| --- | --- | --- | --- | --- |
| Account | Sign in with Apple, email; data export; account deletion | MVP | Free | App Store requirement; privacy promise |
| Onboarding | Profile, goal, rate, activity level, units, plan reveal | MVP | Free | Creates the plan |
| Engine | BMR, TDEE, targets, timeline, weekly adaptive check-in | MVP | Free | Core USP; safety-relevant |
| Dashboard | Food budget ring, macros, steps, weight trend, "next action" card | MVP | Free | The daily screen |
| Nutrition | Search (generic + branded), barcode, recent/favourites, copy meal, quick-add kcal | MVP | Free | Logging speed drives retention |
| Nutrition | Natural-language logging ("2 eggs, 2 slices toast, banana") | MVP | Free (fair-use cap) / Premium (unlimited) | Fastest logging path; strong fit for Indian home food |
| Nutrition | Indian dish library with home portions (katori, roti, cup) | MVP | Free | Wedge segment |
| Nutrition | Saved meals, custom foods | MVP | Free | Low effort, high repeat use |
| Nutrition | Recipes with per-serving nutrients | v1.1 | Free | Needed but not day-one |
| Nutrition | Photo recognition | v1.1 | Premium | Costly; estimates need careful UX |
| Activity | Apple Health: steps, active + resting energy, workouts, weight, sleep, heart rate | MVP | Free | Zero-entry data |
| Activity | Fitbit / Pixel via Google Health API | v1.1 | Free (one source) | Blocked by Google verification |
| Activity | Manual workout logging: sets, reps, weight, PRs | v1.1 | Free | Brief requirement; second loop after food |
| Activity | Workout programmes and weekly plan | v1.2 | Premium | Needs logging data first |
| Progress | Trend weight, 7/30/90 day/6 month/1 year views, goal ETA | MVP | Free | Shows the engine working |
| Progress | Body measurements, body-fat %, progress photos (on-device) | v1.1 | Free | Optional |
| Health | Sleep and resting HR trends (no invented recovery score) | v1.1 | Free | Context for the coach |
| Health | Hydration log, goal, reminders | MVP | Free | Cheap to build |
| AI coach | Morning briefing, evening review, Q&A on own data | MVP (basic) | Free: briefing; Premium: chat | Explains the plan |
| Motivation | Smart notifications, streaks with freeze days, milestones | MVP | Free | Retention |
| Motivation | Weekly challenges | v1.2 | Premium | Needs a user base |
| Platform | Android (Health Connect) | v2 | — | After iOS product-market fit |

### Deliberately left out

- Social feed and leaderboards: they encourage comparison, which the brief rules out.
- Meal plans and grocery lists: high content cost; revisit after v1.2.
- "Recovery score": no clinically validated basis without HRV and sleep-stage data from every user.

## Calculation engine

The engine keeps one number for daily expenditure, the **Plan TDEE**, which changes at most once a week. The food budget comes from it. Wearable calories never add to it automatically. All constants below are **ENGINEERING ESTIMATE** defaults that need review by a registered dietitian before launch.

### Definitions and source of truth

| Term | Meaning | Source of truth |
| --- | --- | --- |
| BMR | Energy at complete rest | Mifflin-St Jeor equation (below) |
| Resting energy | Device estimate of BMR-like burn | HealthKit `basalEnergyBurned`: displayed for information only |
| Active energy | Energy from movement above rest | HealthKit `activeEnergyBurned`; Google Health `active-energy-burned`, which excludes basal burn ([Google](https://developers.google.com/health/migration/api-specifications)) |
| Plan TDEE | Expenditure the plan uses for a typical day | Starts at BMR × activity factor, then adapts weekly from weight trend |
| Food budget | What the user may eat today | Plan TDEE − planned deficit (+ optional activity credit) |
| Planned deficit | Daily gap set by the chosen rate of change | Goal settings |
| Projected deficit | Expected end-of-day gap | Plan TDEE + today's activity credit − projected intake |

### Formulas

BMR (Mifflin-St Jeor; W = kg, H = cm, A = years; s = +5 male, −161 female, −78 if the user doesn't choose):

```latex
BMR = 10W + 6.25H - 5A + s
```

Starting TDEE uses the standard activity factors 1.2 / 1.375 / 1.55 / 1.725 / 1.9. The factor already *includes* the user's typical exercise:

```latex
TDEE_0 = BMR \times f_{activity}
```

Planned deficit from the chosen weekly rate r (kg per week), using about 7,700 kcal per kg of body weight (a common approximation; real tissue energy varies):

```latex
D = \frac{r \times 7700}{7}
```

Food budget, with an optional activity credit c (default 0 for loss goals, user can choose 0.25 or 0.5; capped at 300 kcal). Only active energy *above* the user's 28-day median counts:

```latex
Budget = TDEE_{plan} - D + c \times \max(0,\ E_{active,today} - \tilde{E}_{active,28d})
```

Trend weight (exponential smoothing, α = 0.1) so a single heavy morning doesn't move anything:

```latex
T_t = T_{t-1} + 0.1 \times (W_t - T_{t-1})
```

Weekly adaptive check-in, over the last 14 days. It runs only with at least 10 logged days and 4 weigh-ins; otherwise targets stay the same and the app says why:

```latex
TDEE_{obs} = \overline{intake} - \frac{(T_{end} - T_{start}) \times 7700}{days}
```

```latex
TDEE_{plan,new} = TDEE_{plan} + \mathrm{clamp}(0.25 \times (TDEE_{obs} - TDEE_{plan}),\ -100,\ +100)
```

### Macro, step and water defaults (ENGINEERING ESTIMATE)

| Target | Default | Rule |
| --- | --- | --- |
| Protein | 1.6 g/kg of goal-adjusted weight | Range 1.2–2.2 g/kg, user-editable |
| Fat | ≥ 0.6 g/kg and ≥ 20% of kcal | Floor protects hormonal health |
| Carbohydrate | Remainder of budget | — |
| Fibre | 14 g per 1,000 kcal | Display target, not enforced |
| Steps | 14-day median + 1,500, max 10,000 at start | Raised 500/week when hit 5 of 7 days |
| Water | 30 ml/kg, user-editable | Reminders optional |

### Safety rails (non-negotiable, free tier)

| Rule | Default | Behaviour |
| --- | --- | --- |
| Max rate of loss | 1.0% body weight/week (default offer 0.5%) | Faster rates can't be selected |
| Intake floor | max(BMR, 1,200 kcal) | Budget never shown below floor; app suggests a slower rate instead |
| Low BMI | BMI < 18.5 | Weight-loss goals blocked; maintenance or strength goals only |
| Excluded users | Under 18, pregnant or breastfeeding | Onboarding stops loss plans and suggests seeing a professional |
| Overexercise | Never | No message ever suggests burning off food already eaten |

### Worked example (the brief's numbers)

| Line | Value | How |
| --- | --- | --- |
| Plan TDEE | 2,500 kcal | From onboarding + adaptation |
| Planned deficit | 400 kcal | r = 0.36 kg/week |
| Food budget | 2,100 kcal | 2,500 − 400 |
| Eaten so far (15:00) | 1,400 kcal | Food log |
| **Remaining** | **700 kcal** | 2,100 − 1,400 |
| Active energy today (wearable) | 450 kcal | Shown, *not* added |
| 28-day median active energy | 380 kcal | Baseline already inside Plan TDEE |
| Activity credit (if user set c = 0.5) | 35 kcal | 0.5 × (450 − 380) |
| Projected deficit | 400 kcal (365 with credit) | If the user eats exactly to budget |

Onboarding example: a 40-year-old man, 175 cm, 85 kg, lightly active. BMR = 850 + 1,093.75 − 200 + 5 = 1,749 kcal. TDEE₀ = 1,749 × 1.375 = 2,405 kcal. At 0.5%/week (0.425 kg) the deficit is 468 kcal, so the budget is 1,937 kcal. Losing 10 kg then takes about 24 weeks before adaptation. The app shows this as a range, because expenditure falls as weight falls.

## User journeys

Five journeys cover 90% of usage (ENGINEERING ESTIMATE). The first two decide retention.

### J1 — First launch to plan (target under 3 minutes)

1. Welcome: the one-line promise, then Continue with Apple.
2. Goal: lose / gain muscle / maintain / get fitter / train for an event.
3. Body: age, sex (with an option not to say), height, weight, units (kg/lb, cm/ft-in). The safety checks run here.
4. Target: target weight + pace slider (slower / recommended / faster), showing the ETA range live.
5. Lifestyle: activity level (5 plain-language cards), workouts per week, diet style and restrictions (vegetarian, eggetarian, Jain, halal, vegan, allergies).
6. Plan reveal: food budget, protein, steps, ETA, each with a "how we calculated this" sheet.
7. Connect Apple Health (skippable). The permission explainer lists each data type and why it's needed.
8. Notifications (skippable) → dashboard with a "log your first meal" card.

### J2 — Daily loop

1. 07:30 morning briefing notification. The user opens to the dashboard: budget, yesterday in one line, one suggested action.
2. Logs breakfast by typing "2 aloo paratha, 1 bowl curd". The parser returns items, portions and kcal; the user confirms in one tap.
3. Mid-day: steps sync from Apple Health. The "next action" card updates ("3,200 steps to go — a 25-minute walk").
4. Dinner: logs via recent meals or barcode.
5. 21:00 evening review: what was hit, what was missed, tomorrow's focus. No red failure states.

### J3 — Weekly check-in (Monday)

1. Card: "Your plan was updated" → trend weight change, average intake, new Plan TDEE (± kcal) and why.
2. The user accepts, or keeps last week's targets.
3. If data was insufficient: "Not enough logs to adjust; targets unchanged" plus a tip.

### J4 — Missed or over-budget day

1. Evening review shows the over-run neutrally: "About 450 kcal over plan today."
2. Tomorrow's budget is **not** cut. The weekly average still shows on-track or slightly behind.
3. The coach offers one practical suggestion (protein-forward breakfast, a walk), never compensatory exercise.

### J5 — Ask the coach

1. "Why has my weight stopped changing?"
2. The coach reads 28 days of trend, intake adherence, logging gaps and sleep, then answers with the numbers it used, linked to the charts.
3. If data is missing, it says what's missing and doesn't guess.

## Screen-by-screen UI/UX spec

The app has five tabs (Home, Nutrition, Activity, Progress, Coach) plus a profile sheet. Each screen leads with one number and reveals detail on tap. Every data card shows its source and "updated hh:mm".

### Home

| Screen | Purpose | Key components | Empty / stale / error state |
| --- | --- | --- | --- |
| Dashboard | Status + next action in 3 seconds | Hero ring: food remaining (eaten · budget); 3 macro bars; steps ring; weight trend sparkline + ETA; "Next action" card; daily completion strip (5 dots, not a % score) | No logs: "Log your first meal" card. Stale sync: grey timestamp + pull to refresh. Health access denied: inline reconnect card |
| Energy detail sheet | Explain the number | Plan TDEE → deficit → budget → eaten → remaining as a vertical waterfall; active energy shown separately and marked "not added" | Tooltip on every line with formula |
| Morning briefing | Today's plan | 3 lines max, 1 action button | No data: generic plan from targets |
| Evening review | Close the day | Hit/missed list, tomorrow's focus, "adjust nothing" reassurance | — |

### Nutrition

| Screen | Purpose | Key components | States |
| --- | --- | --- | --- |
| Food diary | Today's meals | Meal sections (breakfast, lunch, dinner, snacks, pre/post-workout); swipe to edit/delete; copy from yesterday | Empty meal shows a "+" row only |
| Add food | Fastest path to a log | One field: search / type a sentence; tabs Recent · Favourites · My foods; barcode button; quick-add kcal | Offline: recent + favourites only |
| Parse review | Confirm AI-parsed meal | Item rows with portion stepper (katori, piece, g, cup), match confidence, swap-match link | Low confidence: item highlighted, user must pick |
| Food detail | Nutrients and portions | Serving picker, macro bar, data-source badge (IFCT / USDA / CNF / brand / user) | — |
| Barcode | Scan packaged food | Camera view, haptic on hit | Not found: create food from label |
| Nutrition insights | Weekly averages | Average kcal vs budget, protein adherence, top foods | < 3 days logged: hidden |

### Activity

| Screen | Purpose | Key components | States |
| --- | --- | --- | --- |
| Today | Movement summary | Steps, distance, active energy, exercise minutes, workouts list with source icons | Not connected: connect card |
| Workout log (v1.1) | Record strength sessions | Exercise picker, set rows (reps × kg), rest timer, PR flag | — |
| History | Trends | Week/month bars for steps and active energy | — |
| Sleep & recovery (v1.1) | Context only | Duration, consistency, resting HR trend; no composite score | Missing data: hide card |

### Progress

| Screen | Purpose | Key components | States |
| --- | --- | --- | --- |
| Weight | Long-term trend | Scale dots + trend line; 7D/30D/90D/6M/1Y; weekly average; lost/remaining; ETA range | < 4 weigh-ins: trend hidden, prompt |
| Log weight | Quick entry | Numeric pad, date, optional note; auto-import from Apple Health | — |
| Weekly report | Check-in | Plan change card (J3) | Insufficient data message |
| Body (v1.1) | Measurements, body-fat, photos | Photos stay on device by default | — |

### Coach

| Screen | Purpose | Key components | States |
| --- | --- | --- | --- |
| Chat | Q&A on own data | Suggested questions, answer cards with cited numbers and links to charts, "data used" disclosure | Free tier limit reached: upgrade sheet; safety topics never paywalled |

### Profile & settings

Goal and pace, targets override, units, connected sources with priority order, notifications, privacy (export, delete, AI data use toggle), subscription.

### Design system principles

| Element | Rule |
| --- | --- |
| Type | SF Pro with Dynamic Type at all sizes; numbers in SF Pro Rounded, tabular figures |
| Colour | Neutral base; one brand accent; semantic colours for nutrients (protein, carbs, fat) used consistently across all charts; no red for "over budget" (use amber) |
| Layout | 8 pt grid, 16 pt margins, cards with continuous-corner radius |
| Charts | Swift Charts; max one chart per card; labels on the data, not in legends |
| Motion | Ring fill on log (spring, ≤ 400 ms); Reduce Motion respected |
| Accessibility | VoiceOver labels on every ring ("700 kilocalories remaining of 2,100"); contrast ≥ 4.5:1; light and dark mode from day one |

The visual identity (name, accent colour, iconography) will be designed in the Design phase. I'll draw the dashboard and onboarding screens as editable mock-ups once this spec is approved.

## Architecture and technology stack

Recommended stack: SwiftUI on the device, with a local SQLite store as the working copy. Supabase (PostgreSQL, Auth, Edge Functions, Storage) is the backend. An AI gateway function calls the Claude API. The iPhone is the only path for HealthKit data. A server worker handles Google Health API sync.

&#91;embedded content: system architecture · device, backend, external services\]

HealthKit data enters through the iPhone, goes to the local store and syncs to Supabase. Fitbit data arrives server-side through the integration worker. All AI calls go through the Edge Function gateway.

### Client framework

| Criterion | Swift / SwiftUI | React Native + Expo | Flutter |
| --- | --- | --- | --- |
| HealthKit access | Native, full API incl. background delivery | Through community native modules; background delivery needs custom native code | Through plugins; least mature |
| Premium iOS feel (Swift Charts, Dynamic Type, haptics, widgets, Watch) | Best | Good with effort | Good, but not native widgets |
| Speed to MVP | Medium | Fastest | Fast |
| Android later | Separate build (Kotlin + Health Connect) | Shared code | Shared code |
| Long-term maintenance | Low: Apple's own stack | Medium: dependency churn | Medium |
| **Verdict** | **Chosen**: the product depends on HealthKit, widgets and Watch | Choose only if Android in year one is mandatory | Not recommended |

### Backend

| Criterion | Supabase (PostgreSQL) | Firebase (Firestore) |
| --- | --- | --- |
| Data shape | Time series, joins, aggregates: SQL fits | Document store; analytics need exports |
| Security | Row-level security per user | Security rules |
| Cost at start | Pro plan $25/month, 100K MAU included ([Supabase](https://supabase.com/pricing)) | Pay-per-read; harder to predict with chatty sync |
| Lock-in | Plain Postgres; can move to any host | High |
| **Verdict** | **Chosen** | — |

### Components

| Layer | Choice | Notes |
| --- | --- | --- |
| iOS app | SwiftUI, Swift Concurrency, Swift Charts, WidgetKit | iOS 17+ minimum (ENGINEERING ESTIMATE; confirm against target users' devices) |
| Local store | SQLite via GRDB | Offline-first; outbox queue for sync |
| Health on device | HealthKit: anchored object queries + observer queries + background delivery | Anchors stored per data type for incremental sync |
| Auth | Supabase Auth: Sign in with Apple, email magic link | Apple requires Sign in with Apple when other social logins exist |
| API | PostgREST (CRUD) + Edge Functions (engine, AI, integrations) | Engine also runs on device in Swift so the dashboard works offline; server copy is authoritative for weekly check-ins |
| Integration workers | Scheduled Edge Functions / queue for Google Health API pulls | Tokens encrypted with Supabase Vault |
| Food data | USDA FoodData Central (public domain), Canadian Nutrient File (Health Canada), IFCT 2017 (licence needed; see section 10), Open Food Facts (barcodes), FatSecret Premier (branded, if budget allows) | Normalised into one `food_items` table with source badge |
| AI | Claude API through a server gateway; never call it from the app with a key | Apple's on-device Foundation Models can handle small private tasks such as wording notifications ([Apple](https://developer.apple.com/healthkit/)) |
| Notifications | APNs via server for briefings; local notifications for reminders | Quiet hours respected |
| Analytics | Privacy-first product analytics with no health values in events | Event names only, e.g. `meal_logged` |
| Payments | StoreKit 2 + server receipt validation (or RevenueCat) | — |

## Database schema

The schema has 32 tables in five groups. Raw source records are kept separate from the resolved daily ledger. Every health table carries `user_id` with row-level security, `source`, `external_id` and timestamps in UTC plus the user's local date. That combination is what stops duplicates and double counting.

| Group | Tables | Purpose |
| --- | --- | --- |
| Identity | `profiles`, `consents`, `devices`, `subscriptions` | Who the user is, what they agreed to, entitlement |
| Plan | `goals`, `plan_versions`, `daily_targets`, `weekly_checkins` | Versioned targets: every change is a new row with its reason |
| Nutrition | `food_items`, `food_portions`, `food_logs`, `saved_meals`, `saved_meal_items`, `recipes`, `recipe_items` | Normalised foods from all sources; logs keep a nutrient snapshot |
| Activity & body | `source_records`, `activity_daily`, `workouts`, `workout_sets`, `exercises`, `weight_entries`, `body_measurements`, `sleep_sessions`, `hydration_logs` | Raw imports + per-source daily summaries |
| Ledger & system | `energy_ledger_daily`, `integrations`, `sync_state`, `source_priority`, `ai_threads`, `ai_messages`, `notifications`, `deletion_requests` | Resolved numbers, sync cursors, AI history |

### Core tables (PostgreSQL, abridged)

```sql
create table profiles (
  user_id uuid primary key references auth.users on delete cascade,
  display_name text,
  birth_year int not null,           -- 18+ enforced in onboarding and API
  sex text check (sex in ('male','female','unspecified')),
  height_cm numeric(5,1) not null,
  unit_system text not null default 'metric',
  timezone text not null,
  diet_style text[], restrictions text[],
  created_at timestamptz default now()
);

create table plan_versions (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references profiles on delete cascade,
  effective_from date not null,
  goal_type text not null,            -- lose | gain | maintain | fitness | event
  target_weight_kg numeric(5,2),
  rate_kg_per_week numeric(4,3),
  plan_tdee_kcal int not null,
  planned_deficit_kcal int not null,  -- negative = surplus
  protein_g int, fat_g int, carb_g int, fibre_g int,
  steps_target int, water_ml int,
  activity_credit numeric(3,2) not null default 0,
  reason text not null,               -- onboarding | weekly_checkin | user_edit
  engine_version text not null
);

create table food_items (
  id uuid primary key default gen_random_uuid(),
  source text not null,               -- usda | cnf | ifct | off | fatsecret | user | ai_estimate
  external_id text,
  owner_id uuid references profiles,  -- null = shared catalogue
  name text not null, brand text, barcode text,
  locale text[],                      -- e.g. {en-CA, fr-CA, hi-IN}
  nutrients_per_100g jsonb not null,  -- kcal, protein, carb, fat, fibre, ...
  verified boolean not null default false,
  unique (source, external_id)
);

create table food_logs (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references profiles on delete cascade,
  local_date date not null,
  meal text not null,
  food_item_id uuid references food_items,
  quantity numeric not null, portion_id uuid,
  kcal numeric not null, protein_g numeric, carb_g numeric, fat_g numeric, fibre_g numeric,
  entry_method text not null,         -- search | barcode | nl | photo | quick_add | copy
  ai_confidence numeric(3,2),
  logged_at timestamptz not null default now(),
  client_id uuid unique               -- idempotent offline sync
);

create table source_records (
  id bigserial primary key,
  user_id uuid not null references profiles on delete cascade,
  source text not null,               -- healthkit | google_health | manual
  data_type text not null,            -- steps | active_energy | basal_energy | workout | weight | sleep | heart_rate
  external_id text not null,          -- HKObject UUID / Google record id
  start_at timestamptz not null, end_at timestamptz not null,
  value numeric, unit text, payload jsonb,
  origin_device text, origin_app text,
  deleted boolean not null default false,
  unique (user_id, source, external_id)
);

create table energy_ledger_daily (
  user_id uuid not null references profiles on delete cascade,
  local_date date not null,
  plan_version_id uuid not null references plan_versions,
  budget_kcal int not null,
  intake_kcal int not null default 0,
  active_kcal int, active_source text,
  active_baseline_kcal int,
  activity_credit_kcal int not null default 0,
  steps int, steps_source text,
  trend_weight_kg numeric(5,2),
  data_completeness jsonb,            -- which inputs were present
  computed_at timestamptz not null,
  primary key (user_id, local_date)
);
```

### Rules that stop double counting

1. **One source per metric per day.** `source_priority` picks a winner (default: Apple Watch > iPhone > Fitbit > manual). Totals are never summed across sources.
2. **HealthKit totals use statistics queries**, which already remove overlap between iPhone and Watch. Summing raw samples would double count.
3. **Workouts don't add calories to the ledger.** Their energy is already inside active energy.
4. **Idempotent writes.** `unique (user_id, source, external_id)` plus `client_id` on logs, so a retried sync can't duplicate.
5. **Deletions propagate.** HealthKit deleted objects and Google deletes set `deleted = true`, and the ledger recomputes that day.
6. **Local date is frozen at log time**, so a flight from Toronto to Mumbai doesn't move yesterday's breakfast into today.

## Wearable integrations and technical challenges

All integrations go through one adapter interface. Each provider maps its data into `source_records`, so adding Garmin, Oura or WHOOP later means writing one adapter, not changing the app.

```swift
protocol HealthSourceAdapter {
  var source: SourceID { get }
  var capabilities: Set<DataType> { get }        // what this provider actually exposes
  func authorize(_ types: Set<DataType>) async throws -> GrantedScopes
  func pull(since cursor: SyncCursor?) async throws -> (records: [SourceRecord], next: SyncCursor)
  func revoke() async throws
}
```

### Provider comparison

| Item | Apple HealthKit | Google Health API (Fitbit, Pixel Watch) |
| --- | --- | --- |
| Where data is read | On the iPhone only; no server or REST API | Server-to-server REST with Google OAuth 2.0 |
| Authorisation | Per data type, user can deny any one | Granular scopes such as `.activity_and_fitness.readonly`, `.sleep`, `.health_metrics_and_measurements`, `.nutrition` ([Google](https://developers.google.com/health/scopes)); partial consent must be handled gracefully |
| Gate before public launch | App Review guideline 5.1.3: no ads or data mining with health data, no health data in iCloud ([guide](https://nirmitee.io/blog/apple-health-healthkit-api-integration-guide/)) | OAuth verification + annual CASA security assessment; unverified apps limited to 100 users ([Google](https://developers.google.com/health/app-verification)) |
| Freshness | Background delivery is budgeted, paused while the phone is locked, and stops after 1–2 weeks of inactivity ([Apple DTS](https://developer.apple.com/forums/thread/761045)) | Pull on schedule and on app open |
| Energy fields | Active and basal energy are separate types | Active energy excludes BMR; there is no BMR type, so total = BMR + active ([Google](https://developers.google.com/health/migration/api-specifications)) |
| Fitbit legacy accounts | — | Legacy Fitbit Account users can't use the Google Health API ([Fitbit community](https://community.fitbit.com/t5/Web-API-Development/Introducing-the-next-phase-of-the-Fitbit-Web-API/m-p/5830905)); they must migrate to a Google account first |

### Technical challenges

| # | Challenge | Impact | Mitigation |
| --- | --- | --- | --- |
| 1 | Google Health API verification and CASA take time and money | Fitbit integration blocked beyond 100 users | Apply as soon as the privacy policy and in-app disclosures are live (M3); launch Fitbit in v1.1 |
| 2 | HealthKit data can't be read while the phone is locked | Morning dashboard can show yesterday's steps | Show "updated" time; refresh on unlock/open; the morning briefing is composed on device at open, not on the server overnight |
| 3 | Double counting across iPhone + Watch + Fitbit | Wrong budget, lost trust | Statistics queries, source priority, one active-energy source per day (section 9) |
| 4 | Wearable calorie estimates are inaccurate | Over-eating if trusted | Active energy is informational; activity credit off by default and capped |
| 5 | Time zones and travel | Logs on wrong day | Store UTC + local date; day boundary follows the device's time zone at the time of logging |
| 6 | Missing data (no weigh-ins, partial logging) | Adaptive engine misfires | Minimum data rule; "data completeness" shown on check-in |
| 7 | IFCT 2017 is copyright of ICMR-NIN ([NIN](https://nin.res.in/ebooks/IFCT2017.pdf)) and covers raw ingredients, not cooked dishes | Can't ship it commercially without permission; recipes must be built | Seek a licence from NIN; build a cooked-dish library (dal, sabzi, roti) from ingredient data with a dietitian; USDA and CNF as fallbacks |
| 8 | Branded Canadian/Indian packaged foods | Barcode misses | Open Food Facts first; FatSecret Premier, which is priced per market ([FatSecret](https://platform.fatsecret.com/api-editions)), if budget allows; user-created foods from label photos |
| 9 | Background sync battery and reliability | Stale data, complaints | Anchored incremental queries; batch uploads; retry with backoff; sync health screen in settings |

## AI architecture

The language model never produces a nutrition number or a target on its own. It parses, matches and explains. All numbers come from the food database and the calculation engine through tool calls. This is the main defence against invented health data.

### Four AI jobs

| Job | Model tier | Input | Output | Guardrail |
| --- | --- | --- | --- | --- |
| Natural-language food parsing | Small, fast (Claude Haiku class) | User sentence + locale + recent foods | Structured items: name, quantity, unit, confidence | Each item is matched to `food_items`; nutrients come from the database. Unmatched items need user confirmation |
| Photo food estimate (v1.1) | Vision-capable model | Photo + optional caption | Candidate items + portion estimate + confidence | Always labelled "estimate"; user confirms; nutrients from the database |
| Morning briefing / evening review | Small model or on-device | Precomputed daily summary JSON | 2–4 sentences | Template slots for every number; the model may only word them |
| Coach chat | Larger model (Claude Sonnet class) | Question + tool results | Answer with cited figures | Tools only; refusal rules for medical topics; no compensatory exercise advice |

### Coach tools (server-side, read-only, scoped to the user)

| Tool | Returns |
| --- | --- |
| `get_plan()` | Current plan version, targets, reason for last change |
| `get_ledger(from, to)` | Daily budget, intake, active energy, steps, completeness |
| `get_weight_trend(from, to)` | Scale weights, trend weights, weekly rate |
| `get_nutrition_summary(from, to)` | Macro averages, top foods, logging adherence |
| `get_workouts(from, to)` | Sessions, volume, PRs |
| `get_sleep(from, to)` | Duration and consistency where available |
| `explain_calculation(metric, date)` | Formula and inputs for any number on screen |

### Safety policy for the coach

- **Medical topics:** no diagnosis or medication advice. Symptoms trigger a short "talk to a doctor" reply.
- **Missing data:** the coach says what's missing ("No weigh-ins since 3 Dec") and never fills gaps.
- **Disordered-eating signals:** language about restriction, purging or fasting to compensate triggers a supportive response that points to professional help. Calorie-cutting advice is suppressed for that conversation.
- **Privacy:** the coach gets summaries, not raw records. Conversation history is kept for 90 days by default (ENGINEERING ESTIMATE) and can be deleted by the user.
- **Evaluation:** a test set of 200 questions with expected behaviour runs on every prompt or model change before release.

## Security, privacy and compliance

All health data is sensitive personal data: collect the minimum, encrypt it, never sell it or use it for ads, and let the user export or delete everything in one tap. This is not legal advice. A privacy lawyer must review the policy before beta.

### Controls

| Area | Control |
| --- | --- |
| Transport | TLS 1.2+ everywhere; certificate pinning for the AI gateway |
| At rest | Postgres encryption at rest; OAuth tokens in Supabase Vault; progress photos on device by default |
| Access | Row-level security on every user table; service-role key only in Edge Functions; admin access logged |
| Device | Local DB with iOS Data Protection (complete until first unlock); Face ID lock option |
| AI | No training on user data (use API terms that exclude it); summaries sent, not raw records; AI-use toggle in settings |
| Permissions | Ask per HealthKit type with purpose strings; Google scopes requested only when the user connects Fitbit |
| User rights | In-app export (JSON + CSV) and delete account, which removes server data within 30 days and revokes Google tokens |
| Analytics | No health values, no HealthKit data in analytics or crash logs |
| Security testing | OWASP MASVS checklist; CASA assessment (required for Google scopes) doubles as the yearly pen test |

### Regulatory map (legal review required)

| Regime | Applies when | Key obligation |
| --- | --- | --- |
| Apple App Review 5.1.1 / 5.1.3 | Always | No health data for ads or data mining; privacy labels; clear purpose strings |
| Google API Services User Data Policy + CASA | Fitbit / Pixel integration | Verification, in-app disclosure, annual assessment |
| PIPEDA (Canada) | Canadian users | Consent, purpose limitation, breach reporting |
| Quebec Law 25 | Quebec users | Privacy impact assessment, privacy officer, French-language notices |
| India DPDP Act 2023 | Indian users | Consent notices, data principal rights |
| US state health-data laws (e.g., Washington My Health My Data) and the FTC Health Breach Notification Rule | US users | Separate consent for health data; breach notices |
| Medical device rules (Health Canada, FDA) | Only if the app diagnoses or treats | Keep all claims to general wellness; no disease management features |

Data residency: host the primary Supabase project in Canada (if the region is offered), or in the US with disclosure. Confirm against the regions available at signup.

## Monetization

Recommended model: freemium. The full calorie engine, adaptive targets and safety features stay free. Premium sells speed (photo, unlimited AI logging), insight (coach chat, advanced analytics) and programmes. Proposed price: **US$59.99/year or US$9.99/month** (ENGINEERING ESTIMATE). That is below MyFitnessPal and Lose It!, and close to MacroFactor, which has no free tier.

### Market reference (US App Store prices, 2026)

| App | Annual | Monthly | Free tier | Source |
| --- | --- | --- | --- | --- |
| MyFitnessPal Premium | $79.99 | $19.99 | Yes | [Nutrola](https://nutrola.app/en/blog/is-myfitnesspal-premium-worth-the-money-2026) |
| Lose It! Premium | $79.99 (up from $39.99) | No monthly plan | Yes | [NutriScan](https://nutriscan.app/blog/posts/best-calorie-tracker-app-pay-for-2026-01645f5ab5) |
| MacroFactor | $71.99 | $11.99 | No | [App Store](https://apps.apple.com/us/app/-/id1553503471) |
| Cronometer Gold | $59.99 per NutriScan / Fitia; $49.99 per Nutrola (**sources conflict**) | $10.99 | Yes | [NutriScan](https://nutriscan.app/blog/posts/best-calorie-tracker-app-pay-for-2026-01645f5ab5), [Nutrola](https://nutrola.app/en/blog/calorie-tracker-pricing-guide-free-vs-premium-comparison-2026) |

### Tiers

| Free | Premium |
| --- | --- |
| Calorie and macro targets, adaptive weekly check-in | AI coach chat (unlimited) |
| Search, barcode, saved meals, Indian dish library | Photo food recognition |
| Natural-language logging (fair-use cap, e.g. 5/day) | Unlimited natural-language logging |
| Apple Health + one Google Health source | Multiple sources with priority control |
| Weight trend, 90-day history | Full history, advanced analytics, exports as charts |
| Workout logging, PRs | Workout programmes, custom challenges |
| Morning briefing, evening review | Meal suggestions from remaining macros |
| All safety rails, data export, deletion | — |

### Pricing tactics

- 7-day free trial on the annual plan only; reminder 2 days before charge.
- Regional pricing: India priced separately (App Store price tiers) to match local purchasing power.
- Apple's commission is 15% under the Small Business Program for developers under US$1M a year (confirm eligibility when enrolling).

## MVP roadmap

Seven milestones take the product from kickoff to a TestFlight beta in 21 weeks. Each milestone ends at a gate, and no milestone starts until the previous gate passes. Durations are ENGINEERING ESTIMATES for one senior iOS developer, one backend developer, a part-time designer and part-time QA.

&#91;embedded content: MVP roadmap · 7 milestones, gates under each\]

| Milestone | Weeks | Deliverables | Gate (exit criteria) |
| --- | --- | --- | --- |
| M0 Foundations | 1–2 | Repo, CI, Supabase project, auth (Sign in with Apple), design tokens, analytics, error reporting | A signed-in TestFlight build runs on device |
| M1 Onboarding + engine | 3–5 | Onboarding flow, Swift engine package + server mirror, plan versions, safety rails | Engine passes 100% of unit tests on the worked examples; dietitian sign-off on defaults |
| M2 Food logging | 6–9 | Food catalogue import (USDA, CNF, Open Food Facts), Indian dish library v1, search, barcode, diary, saved meals, offline queue | Median time to log a meal ≤ 20 s in hallway tests |
| M3 Apple Health + dashboard | 10–12 | HealthKit adapter, ledger, dashboard, energy detail sheet; Google verification submitted | No double counting on a test matrix of iPhone-only / Watch / manual data |
| M4 Progress + habits | 13–14 | Trend weight, progress views, weekly check-in, hydration, notifications | Check-in output matches spreadsheet replica for 20 synthetic users |
| M5 AI layer | 15–17 | Natural-language parsing, briefing/review, coach chat with tools, safety eval set | ≥ 90% parse accuracy on 300 test meals (ENGINEERING ESTIMATE target); 100% pass on safety evals |
| M6 Beta | 18–21 | Paywall, privacy policy, accessibility pass, 50–100 beta users | Day-7 retention and meals-per-day measured; launch go/no-go |

After the beta: App Store launch, then v1.1 (Fitbit via Google Health API, workout logging, photo recognition, recipes) and v1.2 (programmes, challenges).

## Development and running costs

The MVP needs about 50 person-weeks of work (ENGINEERING ESTIMATE). Multiply each line by your team's weekly rate to get the build budget: you haven't given rates, so I've not invented any. Running costs are small until AI usage grows, and AI cost per free user is the number to watch.

### Build effort to TestFlight beta (ENGINEERING ESTIMATE)

| Role | Person-weeks | Notes |
| --- | --- | --- |
| Senior iOS developer (SwiftUI, HealthKit) | 21 | Full time, all milestones |
| Backend / full-stack (Postgres, Edge Functions, AI gateway) | 14 | M0–M5 |
| Product designer | 8 | Front-loaded: M0–M3 |
| QA / test automation | 5 | M3–M6 |
| Registered dietitian (review) | 2 | Engine defaults, Indian dish library, coach safety |
| **Total** | **50** | Build cost = Σ person-weeks × weekly rate |

### Fixed and third-party costs

| Item | Cost | Status |
| --- | --- | --- |
| Apple Developer Program | US$99/year | Published price |
| Supabase Pro | US$25/month + compute add-ons as load grows | [Supabase](https://supabase.com/pricing) |
| Google CASA security assessment | Quote from an authorised assessor | Required yearly for Fitbit; get a quote in M3 |
| FatSecret Platform Premier | Priced per market on request; Basic tier is free with attribution | [FatSecret](https://platform.fatsecret.com/api-editions); optional |
| IFCT 2017 licence | Ask NIN | Required before commercial use |
| Privacy legal review (Canada + India) | Quote required | Before beta |

### AI cost per user per month (ENGINEERING ESTIMATE)

This assumes small-model pricing of US$1 / US$5 per million input/output tokens (Claude Haiku 4.5 list price, [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing)) and US$3 / US$15 for the coach model; confirm current prices before budgeting.

| Use | Volume / month | Tokens per call (in / out) | Cost |
| --- | --- | --- | --- |
| Natural-language parse (premium) | 90 | 1,500 / 300 | $0.27 |
| Photo estimate (premium) | 30 | 2,000 / 300 | $0.11 |
| Coach messages (premium) | 30 | 6,000 / 400 | $0.72 |
| **Premium user total** |  |  | **≈ $1.10** |
| Free user (30 parses, briefings on device) | 30 | 1,500 / 300 | $0.09 |

### Unit economics check (ENGINEERING ESTIMATE)

At 10,000 monthly active users with 5% paying, net revenue per payer is $59.99 × 0.85 ÷ 12 = $4.25 a month, or $2,125 in total. AI costs come to about $1,405 a month (500 × $1.10 + 9,500 × $0.09), before infrastructure and people. **The margin is thin.** Two design choices fix it:

1. A deterministic parser for common phrases ("2 roti", "1 cup rice") runs on device and calls the model only on a miss. Target: 70% of parses never reach the API.
2. Briefings and reviews are worded by Apple's on-device model, with server prompt caching for the coach.

## Risks

The two red risks are commercial, not technical: AI unit cost and retention. Both are tested in the beta before any marketing spend.

| Priority | Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- | --- |
| Red | Users stop logging after week 2 (category-wide problem) | High | Product fails | Logging under 20 s, natural-language input, no-guilt design; beta gate on day-7 retention | Product |
| Red | AI cost per free user exceeds revenue | Medium | Losses scale with growth | On-device parser first, caps, small models, caching (section 15) | Tech lead |
| Yellow | Google verification or CASA delayed or failed | Medium | No Fitbit at launch | Not on MVP critical path; apply in M3 | Tech lead |
| Yellow | IFCT licence refused | Medium | Weaker Indian data | Build dish library from USDA/CNF ingredients with dietitian; user-contributed verified recipes | Product |
| Yellow | HealthKit background sync unreliable | High | Stale dashboard | Honest timestamps; refresh on open; widgets prompt opens | iOS |
| Yellow | App Review rejection over health claims or HealthKit use | Medium | Launch slip 1–3 weeks | Wellness-only copy; purpose strings; review guidelines checklist in M6 | Product |
| Green | Wrong calorie advice harms a user | Low (with rails) | Severe | Safety rails, dietitian review, exclusions, coach eval set | Product + dietitian |
| Green | Data breach | Low | Severe | RLS, Vault, CASA assessment, minimum data | Tech lead |

## First milestone and next steps

Proposed first milestone: **M0 + M1, "Engine and onboarding" (weeks 1–5).** The calculation engine is the product's core promise and its biggest safety risk, so it gets built and proven before any food database or UI polish.

### Scope of the first milestone

| Deliverable | Detail | Acceptance |
| --- | --- | --- |
| Engine spec v1.0 | This doc's section 5, frozen, with dietitian comments resolved | Signed off by you + dietitian |
| `PlanEngine` Swift package | BMR, TDEE, deficit, macros, steps, water, ETA range, trend weight, weekly check-in, safety rails | Unit tests cover every worked example and every rail; 100% pass |
| Spreadsheet replica | Same formulas with live cells, for you to test edge cases | Matches the package to the kcal on 20 synthetic users |
| Supabase schema v1 | `profiles`, `goals`, `plan_versions`, `weight_entries`, RLS policies | Migration runs clean; RLS tests pass |
| Onboarding flow (SwiftUI) | J1 steps 1–6 with plan reveal and "how we calculated this" | Completed in under 3 minutes by 5 test users |
| Sign in with Apple + account deletion | — | Works on TestFlight |

### Next step options

1. **Approve the architecture and MVP scope as written.** I then write the engine spec test cases and the Swift `PlanEngine` package. *(Recommended: it de-risks the core and unblocks everything else.)*
2. **Mock up the dashboard and onboarding screens first** as an editable design, so you can judge the look and flow before code.
3. **Build the engine spreadsheet replica** (live formulas), so you can stress-test targets with your own numbers.
4. **Change the scope.** Comment on any line in this doc and I'll revise.

## Sources

Checked 13 December 2026 from search results; re-verify vendor terms and prices before committing spend.

- [Google Health API — about and Fitbit Web API turn-down](https://developers.google.com/health/about)
- [Google Health API — scopes](https://developers.google.com/health/scopes)
- [Google Health API — app verification and CASA](https://developers.google.com/health/app-verification)
- [Google Health API — migration specifications](https://developers.google.com/health/migration/api-specifications)
- [Apple — HealthKit privacy and encrypted store](https://developer.apple.com/documentation/healthkit/protecting-user-privacy)
- [Apple Developer Forums — background delivery limits](https://developer.apple.com/forums/thread/761045)
- [Apple — Health and fitness apps](https://developer.apple.com/healthkit/)
- [FatSecret Platform editions](https://platform.fatsecret.com/api-editions)
- [ICMR-NIN — Indian Food Composition Tables 2017](https://nin.res.in/ebooks/IFCT2017.pdf)
- [Supabase pricing](https://supabase.com/pricing)
- [Claude API pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [MacroFactor — App Store listing](https://apps.apple.com/us/app/-/id1553503471)
- Competitor price comparisons: [NutriScan](https://nutriscan.app/blog/posts/best-calorie-tracker-app-pay-for-2026-01645f5ab5), [Nutrola](https://nutrola.app/en/blog/calorie-tracker-pricing-guide-free-vs-premium-comparison-2026)
