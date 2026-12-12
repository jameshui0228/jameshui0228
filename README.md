# HUI CHANG MIN JAMES

**English** | [한국어](README.ko.md)

**Turning messy questions into verified analyses, working AI products, and reusable tools.**

I study Industrial Management Engineering at Korea University and co-founded **SDA**, a student-led sports data analytics society where I serve as president. My work is organized across four pillars: **AI Products & Platforms**, **Baseball Analytics (KBO · MLB)**, **Football Analytics (EPL)**, and **Applied ML & Operations**.

[Full Portfolio](https://github.com/jameshui0228/data-analysis-portfolio) · [Daily Friends (Live)](https://daily-friends-web.vercel.app) · [KU-SDA](https://ku-sda.com) · [Email](mailto:jameshui0228@gmail.com)

**Jump to:** [AI Products & Platforms](#1-ai-products--platforms) · [Baseball Analytics](#2-baseball-analytics--scouting-kbo--mlb) · [Football Analytics](#3-football-tactical--simulation-analytics-epl) · [Core Toolkit](#core-toolkit)

---

## 1. AI Products & Platforms

- **[Daily Friends — AI Persona iOS & Web App](https://daily-friends-web.vercel.app)** · Co-Founder & CTO · 3-person team · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/daily-friends.md)<br/>
  Built the SwiftUI iOS TestFlight beta, Vercel web app, and Supabase backend (11 SQL migrations, Realtime, RLS, APNs). Switched from heavier models to Vertex AI Gemini Flash with approved-fact grounding, post-processing, and response/evaluation caching; verified with 206 automated tests.

  <a href="https://daily-friends-web.vercel.app">
    <img src="assets/daily-friends-showcase.png" alt="Daily Friends live landing, MyRoom, and 2D Seoul Plaza screens" width="100%" />
  </a>

- **[KU-SDA: Sports Data Analytics Society & Official Platform](https://ku-sda.com)** · Co-Founder & President (3 cohorts) · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/sda-leadership.md)<br/>
  Established the society's 3-cohort curriculum and operating structure, leading 21 weekly regular sessions and a presentation at 2026 BDAI SUMMIT. To archive each cohort's sessions and member projects in one place, I solo-built and deployed `ku-sda.com` and its internal CSV auto-scoring platform end-to-end on Next.js, TypeScript, and Supabase (40 SQL migrations, 71 Playwright E2E tests), along with handover docs for non-developer officers.

  <a href="https://ku-sda.com">
    <img src="assets/ku-sda-preview.png" alt="KU-SDA official website ku-sda.com" width="100%" />
  </a>

- **[Evidence-Tracked AI Research CLI](https://github.com/jameshui0228/korea-startup-intelligence-team-marketplace)** · Open-Source · Python · SQLite · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/startup-intelligence.md)<br/>
  Separates primary sources, confirmed facts, assumptions, and counterevidence in SQLite so LLM research does not mix guesses with verified facts; validated with 586 Python tests.

---

## 2. Baseball Analytics & Scouting (KBO · MLB)

### Featured Visual Studies

- **[Statiz KBO Pre-Game Win Prediction — 2nd Place (2026)](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/statiz-kbo-prediction.md)** · `Pre-Game API Snapshots · CatBoost Ensemble · 232 Live Games`<br/>
  Built a leakage-free pre-game API snapshot pipeline and iterated from V2 to the V10 CatBoost ensemble, lifting accuracy on the shared 155-game validation split from `49.0%` to `62.6%`. Applied `0.65` logit shrinkage and a `42.5–57.5%` probability cap across 232 sequential V11 live games (`55.6%` accuracy, `0.591` ROC-AUC, `0.246` Brier) to counter home bias and overconfidence, finishing 2nd place overall.

  <a href="https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/statiz-kbo-prediction.md">
    <img src="assets/statiz-kbo-prediction.png" alt="Statiz KBO Win Prediction 2nd Place model evolution ladder and V11 232-game live reliability curve" width="100%" />
  </a>

- **[Doosan Bears Bin Kwak: 154 km/h 4-Seam, 3D Tunneling & Catcher Confounding (2026)](https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026)** · `221K Pitch RV · 150ms 3D Tunneling · Empirical Bayes` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/doosan-kwak-bin-pitch-sequencing-2026.md)<br/>
  Debunked the naive "rookie catcher effect" (`Jun-ho Yun .235 vs. Eui-ji Yang .283`) via half-season confounding control (`p = 0.956`, controlled OLS `p = 0.758`), then audited all 19 2-pitch Markov sequences across Kwak's 2,664 pitches — uncovering the #1 `Cutter → Changeup` 3D tunnel (`23.1 cm → 49.3 cm`, `2.13x`, `RV/100 -4.98`) vs. the #19 `Cutter → 4-Seam` priming trap (`RV/100 +2.82`, 10k-permutation `p = 0.0057`, validated across 56,661 KBO fastballs) and a zero-velocity-cost 2027 reallocation plan (`-2.94 to -6.05` runs/season).

  <a href="https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026/main/charts/fig3_same_fastball_paradox.png" alt="Bin Kwak 154 km/h 4-seam paradox by preceding pitch and 56,661-pitch KBO cross-validation" width="100%" />
  </a>

- **[MLB Macro Trends & Chicago White Sox Target Scouting](https://github.com/jameshui0228/mlb-white-sox-scouting)** · `2.77M Statcast Pitches · Active MLB Scout Feedback` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/mlb-white-sox-scouting.md)<br/>
  Built a domain-adapted screening funnel across 1,213 MLB and AAA pitchers to identify top target `Wilber Dotel` alongside an outfield evaluation of `Tyrone Taylor`. Incorporated feedback from an active MLB (Arizona Diamondbacks) scout into a 1-page front-office scouting standard and 5-page executive brief.

  <a href="https://github.com/jameshui0228/mlb-white-sox-scouting">
    <img src="https://raw.githubusercontent.com/jameshui0228/mlb-white-sox-scouting/main/presentation_and_magazine/charts/fig3_funnel_and_domain_adaptation.png" alt="MLB and AAA 1,213-pitcher 5-Gate screening funnel and AAA-to-MLB variance-preserving domain adaptation chart" width="100%" />
  </a>

### Core KBO Studies

| Study | Key Finding & Methods | Links |
|---|---|---|
| **Samsung Lions FA Valuation & 2027 Simulation** | 882K-pitch 3D `xERA` (`5-Fold CV R² 0.582`), 8D/10D skill PCA, ABS zone-jump test (`p = 0.00003`) & 10,000-run Monte Carlo (`72.3 → 78.7` wins via distributed `+7.8 WAR` replacement). | [Repo](https://github.com/jameshui0228/samsung-lions-fa-valuation-2026-2027) · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/samsung-lions-fa-valuation-2026-2027.md) |
| **KBO Winning Formula (2023–2026)** | 40 team-seasons showing Domestic WAR explains `81.0%` of win variance vs. `28.2%` for Foreign/AQ WAR (`β 0.826 vs 0.167`), driven by domestic bullpen (`r = +0.789`) & 6th+ batter depth (`r = +0.715`). | [Repo](https://github.com/jameshui0228/kbo-winning-formula-2023-2026) · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/kbo-winning-formula-2023-2026.md) |
| **Woo-Suk Go: MLB Failure & 5-Day KBO Rebound 3D Forensics** | A–B–A natural experiment (`KBO 3D · AAA Statcast · MLB Hawk-Eye`) explaining why the same `152 km/h` fastball fell from `98.3%ile` KBO to `0.7%ile` MLB (`Stuff+ 82.0`) before rebounding in 5 days (`ERA 1.57`). | [Repo](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026) · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/kbo-mlb-go-woosuk-forensics-2023-2026.md) |

<details>
<summary><strong>More Baseball Studies (4 repositories)</strong></summary>

- **[2027 KBO Unsigned FA Valuation & Optimal Fit Matching](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching)** — 882K 3D pitches, `Pitching+`, A/B/C grade compensation taxes, Hungarian linear assignment & 10,000-run Monte Carlo simulation.
- **[KBO Count Game Theory & Absorbing Markov Chain (2023–2026)](https://github.com/jameshui0228/kbo-count-game-theory-2023-2026)** — 12-state absorbing Markov chain, 2D kernel expected-wOBA surface & within-pitcher fixed effects (`9.8` runs/season counterfactual).
- **[KBO Summer Heat Physics (2023–2026)](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026)** — 2,866-game weather + 882K 3D pitch aerodynamics & Gocheok Dome natural experiment (`+23%` August HR surge).
- **[KBO Foreign Player Recruitment Proposal (23p)](https://github.com/jameshui0228/kbo-foreign-player-recruitment)** — 1,745 multi-league players; identified entity-level validation drop (`AUC 0.833 → 0.650`) and integrated contract constraints.

</details>

---

## 3. Football Tactical & Simulation Analytics (EPL)

- **[Tottenham Hotspur: Roberto De Zerbi 2.0 Philosophy & Practitioner Audit (2026)](https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026)** · `115 Career + 67 Spurs Logs · 370 2D Shots · 10K Monte Carlo` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/epl-tottenham-de-zerbi-2026.md)<br/>
  Analyzed how De Zerbi broke his 115-match `xGA` floor (`1.37–1.49 → 0.79`) while halving long balls (`Opp xG/Sh -41%`). Applied strict Pure 11v11 and SOS controls (`p = 0.109`; `4-2-3-1 +1.06` vs. `4-3-3 -0.70`), mapped 370 real 2D shot coordinates and 150 key-pass chains uncovering a through-ball desert (`3/150`) and doubled aerial vulnerability (`24.6%`), and delivered a 5-match opposition playbook, 10,000-run UCL simulation (`14.0% → 73.6%`), and 13-page print PDF.

  <a href="https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/epl-tottenham-de-zerbi-2026/main/outputs/fig3_2d_shot_map_early_vs_recent.png" alt="Tottenham Hotspur 370 real 2D shot coordinates comparing early GW1-6 vs recent GW7-14 attack and opponent aerial shots" width="100%" />
  </a>

- **[Manchester United 25/26–26/27 Regime & Relegation Forensics (2026)](https://github.com/jameshui0228/epl-manutd-carrick-pochettino-2026)** · `57 Match Logs · 476 Opta Rows · 10K Poisson Simulation` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/epl-manutd-carrick-pochettino-2026.md)<br/>
  Combined 57 match logs, 476 Official Opta player rows, and 12 departing/incoming coaches' philosophies to prove Carrick's 25/26 3rd-place surge was a top-`0.52%` outlier (`39` vs. `26.20 xPts`). Isolated the Luke Shaw On/Off LB collapse (`xGA 1.50 vs. 3.39`), a defensive rule-clash spike (`0% → 36.4%` through-ball concessions), and substitution timing (`p = 0.013`), then simulated all 240 remaining fixtures 10,000 times (`33.7%` relegation risk → `3.0%` with January LB + DM additions) in a 13-page print PDF.

  <a href="https://github.com/jameshui0228/epl-manutd-carrick-pochettino-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/epl-manutd-carrick-pochettino-2026/main/outputs/fig7_monte_carlo_relegation_and_bubble.png" alt="Manchester United 10,000-run Poisson simulation of 25/26 outlier run and 26/27 remaining 240-fixture relegation odds" width="100%" />
  </a>

---

## 4. Full Archive & Applied ML Competitions

For the complete 20-study evidence-linked index — including industrial & general ML competitions (**Smart Warehouse Delay**, **DACON BARAM 2026 Wind Power Forecast**, **DACON 3D Flight Trajectory 56th**), MLB clustering, and K League classification — visit [**data-analysis-portfolio**](https://github.com/jameshui0228/data-analysis-portfolio).

*Note: The KBO 3D tracking and EPL tactical series build on shared reproducible data pipelines using AI coding tools for rapid module iteration, with all statistical assumptions, edge cases, and figures independently cross-checked.*

---

## Core Toolkit

- **Analysis & Modeling:** Python, Pandas, NumPy, scikit-learn, CatBoost, LightGBM, XGBoost, statistical modeling & natural experiments, spatial analytics, optimization, Monte Carlo, grouped & temporal validation
- **AI & LLM Systems:** Vertex AI Gemini, OpenAI API, grounded/verified outputs, response caching, AI-assisted engineering workflows & test verification
- **Web, App & Backend:** Next.js, TypeScript, SwiftUI (iOS TestFlight · APNs), Supabase (PostgreSQL, Auth, Realtime, RLS, Edge Functions), SQLite, Vercel, Playwright & automated testing
- **Product & Operations:** Problem framing, MVP scoping, user-test iteration, structured reports, non-developer handover documentation
