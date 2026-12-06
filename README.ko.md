# 허창민

**한국어** | [English](README.md)

**데이터를 분석하고 검증하며, 실제로 동작하는 서비스와 팀이 다시 쓸 수 있는 도구로 연결합니다.**

고려대학교 산업경영공학부에서 공부하고, 데이터 분석 학회 **SDA를 공동 창립해 1~3기 회장으로 운영**하고 있습니다. AI 기반 iOS·웹 서비스 개발, 인과추론·통계 모델링, 커뮤니티 운영과 문서화를 직접 맡아 완주해 왔습니다.

[전체 포트폴리오](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/README.ko.md) · [Daily Friends (Live)](https://daily-friends-web.vercel.app) · [SDA 홈페이지](https://ku-sda.com) · [이메일](mailto:jameshui0228@gmail.com)

---

## 대표 작업

### AI 프로덕트 · 서비스

- **[데일리 프렌즈 — AI 페르소나 iOS·웹 서비스](https://daily-friends-web.vercel.app)** · 공동 창립자 & CTO (3인 팀) · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/daily-friends.ko.md)<br/>
  SwiftUI iOS(TestFlight 내부 테스트), 웹(Vercel), Supabase 백엔드(11개 SQL 마이그레이션 · Realtime · RLS · APNs)를 구축했습니다. 지인 테스트에서 확인된 지연·비용 문제를 해결하기 위해 경량 Vertex AI Gemini Flash와 승인 사실 기반 검증·후처리·캐싱 구조로 전환했고 자동화 테스트 206건으로 검증했습니다.

  <a href="https://daily-friends-web.vercel.app">
    <img src="assets/daily-friends-showcase.png" alt="데일리 프렌즈 랜딩, 마이룸, 2D 성수역 광장 화면" width="100%" />
  </a>

- **[고려대학교 데이터 분석 학회 SDA 창립·운영](https://ku-sda.com)** · 공동 창립자 · 1~3기 회장 · [운영 사례](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/sda-leadership.ko.md)<br/>
  아무것도 없던 상태에서 학회를 직접 창립해 3개 기수 커리큘럼을 설계하고, 매주 정규 세션 21회차 발표와 2026 BDAI SUMMIT 발표를 이끌었습니다. 기수별 세션 자료와 부원들의 프로젝트 결과물이 흩어지지 않고 쌓이도록 기획부터 개발·배포까지 혼자 직접 공식 웹사이트 `ku-sda.com`과 내부 대회 CSV 자동 채점 시스템을 구축했으며, Next.js·TypeScript·Supabase 40개 SQL 마이그레이션과 Playwright E2E 71건 검증, 비개발 운영진용 인수인계 문서까지 마무리했습니다.

  <a href="https://ku-sda.com">
    <img src="assets/ku-sda-preview.png" alt="고려대학교 데이터 분석 학회 SDA 공식 웹사이트 ku-sda.com" width="100%" />
  </a>

- **[근거 정리용 AI 리서치 CLI 도구](https://github.com/jameshui0228/korea-startup-intelligence-team-marketplace)** · 개인 오픈소스 (Python · SQLite) · [정리 문서](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/startup-intelligence.ko.md)<br/>
  LLM 리서치에서 추측이 사실처럼 섞이는 문제를 줄이기 위해 원문 출처, 확인된 사실, 검증할 가정, 반대 근거를 SQLite에 분리 기록하는 워크플로를 설계하고 Python 테스트 586건으로 검증했습니다.

---

### 데이터 분석 · 인과추론 · 스카우팅

- **[KBO 2군 재정비 말소 인과 검증 (2023–2026)](https://github.com/jameshui0228/kbo-demotion-causal-inference-2023-2026)** · `72만 행 로스터 · 88만 구 3D · 1:3 매칭 DiD` · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/kbo-demotion-causal-inference-2023-2026.ko.md)<br/>
  "2군에서 열흘 재정비하고 오면 반등한다"는 현장 통념을 Leave-Out 1:3 Mahalanobis 매칭·Event-Study·이중차분(DiD)으로 검증해, 체감 반등의 **98–100%가 평균 회귀(`p = 0.83 / 0.86`)**임을 입증하고 대체 콜업 기회비용(`-11.6p wOBA`)을 산출했습니다.

  <a href="https://github.com/jameshui0228/kbo-demotion-causal-inference-2023-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/kbo-demotion-causal-inference-2023-2026/main/outputs/figures/fig1_event_study_parallel_trends.png" alt="KBO 2군 재정비 말소 전후 성적 궤적과 1군 잔류 매칭 대조군 비교" width="100%" />
  </a>

- **[고우석 MLB 실패 & 5일 뒤 KBO 복귀 3D 해부](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026)** · `KBO 3D · AAA 스탯캐스트 · MLB 호크아이` · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/kbo-mlb-go-woosuk-forensics-2023-2026.ko.md)<br/>
  같은 `152 km/h` 직구가 KBO 상위 1.7%에서 MLB 하위 0.7%(`Stuff+ 82.0`, `ERA 9.00`)로 추락했다가 5일 뒤 KBO 복귀전에서 `ERA 1.57`(`CSW% 99.3%ile`)로 반등한 A–B–A 자연실험을 3D 물리 트래킹으로 규명했습니다.

  <a href="https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026/main/outputs/figures/fig1_aba_league_cliff.png" alt="고우석 한·미 리그 구위 절벽 및 4년 궤적 비교" width="100%" />
  </a>

- **[MLB 리그 트렌드 & 시카고 화이트삭스 타겟 스카우팅](https://github.com/jameshui0228/mlb-white-sox-scouting)** · `277만 구 · 현직 MLB 스카우트 피드백` · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/mlb-white-sox-scouting.ko.md)<br/>
  MLB+AAA 투수 1,213명 도메인 적응 스크리닝(`→ 최종 1인 Wilber Dotel`)과 외야수 `Tyrone Taylor` 검토, 현직 애리조나 다이아몬드백스 스카우트 커피챗 피드백을 반영한 1페이지 스카우팅 표준 양식과 5p 요약 브리프를 제작했습니다.

<details>
<summary><strong>나머지 분석 · 최적화 · ML 프로젝트 7건 펼쳐보기</strong></summary>

- **[2027 KBO 미계약 FA 적정 몸값 & 최적 매칭](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching)** — 88만 구 3D · A/B/C 등급 보상 부담 · 헝가리안 최적 배정 · 1만 회 몬테카를로 시뮬레이션.
- **[삼성 라이온즈 FA 가치평가 & 2027 시뮬레이션](https://github.com/jameshui0228/samsung-lions-fa-valuation-2026-2027)** — 88만 구 xERA(`R² 0.582`), 스킬 PCA 임베딩, ABS 분석 및 1만 회 시뮬레이션.
- **[KBO 카운트 게임이론 · 흡수 마르코프 체인](https://github.com/jameshui0228/kbo-count-game-theory-2023-2026)** — 12상태 흡수 마르코프 체인, 2D 커널 기대 wOBA 곡면 및 투수 고정효과 분석.
- **[KBO 여름 폭염 물리학 (2023–2026)](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026)** — 2,866경기 기상 · 88만 구 3D 공기역학 및 고척돔 자연실험.
- **[KBO 승리 방정식 (2023–2026)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026)** — 40개 팀-시즌 토종 vs 외국인 WAR 분해 및 KU-SDA 매거진 피처.
- **[외국인 선수 영입 의사결정 제안서 (23p)](https://github.com/jameshui0228/kbo-foreign-player-recruitment)** — 다출처 1,745명 통합, 선수 단위 검증 한계(`AUC 0.833 → 0.650`) 확인 후 계약·시장 조건 반영.
- **[스탯티즈 KBO 경기 전 승부 예측 (최종 2위)](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/statiz-kbo-prediction.ko.md)** — 일별 API 스냅샷으로 232경기 실전 운영 및 60–70% 확률 과신 보정.

전체 근거·산출물 목록은 **[data-analysis-portfolio](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/README.ko.md)**에서 확인할 수 있습니다.

</details>

*참고: KBO 3D 트래킹 분석 시리즈는 공통 88만 구 투구·72만 행 로스터 파이프라인 위에서 AI 코딩 도구로 가설별 모듈을 빠르게 구현한 뒤, 통계 가정·플라시보 검증·수치를 직접 검산해 정리했습니다.*

---

## 주로 다루는 도구와 역량

- **분석 · 모델링:** Python, Pandas, NumPy, scikit-learn, CatBoost, LightGBM, XGBoost, 인과추론(매칭·DiD), 최적화·몬테카를로, 그룹·시계열 검증
- **AI · LLM 서비스:** Vertex AI Gemini, OpenAI API, 승인 사실 기반 출력 검증·캐싱, AI 코딩 도구 활용 개발 및 검증(Codex)
- **웹 · 앱 · 백엔드:** Next.js, TypeScript, SwiftUI(iOS TestFlight · APNs), Supabase(PostgreSQL·Auth·Realtime·RLS·Edge Functions), SQLite, Vercel, Playwright·자동화 테스트
- **기획 · 운영:** 문제 정의, MVP 범위 설정, 사용자 테스트 기반 개선, 분석 보고서, 비개발 운영진용 인수인계 문서화
