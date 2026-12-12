# 허창민

**한국어** | [English](README.md)

**데이터로 가설을 검증하고, 실제로 동작하는 서비스와 실무 도구까지 직접 만듭니다.**

고려대학교 산업경영공학부에서 공부하며 스포츠 데이터 분석 학회 **SDA를 공동 창립해 1~3기 회장으로 운영**하고 있습니다. AI 기반 iOS·웹 서비스 개발부터 통계 모델링·데이터 분석, 학회 운영과 문서화까지 직접 맡아 왔습니다.

[전체 포트폴리오](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/README.ko.md) · [Daily Friends (Live)](https://daily-friends-web.vercel.app) · [SDA 홈페이지](https://ku-sda.com) · [이메일](mailto:jameshui0228@gmail.com)

---

## 대표 작업

### AI 프로덕트 · 서비스

- **[데일리 프렌즈 — AI 페르소나 iOS·웹 서비스](https://daily-friends-web.vercel.app)** · 공동 창립자 & CTO · 3인 팀 · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/daily-friends.ko.md)<br/>
  SwiftUI iOS TestFlight 빌드, Vercel 웹, Supabase 백엔드(11개 SQL 마이그레이션 · Realtime · RLS · APNs)를 구축했습니다. 초기 테스트에서 확인된 응답 지연과 비용 문제를 줄이기 위해 경량 Vertex AI Gemini Flash와 승인 사실 기반 근거 제한·후처리·캐싱 구조로 전환하고, 자동화 테스트 206건으로 검증했습니다.

  <a href="https://daily-friends-web.vercel.app">
    <img src="assets/daily-friends-showcase.png" alt="데일리 프렌즈 랜딩, 마이룸, 2D 성수역 광장 화면" width="100%" />
  </a>

- **[고려대학교 스포츠 데이터 분석 학회 SDA 창립·운영](https://ku-sda.com)** · 공동 창립자 · 1~3기 회장 · [운영 사례](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/sda-leadership.ko.md)<br/>
  학회 설립부터 3개 기수 커리큘럼과 운영 체계를 직접 세우고, 매주 정규 세션 21회차와 2026 BDAI SUMMIT 발표를 이끌었습니다. 기수별 세션과 부원들의 결과물을 한곳에 아카이빙하기 위해 기획부터 개발·배포까지 단독으로 공식 웹사이트 `ku-sda.com`과 내부 대회 CSV 자동 채점 시스템을 구축했으며, Next.js·TypeScript·Supabase 기반 40개 SQL 마이그레이션과 Playwright E2E 71건으로 검증하고 비개발 운영진용 인수인계 문서까지 정리했습니다.

  <a href="https://ku-sda.com">
    <img src="assets/ku-sda-preview.png" alt="고려대학교 스포츠 데이터 분석 학회 SDA 공식 웹사이트 ku-sda.com" width="100%" />
  </a>

- **[근거 정리용 AI 리서치 CLI 도구](https://github.com/jameshui0228/korea-startup-intelligence-team-marketplace)** · 개인 프로젝트 · Python · SQLite · [정리 문서](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/startup-intelligence.ko.md)<br/>
  LLM 리서치에서 추측이 사실처럼 섞이는 문제를 줄이기 위해 원문 출처, 확인된 사실, 검증할 가정, 반대 근거를 SQLite에 분리 기록하는 워크플로를 설계하고 Python 테스트 586건으로 검증했습니다.

---

### 데이터 분석 · 모델링 · 스카우팅

- **[스탯티즈 KBO 실시간 승부예측 — 최종 2위 (2026)](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/statiz-kbo-prediction.ko.md)** · `경기 전 API 스냅샷 · CatBoost 앙상블 · 232경기 실전 운영`<br/>
  경기 후 정보와 당일 데이터 누수를 차단한 경기 전 API 스냅샷 파이프라인을 구축해 V2에서 V10 앙상블까지 고도화했습니다. 동일 155경기 검증 정확도를 `49.0%`에서 `62.6%`로 끌어올렸고, 실전 운영에서 확인된 홈팀 편향과 확률 과신 구간을 로짓 축소 `0.65`와 `42.5–57.5%` 상한으로 보정해 V11 232경기 순차 라이브 예측(`정확도 55.6%`, `ROC-AUC 0.591`, `Brier 0.246`)을 운영하며 최종 2위를 기록했습니다.

  <a href="https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/statiz-kbo-prediction.ko.md">
    <img src="assets/statiz-kbo-prediction.png" alt="스탯티즈 KBO 승부예측 최종 2위 모델 진화 사다리 및 V11 232경기 실전 라이브 확률 보정 곡선" width="100%" />
  </a>

- **[삼성 라이온즈 FA 가치평가 & 2027 시뮬레이션](https://github.com/jameshui0228/samsung-lions-fa-valuation-2026-2027)** · `88만 구 3D · 스킬 PCA · 1만 회 몬테카를로` · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/samsung-lions-fa-valuation-2026-2027.ko.md)<br/>
  88만 구 3D 트래킹 기반 기대성적(`xERA 5-Fold CV R² 0.582`, Empirical-Bayes `xwOBA`)과 8D·10D 스킬 PCA 임베딩으로 원태인의 불운 저평가(`ERA 4.52` vs `xERA 3.56`)와 구자욱의 BABIP 과열(`.415`)을 분리해 냈습니다. KBO ABS 존 급변 검정(`p = 0.00003`)과 2027 시즌 1만 회 몬테카를로 시뮬레이션으로 동시 이탈 시 무보강 `72.3승`에서 분산 대체 `+7.8 WAR` 적용 시 `78.7승`(5강 `85.8%`)까지 복원되는 전략을 제시했습니다.

  <a href="https://github.com/jameshui0228/samsung-lions-fa-valuation-2026-2027">
    <img src="https://raw.githubusercontent.com/jameshui0228/samsung-lions-fa-valuation-2026-2027/main/magazine/charts/fig4_front_office_decision_and_2027_mc.png" alt="삼성 라이온즈 팀 WAR 의존도 변화와 2027년 시나리오별 1만 회 몬테카를로 승수 분포" width="100%" />
  </a>

- **[KBO 승리 방정식 (2023–2026)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026)** · `40개 팀-시즌 전수 · KU-SDA 매거진 수록` · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/kbo-winning-formula-2023-2026.ko.md)<br/>
  최근 4시즌 40개 팀-시즌 전수 분석으로 토종 WAR이 승수 분산의 `81.0%`를 설명하는 반면 외국인·아시아쿼터 WAR은 `28.2%`에 그친다는 5배 영향력 격차(`β 0.826` vs `0.167`)를 확인했습니다. 5대 전력 축 분해(`R² 0.853`)에서 토종 불펜(`r = +0.789`)과 6번째 이후 야수 뎁스(`r = +0.715`)가 주전 상위 5명(`r = +0.470`)보다 순위를 더 크게 가르는 구조를 규명하고, 1점 차 승률과 득점권 클러치의 연도 간 재현성이 노이즈에 가깝다는 점을 정리했습니다.

  <a href="https://github.com/jameshui0228/kbo-winning-formula-2023-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/kbo-winning-formula-2023-2026/main/magazine/charts/fig2_five_pillars_depth.png" alt="KBO 6대 전력 축 승수 상관계수와 연도별 가을야구 상위 5팀 대 하위 5팀 WAR 격차" width="100%" />
  </a>

- **[두산 곽빈 154km/h 포심·3D 터널링 & 포수 교란 해부 (2026)](https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026)** · `22만 구 실측 RV · 150ms 3D 터널링 · 경험적 베이즈` · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/doosan-kwak-bin-pitch-sequencing-2026.ko.md)<br/>
  단순 집계에서 나타난 '신예 윤준호 효과'(`.235` vs 양의지 `.283`)가 후반기 편중에 따른 시기 교란임을 통제 검증(`p = 0.956`, 다변량 OLS `p = 0.758`)으로 밝히고, 곽빈 2,664구의 19대 2구 마르코프 전이를 해부했습니다. 1위 황금 터널 `커터 → 체인지업`(`23.1 cm → 49.3 cm`, `2.13배`, `RV/100 -4.98`)과 19위 꼴찌 함정 `커터 → 포심`(`RV/100 +2.82`, 순열검정 `p = 0.0057`, KBO `56,661구` 교차검증)을 규명해 구속 증가 없이 시즌 `2.94–6.05실점`을 아끼는 2027 처방전을 도출했습니다.

  <a href="https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026/main/charts/fig3_same_fastball_paradox.png" alt="곽빈 154km/h 포심 직전 구종별 성적 및 2026 KBO 56,661구 교차검증" width="100%" />
  </a>

- **[고우석 MLB 실패 & 5일 뒤 KBO 복귀 3D 해부](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026)** · `KBO 3D · AAA 스탯캐스트 · MLB 호크아이` · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/kbo-mlb-go-woosuk-forensics-2023-2026.ko.md)<br/>
  같은 `152 km/h` 직구가 KBO 상위 1.7%에서 MLB 하위 0.7%(`Stuff+ 82.0`, `ERA 9.00`)로 급락했다가 5일 뒤 KBO 복귀전에서 `ERA 1.57`(`CSW% 99.3%ile`)로 반등한 A–B–A 자연실험을 3D 물리 트래킹으로 규명했습니다.

  <a href="https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026">
    <img src="https://raw.githubusercontent.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026/main/outputs/figures/fig1_aba_league_cliff.png" alt="고우석 한·미 리그 구위 절벽 및 4년 궤적 비교" width="100%" />
  </a>

- **[MLB 리그 트렌드 & 시카고 화이트삭스 타겟 스카우팅](https://github.com/jameshui0228/mlb-white-sox-scouting)** · `277만 구 · 현직 MLB 스카우트 피드백` · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/mlb-white-sox-scouting.ko.md)<br/>
  MLB·AAA 투수 1,213명 대상 도메인 적응 스크리닝으로 최종 타겟 `Wilber Dotel`을 도출하고 외야수 `Tyrone Taylor`를 평가했습니다. 현직 애리조나 다이아몬드백스 스카우트 피드백을 반영해 1페이지 스카우팅 표준 양식과 5페이지 요약 브리프로 정리했습니다.

  <a href="https://github.com/jameshui0228/mlb-white-sox-scouting">
    <img src="https://raw.githubusercontent.com/jameshui0228/mlb-white-sox-scouting/main/presentation_and_magazine/charts/fig3_funnel_and_domain_adaptation.png" alt="MLB·AAA 투수 1,213명 5-Gate 스크리닝 퍼널과 AAA→MLB 분산 보존형 도메인 적응 차트" width="100%" />
  </a>

<details>
<summary><strong>추가 분석 · 최적화 · ML 프로젝트 4건 보기</strong></summary>

- **[2027 KBO 미계약 FA 적정 몸값 & 최적 매칭](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching)** — 88만 구 3D · A/B/C 등급 보상 부담 · 헝가리안 최적 배정 · 1만 회 몬테카를로 시뮬레이션.
- **[KBO 카운트 게임이론 · 흡수 마르코프 체인](https://github.com/jameshui0228/kbo-count-game-theory-2023-2026)** — 12상태 흡수 마르코프 체인, 2D 커널 기대 wOBA 곡면 및 투수 고정효과 분석.
- **[KBO 여름 폭염 물리학 (2023–2026)](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026)** — 2,866경기 기상 · 88만 구 3D 공기역학 및 고척돔 자연실험.
- **[외국인 선수 영입 의사결정 제안서 (23p)](https://github.com/jameshui0228/kbo-foreign-player-recruitment)** — 다출처 1,745명 통합, 선수 단위 검증 한계(`AUC 0.833 → 0.650`) 확인 후 계약·시장 조건 반영.

전체 근거·산출물 목록은 [**data-analysis-portfolio**](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/README.ko.md)에서 확인할 수 있습니다.

</details>

*참고: KBO 3D 트래킹 분석 시리즈는 공통 88만 구 투구 데이터 파이프라인 위에서 AI 코딩 도구로 가설별 분석 모듈을 빠르게 구현한 뒤, 통계 가정·경계 조건·수치를 직접 교차 검증해 정리했습니다.*

---

## 주로 다루는 도구와 역량

- **분석 · 모델링:** Python, Pandas, NumPy, scikit-learn, CatBoost, LightGBM, XGBoost, 통계 모델링·자연실험, 최적화·몬테카를로, 그룹·시계열 검증
- **AI · LLM 서비스:** Vertex AI Gemini, OpenAI API, 사실 기반 출력 검증·캐싱, AI 기반 개발 워크플로·테스트 검증
- **웹 · 앱 · 백엔드:** Next.js, TypeScript, SwiftUI(iOS TestFlight · APNs), Supabase(PostgreSQL·Auth·Realtime·RLS·Edge Functions), SQLite, Vercel, Playwright·자동화 테스트
- **기획 · 운영:** 문제 정의, MVP 범위 설정, 사용자 테스트 기반 개선, 분석 보고서, 비개발 운영진용 인수인계 문서화
