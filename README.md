# HUI CHANG MIN JAMES

**English** | [한국어](README.ko.md)

**Turning messy questions into verified analyses, working AI products, and reusable tools.**

I study Industrial Management Engineering at Korea University and co-founded **SDA**, a student-led sports data analytics society where I serve as president. My work spans AI product engineering, statistical modeling, data analysis, and community operations.

[Full Portfolio](https://github.com/jameshui0228/data-analysis-portfolio) · [Daily Friends (Live)](https://daily-friends-web.vercel.app) · [SDA](https://ku-sda.com) · [Email](mailto:jameshui0228@gmail.com)

---

## Featured Work

### AI Products & Platforms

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

### Data Analysis, Modeling & Scouting

- **[Statiz KBO Pre-Game Win Prediction — 2nd Place (2026)](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/statiz-kbo-prediction.md)** · `Pre-Game API Snapshots · CatBoost Ensemble · 232 Live Games`<br/>
  Built a leakage-free pre-game API snapshot pipeline and iterated from V2 to the V10 CatBoost ensemble, lifting accuracy on the shared 155-game validation split from `49.0%` to `62.6%`. To counter home-team bias and overconfidence observed in live play, applied `0.65` logit shrinkage and a `42.5–57.5%` probability cap across 232 sequential V11 live games (`55.6%` accuracy, `0.591` ROC-AUC, `0.246` Brier), finishing 2nd place overall.

  <a href="https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/statiz-kbo-prediction.md">
    <img src="assets/statiz-kbo-prediction.png" alt="Statiz KBO Win Prediction 2nd Place model evolution ladder and V11 232-game live reliability curve" width="100%" />
  </a>

- **[Samsung Lions FA Valuation & 2027 Simulation](https://github.com/jameshui0228/samsung-lions-fa-valuation-2026-2027)** · `882K 3D Pitches · Skill PCA · 10K Monte Carlo` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/samsung-lions-fa-valuation-2026-2027.md)<br/>
  Used 882K-pitch 3D expected metrics (`xERA 5-Fold CV R² 0.582`, Empirical-Bayes `xwOBA`) and 8D/10D skill PCA embeddings to separate Tae-In Won's unlucky undervaluation (`ERA 4.52` vs `xERA 3.56`) from Ja-Wook Koo's `.415` BABIP spike. Combined KBO ABS zone-jump testing (`p = 0.00003`) with a 10,000-run 2027 Monte Carlo simulation showing how distributed `+7.8 WAR` replacement restores a dual-departure baseline from `72.3` to `78.7` wins (`85.8%` playoff odds).

  <a href="https://github.com/jameshui0228/samsung-lions-fa-valuation-2026-2027">
    <img src="https://raw.githubusercontent.com/jameshui0228/samsung-lions-fa-valuation-2026-2027/main/magazine/charts/fig4_front_office_decision_and_2027_mc.png" alt="Samsung Lions team WAR dependence and 10,000-run 2027 Monte Carlo win distributions" width="100%" />
  </a>

- **[KBO Winning Formula (2023–2026)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026)** · `40 Team-Seasons · KU-SDA Magazine Feature` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/kbo-winning-formula-2023-2026.md)<br/>
  Across all 40 KBO team-seasons (2023–2026), domestic WAR explained `81.0%` of win variance versus `28.2%` for foreign/Asian-quota WAR — a 5× standardized effect gap (`β 0.826` vs `0.167`). Five-pillar decomposition (`R² 0.853`) showed domestic bullpens (`r = +0.789`) and 6th+ batter depth (`r = +0.715`) drove standings far more than top-5 regulars (`r = +0.470`), while 1-run records and RISP clutch gaps behaved like year-over-year noise.

  <a href="https://github.com/jameshui0228/kbo-winning-formula-2023-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/kbo-winning-formula-2023-2026/main/magazine/charts/fig2_five_pillars_depth.png" alt="KBO six-pillar win correlations and yearly playoff vs non-playoff WAR gaps" width="100%" />
  </a>

- **[Bin Kwak (2026): 3D Pitch Sequencing, 150ms Tunneling & Catcher Confounding](https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026)** · `221K KBO Pitches · Markov RV/100 · Empirical-Bayes` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/doosan-kwak-bin-pitch-sequencing-2026.md)<br/>
  Debunked the naive "rookie catcher effect" (`Jun-ho Yun .235 vs. Eui-ji Yang .283`) via first-half confounding control (`p = 0.956`, controlled OLS `p = 0.758`), then audited all 19 2-pitch Markov sequences across Kwak's 2,664 pitches — uncovering the #1 `Cutter → Changeup` 3D tunnel (`23.1 cm → 49.3 cm`, `2.13x`, `RV/100 -4.98`) vs. the #19 `Cutter → 4-Seam` timing-priming trap (`RV/100 +2.82`, 10k-permutation `p = 0.0057`, validated across 56,661 KBO fastballs) and a zero-velocity-cost 2027 reallocation plan (`-2.94 to -6.05` runs/season).

  <a href="https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026/main/charts/fig3_same_fastball_paradox.png" alt="Bin Kwak 154 km/h 4-seam paradox by preceding pitch and 56,661-pitch KBO cross-validation" width="100%" />
  </a>

