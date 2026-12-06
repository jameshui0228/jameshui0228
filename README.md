# HUI CHANG MIN JAMES

**English** | [한국어](README.ko.md)

**Turning messy questions into verified analyses, working AI products, and reusable tools.**

I study Industrial Management Engineering at Korea University and founded **SDA**, a student-led data analytics society where I serve as president. My work spans AI-assisted product engineering, causal/statistical modeling, and community operations.

[Full Portfolio](https://github.com/jameshui0228/data-analysis-portfolio) · [Daily Friends (Live)](https://daily-friends-web.vercel.app) · [SDA](https://ku-sda.com) · [Email](mailto:jameshui0228@gmail.com)

---

## Featured Work

### AI Products & Platforms

- **[Daily Friends — AI Persona iOS & Web App](https://daily-friends-web.vercel.app)** · Co-Founder & CTO (3-person team) · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/daily-friends.md)<br/>
  Built SwiftUI iOS (TestFlight internal beta), Web PWA (Vercel), and Supabase backend (11 SQL migrations, Realtime, RLS, APNs). Switched from heavier models to Vertex AI Gemini Flash + approved-fact grounding, post-processing, and match-eval caching; verified with 206 automated tests.

  <a href="https://daily-friends-web.vercel.app">
    <img src="assets/daily-friends-showcase.png" alt="Daily Friends live landing, MyRoom, and 2D Seoul Plaza screens" width="100%" />
  </a>

- **[KU-SDA: Data Analytics Society & Official Platform](https://ku-sda.com)** · Co-Founder & President (3 cohorts) · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/sda-leadership.md)<br/>
  Established the society's 3-cohort curriculum and operating structure, leading 21 weekly regular sessions and a presentation at 2026 BDAI SUMMIT. To archive each cohort's sessions and member projects in one place, I solo-built and deployed `ku-sda.com` and its internal CSV auto-scoring platform end-to-end on Next.js, TypeScript, and Supabase (40 SQL migrations, 71 Playwright E2E tests), along with handover docs for non-developer officers.

  <a href="https://ku-sda.com">
    <img src="assets/ku-sda-preview.png" alt="KU-SDA official website ku-sda.com" width="100%" />
  </a>

- **[Evidence-Tracked AI Research CLI](https://github.com/jameshui0228/korea-startup-intelligence-team-marketplace)** · Open-Source (Python · SQLite) · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/startup-intelligence.md)<br/>
  Separates primary sources, confirmed facts, assumptions, and counterevidence in SQLite so LLM research does not mix guesses with verified facts; validated with 586 Python tests.

---

### Data Analysis, Causal Inference & Scouting

- **[KBO 10-Day Demotion Causal Inference (2023–2026)](https://github.com/jameshui0228/kbo-demotion-causal-inference-2023-2026)** · `723K Roster Rows · 882K 3D Pitches · 1:3 Matching & DiD` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/kbo-demotion-causal-inference-2023-2026.md)<br/>
  Evaluated whether 10–25 day minor-league reset demotions actually improve slumped players. Leave-Out 1:3 Mahalanobis matching, Event-Study, and DiD show **98–100% of observed rebounds are regression to the mean (`p = 0.83 / 0.86`)**, while quantifying call-up opportunity cost (`-11.6p wOBA`).

  <a href="https://github.com/jameshui0228/kbo-demotion-causal-inference-2023-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/kbo-demotion-causal-inference-2023-2026/main/outputs/figures/fig1_event_study_parallel_trends.png" alt="KBO 10-Day Demotion Event-Study and Matched Control Comparison" width="100%" />
  </a>

- **[Woo-Suk Go: MLB Failure & 5-Day KBO Rebound 3D Forensics](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026)** · `KBO 3D · AAA Statcast · MLB Hawk-Eye` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/kbo-mlb-go-woosuk-forensics-2023-2026.md)<br/>
  A–B–A natural experiment explaining how the same `152 km/h` fastball dropped from top 1.7% in KBO to bottom 0.7% MLB bullpen stuff (`Stuff+ 82.0`, ERA `9.00`) before rebounding 5 days later in KBO (`ERA 1.57`, `99.3%ile CSW%`).

  <a href="https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026/main/outputs/figures/fig1_aba_league_cliff.png" alt="Woo-Suk Go Cross-League Stuff Cliff and 4-Year Trajectory" width="100%" />
  </a>

- **[MLB Macro Trends & Chicago White Sox Target Scouting](https://github.com/jameshui0228/mlb-white-sox-scouting)** · `2.77M Statcast Pitches · Active MLB Scout Feedback` · [Case Study](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/mlb-white-sox-scouting.md)<br/>
  Domain-adapted MLB+AAA screening (`1,213 → 156 → 3 → Wilber Dotel`), outfield evaluation (`Tyrone Taylor`), 5-page executive brief, and a 1-page front-office scouting standard refined after coffee-chat feedback with an active MLB (Arizona Diamondbacks) scout.

<details>
<summary><strong>More Analytics, Optimization & ML Projects (7 studies)</strong></summary>

- **[2027 KBO Unsigned FA Valuation & Optimal Matching](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching)** — 882K 3D pitches, FA compensation taxes, Hungarian linear assignment & 10,000-run Monte Carlo simulation.
- **[Samsung Lions FA Valuation & 2027 Simulation](https://github.com/jameshui0228/samsung-lions-fa-valuation-2026-2027)** — 882K-pitch xERA (`R² 0.582`), skill PCA embeddings, ABS analysis & 10,000-run simulation.
- **[KBO Count Game Theory & Absorbing Markov Chain](https://github.com/jameshui0228/kbo-count-game-theory-2023-2026)** — 12-state absorbing Markov chain, 2D kernel expected-wOBA surface & within-pitcher fixed effects.
- **[KBO Summer Heat Physics (2023–2026)](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026)** — 2,866-game weather + 882K 3D pitch aerodynamics & Gocheok Dome natural experiment.
- **[KBO Winning Formula (2023–2026)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026)** — 40 team-seasons domestic depth vs. foreign WAR decomposition & KU-SDA magazine feature.
- **[KBO Foreign Player Recruitment (23p Proposal)](https://github.com/jameshui0228/kbo-foreign-player-recruitment)** — 1,745 multi-league players; identified entity-level validation drop (`AUC 0.833 → 0.650`) and integrated contract constraints.
- **[Statiz KBO Pre-Game Win Prediction (2nd Place)](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/statiz-kbo-prediction.md)** — Daily API snapshots across 232 live games with probability calibration in the overconfident 60–70% band.

See the complete evidence-linked index in **[data-analysis-portfolio](https://github.com/jameshui0228/data-analysis-portfolio)**.

</details>

*Note: The KBO 3D tracking series builds on a shared 882K-pitch and 723K-roster pipeline, using AI coding tools for rapid iteration while independently checking statistical assumptions, placebo tests, and edge cases.*

---

## Core Toolkit

- **Analysis & Modeling:** Python, Pandas, NumPy, scikit-learn, CatBoost, LightGBM, XGBoost, causal inference (matching, DiD), optimization, Monte Carlo, grouped & temporal validation
- **AI & LLM Systems:** Vertex AI Gemini, OpenAI API, grounded/verified outputs, response caching, AI-assisted engineering & verification (Codex)
- **Web, App & Backend:** Next.js, TypeScript, SwiftUI (iOS TestFlight · APNs), Supabase (PostgreSQL, Auth, Realtime, RLS, Edge Functions), SQLite, Vercel, Playwright & automated testing
- **Product & Operations:** Problem framing, MVP scoping, user-test iteration, structured reports, non-developer handover documentation
