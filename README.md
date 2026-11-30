# 김지원

**Backend · Infrastructure · AI Integration**

Java와 Spring Boot로 업무 규칙과 데이터 일관성을 구현합니다.  
AWS 배포와 접근 제어, 컨테이너 운영, AI 서비스 연동까지 경험했습니다.

[Portfolio](https://xixvivji.github.io/) · [Email](mailto:kjw3568@naver.com) · [Baekjoon](https://solved.ac/profile/kjw96041938)

## 대표 프로젝트

| 프로젝트 | 주요 구현 | 확인할 내용 |
| --- | --- | --- |
| **[SKALA Shop](https://github.com/xixvivji/SKALA-shop-api)** | 주문·재고·포인트를 하나의 트랜잭션으로 처리하고 검색·알림을 Kafka 기반 독립 서비스로 분리 | [동시성·Kafka·부하 테스트](https://github.com/xixvivji/SKALA-shop-api/pull/75) · [모니터링 구성](https://github.com/xixvivji/SKALA-shop-api/pull/69) |
| **[ALZ’s well](https://github.com/xixvivji/alzs-well)** | AWS 인프라 설계·구축·배포·운영 담당. Private EC2/RDS, SSM, 역할별 권한과 이미지 digest 기반 배포 구성 | [인프라 코드](https://github.com/xixvivji/alzs-well/blob/develop/infra/aws-staging/foundation.yaml) · [배포 검증 기록](https://github.com/xixvivji/alzs-well/blob/develop/docs/RELEASE_V0_1_4.md) |
| **[RepoInvariant](https://github.com/xixvivji/RepoInvariant)** | 환경변수·Java 버전·요구사항과 테스트 사이의 불일치를 검사하는 Python CLI와 GitHub Action 개발 | [검사 예제](https://github.com/xixvivji/RepoInvariant#see-it-catch-drift) · [PyPI](https://pypi.org/project/repoinvariant/) |

SKALA Shop은 Fake PG를 사용합니다. ALZ’s well은 합성 데이터로 검증했으며 시연 배포는 2026년 9월 종료했습니다. RepoInvariant는 공개 알파입니다.

## 프로젝트에서 다룬 문제

- **데이터 일관성** — 주문·재고·포인트의 트랜잭션 경계, 요청 멱등성, Outbox와 이벤트 중복 처리.
- **배포와 접근 제어** — CloudFormation, 사설망과 SSM, 배포용 임시 권한 회수, 이미지 고정과 복구 절차.
- **검증과 자동화** — PostgreSQL 통합 테스트, Prometheus·Grafana, Python 기반 설정·명세 검사.

## Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)

**Database / Cache**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Infra / DevOps**

![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

**AI / Data**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)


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
