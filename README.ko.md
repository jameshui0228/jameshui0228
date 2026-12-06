# 허창민

**한국어** | [English](README.md)

**데이터를 분석하고 검증하며, 실제로 동작하는 서비스와 팀이 다시 쓸 수 있는 도구로 연결합니다.**

고려대학교 산업경영공학부에서 공부하고, 데이터 분석 학회 **SDA를 공동 창립해 1~3기 회장으로 운영**하고 있습니다. 통계·인과추론 분석부터 AI 기반 iOS·웹 서비스 개발, 커뮤니티 운영과 문서화까지 직접 맡아 완주해 왔습니다.

[전체 포트폴리오](https://github.com/jameshui0228/data-analysis-portfolio) · [Daily Friends (Live)](https://daily-friends-web.vercel.app) · [SDA 홈페이지](https://ku-sda.com) · [이메일](mailto:jameshui0228@gmail.com)

## 대표 작업

| 작업 | 무엇을 만들고 검증했나 | 보러 가기 |
|---|---|---|
| **KBO 2군 재정비 말소 인과 검증** | 일별 로스터 72만 행과 3D 트래킹 88만 구를 결합해 1:3 Leave-Out 매칭·Event-Study·DiD로 검증하고, 단기 재정비 반등의 98–100%가 평균 회귀(`p = 0.83 / 0.86`)임을 입증했습니다. | [저장소](https://github.com/jameshui0228/kbo-demotion-causal-inference-2023-2026) · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/kbo-demotion-causal-inference-2023-2026.ko.md) |
| **MLB 스카우팅 · 한·미 3D 트래킹 해부** | MLB 277만 구 기반 시카고 화이트삭스 타겟 스카우팅(현직 MLB 스카우트 피드백 반영 1p 양식), 고우석 한·미 호크아이 자연실험, 2027 KBO 미계약 FA 헝가리안 최적 배정을 정리했습니다. | [MLB 화이트삭스](https://github.com/jameshui0228/mlb-white-sox-scouting) · [고우석 3D 해부](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026) · [2027 FA 매칭](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching) |
| **데일리 프렌즈 — AI 페르소나 iOS·웹 서비스** | 3인 팀 공동 창립자 & CTO. SwiftUI iOS(TestFlight 내부 테스트)와 웹(Vercel), Supabase(Realtime·RLS·APNs)를 구축했고, 경량 Gemini Flash 전환·승인 사실 검증·캐싱과 자동화 테스트 206건으로 응답 속도와 신뢰성을 개선했습니다. | [라이브 서비스](https://daily-friends-web.vercel.app) · [사례 요약](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/daily-friends.ko.md) |
| **고려대학교 데이터 분석 학회 SDA 창립·운영** | 3개 기수 매주 정규 세션 21회차 발표와 2026 BDAI SUMMIT 발표를 이끌었습니다. Codex로 Next.js·TypeScript·Supabase 기반 공식 웹사이트 `ku-sda.com`과 내부 대회 채점 페이지를 배포하고 Playwright E2E 71건 검증과 인수인계 문서를 남겼습니다. | [ku-sda.com](https://ku-sda.com) · [운영 사례](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/projects/sda-leadership.ko.md) |
| **AI 리서치 도구 및 전체 분석 아카이브** | 출처·확인 사실·가정·반대 근거를 SQLite에 분리 기록하는 AI 리서치 CLI(Python 테스트 586건)와 삼성 FA 몬테카를로, 카운트 게임이론, 폭염 물리학, 승리 방정식, SSG 23p 보고서, 스탯티즈 2위 기록을 모아 두었습니다. | [AI 리서치 CLI](https://github.com/jameshui0228/korea-startup-intelligence-team-marketplace) · [전체 프로젝트](https://github.com/jameshui0228/data-analysis-portfolio/blob/main/README.ko.md) |

*참고: KBO 3D 트래킹 분석 시리즈는 공통 88만 구 투구·72만 행 로스터 파이프라인 위에서 AI 코딩 도구로 가설별 모듈을 빠르게 구현한 뒤, 통계 가정·플라시보 검증·수치를 직접 검산해 정리했습니다.*

## 주로 다루는 도구와 역량

- **분석 · 모델링:** Python, Pandas, NumPy, scikit-learn, CatBoost, LightGBM, XGBoost, 인과추론(매칭·DiD), 최적화·몬테카를로, 그룹·시계열 검증
- **AI · LLM 서비스:** Vertex AI Gemini, OpenAI API, 승인 사실 기반 출력 검증·캐싱, AI 코딩 도구 활용 개발 및 검증(Codex)
- **웹 · 앱 · 백엔드:** Next.js, TypeScript, SwiftUI(iOS TestFlight · APNs), Supabase(PostgreSQL·Auth·Realtime·RLS·Edge Functions), SQLite, Vercel, Playwright·자동화 테스트
- **기획 · 운영:** 문제 정의, MVP 범위 설정, 사용자 테스트 기반 개선, 분석 보고서, 비개발 운영진용 인수인계 문서화

모델의 높은 점수뿐 아니라 **데이터의 출처, 검증 조건, 결론의 한계**를 함께 남기려 합니다. 팀 성과와 개인 기여를 구분하고, AI 보조 도구를 쓴 작업도 실제 동작 결과물과 검증 기록으로 확인할 수 있게 정리합니다.
