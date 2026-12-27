

[이력서 보기](https://genius00hwan.github.io/genius00hwan/) · [이력서 PDF · v1.0](https://genius00hwan.github.io/genius00hwan/resume.pdf) · [포트폴리오 PDF · v1.0](https://genius00hwan.github.io/genius00hwan/portfolio.pdf)
# Hello Human 
## 김수환 | SW 개발자

기술을 선택할 때 동작 원리와 비용을 설명할 수 있고 싶습니다. 궁금한 동작은 작은 코드로 구현하고, 판단이 필요한 부분은 조건을 정해 비교합니다. 관찰한 결과와 그 결과가 성립하는 조건을 함께 기록합니다.

[학습 블로그](https://velog.io/@genius00hwan) · qnfn120@gmail.com

## 실험실 | 가설을 세우고 조건에 따라 확인하기

[실험 코드](https://github.com/genius00hwan/laboratory) · [실험 기록](https://velog.io/@genius00hwan/series/%EC%8B%A4%ED%97%98%EC%8B%A4)

설명을 읽고 이해한 내용이 실제로도 그렇게 동작하는지 확인합니다. 먼저 비교할 질문을 정리하고, 데이터와 실행 조건을 맞춘 뒤 결과를 관찰했습니다.

| 질문 | 확인한 방법 | 배운 점 |
| --- | --- | --- |
| 배치 도중 데이터가 바뀌면 집계 결과와 사용자 요청은 어떻게 달라질까? | MySQL 격리수준별 집계 결과·락 대기와 작업 점유 방식 비교 | 읽기 일관성과 경합 비용을 함께 보고, 트랜잭션 경계와 작업 점유 방식을 구분해야 함 |
| MySQL도 메모리에서 읽는다면 Redis와 어떤 차이가 날까? | 메모리 설정을 각각 256MB로 맞추고, 물리 읽기가 없는 warm run에서 인덱스 조회와 결과 캐시 비교 | 도입 효과는 단건 지연뿐 아니라 요청 패턴·결과 재사용성에 따라 판단해야 함 |
| `intern()`한 문자열은 계속 남아 있을까? | `WeakReference`·`ReferenceQueue`로 문자열 생성 방식별 객체 생존 관찰 | 문자열 공유와 객체의 생존 조건을 구분해야 함 |
| 인덱스는 파일 안에서 어떻게 탐색 범위를 줄일까? | 파일 기반 B+Tree의 삽입·노드 분할·단일 키 및 범위 탐색 구현 | 노드 분할과 리프 연결이 탐색·갱신 과정에서 맡는 역할을 이해 |
| 처리 큐를 공유할 때와 워커별로 나눌 때 무엇이 달라질까? | 공유 큐와 워커별 SPSC 큐 구성을 나눠 비교 | 큐 구현 자체와 작업 분배 구조·부하 조건을 분리해 해석해야 함 |

실험 수치는 해당 환경에서의 관찰값으로 남겨뒀습니다. 더 빠른 결과가 나왔는지와 함께, 어떤 조건에서 차이가 났고 무엇을 추가로 확인해야 하는지를 정리합니다.

## Java WAS | 직접 만들며 프레임워크의 설계 이유 이해하기

[구현 코드](https://github.com/genius00hwan/java-was) · [구현 기록](https://velog.io/@genius00hwan/series/%EC%99%9C-%ED%86%B0%EC%BA%A3%EC%9D%B8%EA%B0%80)

Spring과 WAS가 대신 처리하는 일을 이해하기 위해 순수 Java로 학습용 WAS를 만들었습니다. 소켓으로 들어온 요청이 파싱되고, 공통 처리를 거쳐 업무 코드에 전달된 뒤 응답으로 돌아가는 흐름을 직접 연결했습니다.

- **HTTP와 연결 관리:** 요청 파싱·응답 생성·Keep-Alive를 구현하며 스트림을 닫는 시점이 소켓의 수명에 미치는 영향을 확인했습니다. 연결 재사용과 자원 정리를 함께 다뤘습니다.
- **요청 처리의 책임 분리:** Filter Chain·Dispatcher·라우팅을 구현하며 공통 처리, 요청 분배, 업무 로직을 나누는 이유를 익혔습니다.
- **객체 생성과 의존성 관리:** 객체를 매번 생성하던 구조에서 싱글톤 관리와 작은 DI Container로 옮기며, 객체 생성 책임과 사용 책임을 분리하는 과정을 경험했습니다.
- **실행 자원 관리:** Thread Pool과 연결 관리 구조를 구현하며 동시 요청을 처리하는 방식과 자원 사용의 관계를 살폈습니다.

기능을 구현하는 과정에서 마주친 문제를 프레임워크의 구조와 연결해 봤습니다. 덕분에 사용하던 추상화가 어떤 일을 대신하고, 왜 그 책임을 나눴는지 구체적으로 설명할 수 있게 됐습니다.

## 학습 기록과 함께 성장하기

- **[HMG 소프티어 부트캠프 학습 기록](https://github.com/genius00hwan/softeer_wiki)** · 6기 Backend 수료, 2025.07 ~ 2025.08
- **[땅울림 서버·스프링 스터디](https://github.com/LandvibeDev/2024-server-summerCoding)** · 스터디장으로 15명 대상 강의·과제·코드 리뷰 운영. 설명과 구현 과제를 함께 준비하며 서로의 이해를 확인했습니다.
- **인하대학교 컴퓨터공학과 졸업** · 2021.03 ~ 2025.02

## 주로 사용하는 기술

- **개발:** Java, JavaScript, Spring Boot, Spring Batch, JPA/QueryDSL, iBatis/MyBatis, Python
- **데이터:** Oracle, PostgreSQL, MySQL, Redis
- **개발·운영 환경:** Docker, GitHub Actions, AWS, JEUS, Git, SVN
