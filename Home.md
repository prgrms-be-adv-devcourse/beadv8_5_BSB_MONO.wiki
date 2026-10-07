# 크루런 프로젝트 위키

크루런은 러닝 대회 참가권과 굿즈를 거래하고, 크루 단위 단체 접수를 지원하는 마켓플레이스입니다. 이 프로젝트는 백엔드와 프론트엔드를 한 저장소에서 관리하는 모노레포입니다.

## 🔗 프로젝트 링크

- [GitHub 저장소](https://github.com/prgrms-be-adv-devcourse/beadv8_1_BSB_MONO)
- [FigJam 아이디어 보드](https://www.figma.com/board/qyssISq5c48Pl6YM06dUxF/%EC%95%84%EC%9D%B4%EB%94%94%EC%97%90%EC%9D%B4%EC%85%98?node-id=703-21944&t=uB1RCuSePVnMhL2G-1)
- [Figma 프론트엔드 시안](https://www.figma.com/design/bBzCk3M8SBW4sE4lo69MYg/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C-%EC%8B%9C%EC%95%88?node-id=165-2&t=qXj7NiACKwARAypJ-1)

## 🧰 기술 구성

- 백엔드: Spring Boot, Java 25
- 프론트엔드: Next.js App Router, TypeScript
- 데이터·인프라: MySQL, Kafka 호환 Redpanda, Elasticsearch, Redis

## 🗂️ 저장소 구조

```text
.
├── backend/                  Spring Boot 백엔드
│   └── src/main/java/com/bukang/
│       ├── boundedcontext/   도메인 모듈
│       ├── shared/           도메인 간 공유 모델
│       ├── global/            공통 설정과 예외 처리
│       └── standard/          프레임워크 비종속 공통 코드
├── frontend/                 Next.js 프론트엔드
│   └── src/
│       ├── app/               라우팅과 전역 Provider
│       ├── views/             화면 조립
│       ├── widgets/           여러 기능을 묶은 UI
│       ├── features/          사용자 행동 단위 기능
│       ├── entities/          도메인 객체
│       └── shared/            API, 설정, 유틸리티, 공용 UI
├── docs/
│   ├── ideation/              문제 정의, 경쟁 분석, 제품 기획
│   └── policy/                서비스 정책
└── .claude/rules/             코드·도구 사용 컨벤션
```

상세 안내: [저장소 README](https://github.com/prgrms-be-adv-devcourse/beadv8_1_BSB_MONO/blob/main/README.md), [백엔드 README](https://github.com/prgrms-be-adv-devcourse/beadv8_1_BSB_MONO/blob/main/backend/README.md), [프론트엔드 안내](https://github.com/prgrms-be-adv-devcourse/beadv8_1_BSB_MONO/blob/main/frontend/AGENTS.md).

## 🛠️ 개발 안내

- [개발 규칙](개발-규칙): 브랜치, 커밋, PR 및 코드 컨벤션
- [기획 문서](https://github.com/prgrms-be-adv-devcourse/beadv8_1_BSB_MONO/tree/main/docs/ideation)
- [서비스 정책](https://github.com/prgrms-be-adv-devcourse/beadv8_1_BSB_MONO/tree/main/docs/policy)