- **[Woo-Suk Go: MLB Failure & 5-Day KBO Rebound 3D Forensics](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026)** · `KBO 3D · AAA Statcast · MLB Hawk-Eye` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/kbo-mlb-go-woosuk-forensics-2023-2026.md)<br/>
  A–B–A natural experiment explaining how the same `152 km/h` fastball dropped from top 1.7% in KBO to bottom 0.7% MLB bullpen stuff (`Stuff+ 82.0`, `ERA 9.00`) before rebounding 5 days later in KBO (`ERA 1.57`, `99.3%ile CSW%`).

  <a href="https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026/main/outputs/figures/fig1_aba_league_cliff.png" alt="Woo-Suk Go Cross-League Stuff Cliff and 4-Year Trajectory" width="100%" />
  </a>

- **[MLB Macro Trends & Chicago White Sox Target Scouting](https://github.com/jameshui0228/mlb-white-sox-scouting)** · `2.77M Statcast Pitches · Active MLB Scout Feedback` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/mlb-white-sox-scouting.md)<br/>
  Built a domain-adapted screening funnel across 1,213 MLB and AAA pitchers to identify top target `Wilber Dotel` alongside an outfield evaluation of `Tyrone Taylor`. Incorporated feedback from an active MLB (Arizona Diamondbacks) scout into a 1-page front-office scouting standard and 5-page executive brief.

  <a href="https://github.com/jameshui0228/mlb-white-sox-scouting">
    <img src="https://raw.githubusercontent.com/jameshui0228/mlb-white-sox-scouting/main/presentation_and_magazine/charts/fig3_funnel_and_domain_adaptation.png" alt="MLB and AAA 1,213-pitcher 5-Gate screening funnel and AAA-to-MLB variance-preserving domain adaptation chart" width="100%" />
  </a>

<details>
<summary><strong>More Analytics, Optimization & ML Projects (4 studies)</strong></summary>

- **[2027 KBO Unsigned FA Valuation & Optimal Matching](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching)** — 882K 3D pitches, FA compensation taxes, Hungarian linear assignment & 10,000-run Monte Carlo simulation.
- **[KBO Count Game Theory & Absorbing Markov Chain](https://github.com/jameshui0228/kbo-count-game-theory-2023-2026)** — 12-state absorbing Markov chain, 2D kernel expected-wOBA surface & within-pitcher fixed effects.
- **[KBO Summer Heat Physics (2023–2026)](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026)** — 2,866-game weather + 882K 3D pitch aerodynamics & Gocheok Dome natural experiment.
- **[KBO Foreign Player Recruitment (23p Proposal)](https://github.com/jameshui0228/kbo-foreign-player-recruitment)** — 1,745 multi-league players; identified entity-level validation drop (`AUC 0.833 → 0.650`) and integrated contract constraints.

See the complete evidence-linked index in [**data-analysis-portfolio**](https://github.com/jameshui0228/data-analysis-portfolio).

</details>

*Note: The KBO 3D tracking series builds on a shared 882K-pitch pipeline, using AI coding tools for rapid module iteration while independently cross-checking statistical assumptions, edge cases, and figures.*

---

## Core Toolkit

- **Analysis & Modeling:** Python, Pandas, NumPy, scikit-learn, CatBoost, LightGBM, XGBoost, statistical modeling & natural experiments, optimization, Monte Carlo, grouped & temporal validation
- **AI & LLM Systems:** Vertex AI Gemini, OpenAI API, grounded/verified outputs, response caching, AI-assisted engineering workflows & test verification
- **Web, App & Backend:** Next.js, TypeScript, SwiftUI (iOS TestFlight · APNs), Supabase (PostgreSQL, Auth, Realtime, RLS, Edge Functions), SQLite, Vercel, Playwright & automated testing
- **Product & Operations:** Problem framing, MVP scoping, user-test iteration, structured reports, non-developer handover documentation
