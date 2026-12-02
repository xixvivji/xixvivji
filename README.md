# 김지원 · Jiwon Kim

**백엔드와 배포 환경을 함께 다루는 개발자입니다.**

- Java와 Spring Boot로 주문·재고 같은 업무 규칙을 구현하고, 동시 요청에서도 데이터가 일관되게 유지되는지 테스트합니다.
- 배포 문제가 생기면 애플리케이션 로그부터 프록시와 네트워크 설정까지 확인합니다.
- 설계에서 내린 결정과 검증한 범위를 코드와 문서에 남깁니다.

[웹 포트폴리오](https://xixvivji.github.io/) · [이메일](mailto:kjw3568@naver.com) · [Solved.ac](https://solved.ac/profile/kjw96041938)

## 교육

- **SK AX SKALA** · 2026.07–2026.12 (수료 예정) · 데이터 분석, 생성형 AI, RAG, 팀 프로젝트
- **삼성청년SW·AI아카데미 (SSAFY)** · 2025.07–2026.06
- **전남대학교** · 2018.03–2025.08 · 영어영문학 전공, 소프트웨어공학 부전공

## 대표 프로젝트

### [SKALA Shop](https://github.com/xixvivji/SKALA-shop-api)
주문·재고·포인트를 한 트랜잭션으로 처리하고, 검색과 알림은 Kafka 이벤트로 분리했습니다. 재고 5개에 고객 20명이 동시에 주문하는 시나리오를 통합 테스트로 검증했습니다.  
[동시성 테스트](https://github.com/xixvivji/SKALA-shop-api/pull/75) · [Prometheus·Grafana 구성](https://github.com/xixvivji/SKALA-shop-api/pull/69)

### [ALZ’s well](https://github.com/xixvivji/alzs-well)
금융생활 변화 확인 서비스의 AWS 인프라를 맡았습니다. CloudFormation으로 사설망을 구성하고, 시연 배포에 필요한 임시 권한을 작업 후 회수하도록 했습니다.  
[CloudFormation 코드](https://github.com/xixvivji/alzs-well/blob/develop/infra/aws-staging/foundation.yaml) · [합성 데이터 배포 검증](https://github.com/xixvivji/alzs-well/blob/develop/docs/RELEASE_V0_1_4.md)

### [RepoInvariant](https://github.com/xixvivji/RepoInvariant)
환경변수, Java 버전, 요구사항과 테스트가 파일마다 어긋나는지 확인하는 Python CLI와 GitHub Action입니다. 공개 알파로 배포했습니다.  
[검사 예제](https://github.com/xixvivji/RepoInvariant#see-it-catch-drift) · [PyPI](https://pypi.org/project/repoinvariant/)

### [ARGUS](https://github.com/skala-mini-project-web/mini-project) · 팀 프로젝트
FastAPI 분석 Mock과 일시 장애 재시도 시나리오를 구현하고, 팀의 Docker Compose 실행 환경을 구성했습니다.  
[분석 API PR](https://github.com/skala-mini-project-web/mini-project/pull/5) · [Compose PR](https://github.com/skala-mini-project-web/mini-project/pull/49)

## 기술 스택

- **백엔드** · Java, Spring Boot, PostgreSQL, Redis, Kafka
- **인프라** · AWS, CloudFormation, Docker, k3s, GitHub Actions, Prometheus, Grafana
- **자동화·AI 연동** · Python, FastAPI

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
