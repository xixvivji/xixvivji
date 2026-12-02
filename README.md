# 김지원 · Jiwon Kim

**백엔드 개발, AI 기능 구현, 서비스 배포를 경험한 김지원입니다.**

- Java와 Spring Boot로 주문·재고 같은 업무 규칙을 구현하고, 동시 요청에서 데이터 일관성을 검증했습니다.
- Python과 LangGraph로 LLM이 허용된 기록을 검색해 판단하게 하고, 응답의 근거를 검증하는 흐름을 만들었습니다.
- AWS에서 사설망과 접근 권한을 구성하고, 시연 배포 결과와 장애 대응 절차를 문서로 남겼습니다.

[웹 포트폴리오](https://xixvivji.github.io/) · [이메일](mailto:kjw3568@naver.com) · [Solved.ac](https://solved.ac/profile/kjw96041938)

## 교육

- **SK AX SKALA** · 2026.07–2026.12 (수료 예정) · 데이터 분석, 생성형 AI, RAG, 팀 프로젝트
- **삼성청년SW·AI아카데미 (SSAFY)** · 2025.07–2026.06
- **전남대학교** · 2018.03–2025.08 · 영어영문학 전공, 소프트웨어공학 부전공

## 대표 프로젝트

### 백엔드 · [SKALA Shop](https://github.com/xixvivji/SKALA-shop-api)
주문·재고·포인트를 한 트랜잭션으로 처리하고, 검색과 알림은 Kafka 이벤트로 분리했습니다. 재고 5개에 고객 20명이 동시에 주문하는 시나리오를 통합 테스트로 검증했습니다.  
[동시성 테스트](https://github.com/xixvivji/SKALA-shop-api/pull/75) · [검색 서비스 분리](https://github.com/xixvivji/SKALA-shop-api/pull/73)

### AI · [밤의 증언](https://github.com/xixvivji/deduction-game)
AI 참가자가 자기 역할과 관측 범위 안에서 기억을 검색하고, LangGraph가 모델 응답의 근거를 검증하도록 구현했습니다. 실제 모델을 연결한 7인 게임에서 기본 토론 모드를 종료까지 검증하고 AI 판단 72건을 기록했습니다.  
[AI 판단 코드](https://github.com/xixvivji/deduction-game/blob/main/game/decision.py) · [실제 모델 검증 기록](https://github.com/xixvivji/deduction-game/blob/main/reports/openai-live-v1.md)

### 인프라 · [ALZ’s well](https://github.com/xixvivji/alzs-well)
금융생활 변화 확인 서비스의 AWS 인프라를 맡았습니다. CloudFormation으로 사설망을 구성하고, 시연 배포에 필요한 임시 권한을 작업 후 회수하도록 했습니다.  
[CloudFormation 코드](https://github.com/xixvivji/alzs-well/blob/develop/infra/aws-staging/foundation.yaml) · [합성 데이터 배포 검증](https://github.com/xixvivji/alzs-well/blob/develop/docs/RELEASE_V0_1_4.md)

### 기타 프로젝트

| 프로젝트 | 주요 내용 |
| --- | --- |
| [RepoInvariant](https://github.com/xixvivji/RepoInvariant) | 설정·명세·테스트 간 불일치를 검사하는 Python CLI와 GitHub Action |
| [ARGUS](https://github.com/skala-mini-project-web/mini-project) | 금융 문서 위험 검토 서비스의 FastAPI 분석 Mock과 Docker Compose 구성 |
| [WeCall](https://github.com/xixvivji/WeCall) | 식품 회수 조건 검토·대상 판정·대응 이력을 연결한 업무용 MVP |
| [LUMEN / SmartCane](https://github.com/xixvivji/C102_LUMEN_PROJECT) | 시각장애인 보행 지원 앱의 실환경 데이터 검증과 k3s 모니터링 |
| [MUNG!](https://github.com/xixvivji/mung-shall) | 유기견 추천·매칭 파이프라인과 OpenVidu 미디어 서버 분리 |
| [Z멋대로](https://github.com/xixvivji/z-invest) | 주식 모의투자 서비스의 KIS 연동, 시세 수집, 매매·알림 구현 |
| [say.mine](https://github.com/xixvivji/say-mine) | 내 경험을 영어 말하기 연습 카드로 만드는 로컬 AI 학습 도우미 |

## 기술 스택

- **백엔드** · Java, Spring Boot, PostgreSQL, Redis, Kafka
- **AI** · Python, FastAPI, LangGraph, MCP
- **인프라** · AWS, CloudFormation, Docker, k3s, GitHub Actions, Prometheus, Grafana

<details>
<summary>GitHub 활동과 알고리즘</summary>

### GitHub

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=xixvivji&theme=tokyonight" alt="GitHub profile summary" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=xixvivji&theme=tokyonight" height="160" alt="GitHub stats" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=xixvivji&theme=tokyonight" height="160" alt="Repos per language" />
</p>

### Baekjoon

<p align="center">
  <a href="https://solved.ac/profile/kjw96041938">
    <img src="https://mazassumnida.wtf/api/v2/generate_badge?boj=kjw96041938" height="150" alt="Solved.ac profile badge" />
  </a>
</p>

</details>
