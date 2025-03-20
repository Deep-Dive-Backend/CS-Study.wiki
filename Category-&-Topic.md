## 네트워크
- 프로토콜 기본 개념
    - TCP와 UDP의 차이점
    - TCP 3, 4 way handshake
    - HTTP와 HTTPS의 차이점
    - HTTPS와 SSL Handshake
    - GET과 POST의 차이점
    - HTTP 메서드와 역할

- 웹 통신의 흐름
    - 웹 통신의 큰 흐름: https://www.google.com/ 을 접속할 때 일어나는 일
    - OSI 7계층과 TCP/IP 4계층
    - CORS란 무엇인가?
    - RESTful의 개념과 특징
    - 쿠키와 세션의 차이

- 웹 서버와 로드 밸런싱
    - 웹 서버 소프트웨어(Apache, Nginx)의 역할과 동작 계층
    - Reverse Proxy와 Load Balancer의 차이점
    - 로드 밸런싱 알고리즘 (Round Robin, Least Connections 등)
    - 로드 밸런싱(Load Balancing) 개념
    - Round Robin DNS

- 최신 웹 통신 기술
    - HTTP/2와 HTTP/3의 차이점과 개선점
    - gRPC와 REST의 비교와 사용 사례
    - WebSocket과 HTTP/2의 차이점과 활용
    - TCP/IP Socket과 WebSocket의 차이
    - WebSocket과 Socket.io의 차이

- 네트워크 인프라
    - DNS 캐싱과 DNS 전파 지연 문제
    - CDN(Content Delivery Network) 활용과 구조
    - Frame, Packet, Segment, Datagram의 개념
    - TCP/IP 흐름제어와 혼잡제어
    - TCP/IP 헤더 분석


## 운영체제
- 프로세스와 스레드 관리
    - 프로세스와 스레드의 차이
    - 컨텍스트 스위칭
    - 멀티스레드 프로그래밍
    - 프로세스 동기화
    - 세마포어와 뮤텍스의 차이
    - Thread-safe의 개념과 설계 방법
    - 교착상태와 기아상태 해결 방법
    - 멀티 프로세스 대신 멀티 스레드를 사용하는 이유
    - 사용자 수준 스레드와 커널 수준 스레드
    - PCB와 Context Switching 개념
    - IPC(Inter Process Communication) 기법
    - 시스템 콜(System Call)의 개념
    - 인터럽트(Interrupt)의 개념

- 메모리 관리와 최적화
    - 가상 메모리와 페이지 교체 알고리즘
    - 캐시의 지역성(Locality)
    - 메모리 관리 전략(Paging, Segmentation)
    - 메모리 매핑과 메모리 풀 관리
    - Heap, Stack, Metaspace의 메모리 영역 구분

- 스케줄링과 성능 모니터링
    - CPU 스케줄러와 알고리즘(FCFS, SJF, Priority Scheduling, RR)
    - CPU 스케줄링에서 선점과 비선점의 차이
    - 시스템 모니터링 도구 사용 (htop, iostat, vmstat 등)
    - 커널 파라미터 튜닝 (sysctl.conf)
    - 리눅스 커널 구조와 프로세스 관리

## 데이터베이스
- 기본 개념과 성능 관리
    - 인덱스의 개념과 장단점
    - JOIN의 개념과 활용
    - RDBMS와 NoSQL의 차이점
    - Query Optimization과 Index 튜닝
    - 데이터베이스 성능 모니터링 (Slow Query, Index Hit Ratio)
    - Statement와 PreparedStatement의 차이
    - 무결성 제약 조건
    - 옵티마이저(Optimizer) 역할과 튜닝

- 트랜잭션 관리
    - 트랜잭션과 ACID 특성
    - 트랜잭션 격리 수준(Transaction Isolation Levels)
    - ACID와 BASE의 비교와 활용 사례

- 데이터 모델링과 고급 활용
    - 정규화와 비정규화
    - Redis와 Memcached의 차이점
    - Elasticsearch의 개념과 인덱스 구조
    - 데이터베이스 파티셔닝과 샤딩 전략
    - 복제와 클러스터링 (Master-Slave, Master-Master)
    - 객체 관계 매핑(ORM) 개념


## 자료구조/알고리즘
- 기본 자료구조
    - 배열과 링크드 리스트의 차이
    - List와 Set의 차이
    - 스택과 큐
    - 힙과 우선순위 큐

- 해싱과 검색
    - 해시 함수와 해시 테이블
    - Bloom Filter와 HyperLogLog의 활용
    - 고급 해시 기법 (Consistent Hashing)

- 트리와 그래프
    - 트리와 이진 탐색 트리(BST)
    - B-Tree, B*Tree, B+Tree
    - Red-Black Tree와 균형 트리
    - Trie 자료구조의 활용
    - 그래프 탐색 알고리즘(DFS, BFS)
    - 최소 신장 트리(Kruskal, Prim 알고리즘)


## Java & Spring
- Java 기본 개념
    - JVM의 구조와 GC의 원리
    - 컬렉션 프레임워크
    - 제네릭(Generic)
    - 애노테이션(Annotation)
    - 오버라이딩과 오버로딩
    - 인터페이스와 추상 클래스의 차이
    - 접근 제어자(Access Modifier)

- Spring 기본 개념
    - Spring DI와 IoC의 동작 원리
    - Spring Bean의 생성과 관리
    - Autowiring과 DI 종류
    - Dispatcher Servlet의 동작 원리

- Spring 고급 개념
    - AOP와 트랜잭션 관리
    - Spring Security와 인증/인가 처리
    - Spring WebFlux와 Reactive Programming
    - Spring Data JPA와 연관관계 매핑

## DevOps / CI/CD
- CI/CD 개념과 도구
    - CI/CD의 개념과 장점
    - GitHub Actions와 Jenkins 활용

- 컨테이너와 오케스트레이션
    - Docker와 컨테이너 가상화
    - Kubernetes와 컨테이너 오케스트레이션
    - Prometheus와 Grafana를 이용한 모니터링



***

## Java & Spring Boot
- 객체지향 프로그래밍 (OOP)
    - 상속과 인터페이스의 차이점
    - 자바에서 다중 상속이 불가능한 이유가 무엇인지
    - 추상 클래스와 인터페이스의 차이점은 무엇이며, 각각을 언제 사용해야 하는지
    - 부모 클래스의 메서드를 오버라이딩할 때 주의해야 할 점은 무엇인지
- Spring Boot의 Service 계층
    - @Service 어노테이션의 역할은 무엇인지
    - Service 계층에서 트랜잭션을 관리하는 방법은 무엇인지
    - 스프링에서 의존성 주입을 수행하는 방법에는 어떤 것이 있는지
- DTO (Data Transfer Object)
    - DTO와 Entity의 차이점은 무엇인지
    - Lombok을 활용하여 DTO를 만들 때 @Getter, @Setter, @AllArgsConstructor, @NoArgsConstructor 등의 어노테이션을 사용하는 이유는 무엇인지
    - DTO를 사용하지 않고 Entity를 그대로 반환할 경우 발생할 수 있는 문제점은 무엇인지
- Controller에서 요청 처리
    - @RequestParam과 @PathVariable의 차이점은 무엇인지
    - @RequestParam을 사용할 때 기본값을 설정하는 방법
    - @RequestParam을 이용해 여러 개의 값을 받을 수 있는지, 만약 가능하다면 어떻게 구현할 수 있는지
    - @ModelAttribute와 @RequestParam의 차이점은 무엇인지
    - Spring에서 GET 요청과 POST 요청에서 @RequestParam이 어떻게 동작하는지
- @PutMapping 관련 개념
    - @PutMapping과 @PostMapping의 차이점은 무엇인지
    - @PutMapping을 사용할 때 요청 본문을 처리하는 방법은 무엇인지
    - @RequestBody를 이용해 @PutMapping 요청에서 객체 바인딩을 수행하는 방법은 무엇인지
    - PUT 요청을 처리할 때 보안적인 측면에서 고려해야 할 사항은 무엇인지
- 스프링의 핵심 개념
    - DAO, DTO, VO, Entity, BO의 차이점은 무엇인지
    - AOP란 무엇이며, 어떤 경우에 사용되는지
    - @Bean, @Configuration, @Component의 역할과 차이점
- Garbage Collection (GC)
    - Java의 GC 과정
    - GC 알고리즘의 종류와 특징

## Database & SQL
- 데이터베이스 기본 개념
    - 데이터베이스와 파일 시스템의 차이점은 무엇인지
    - 데이터베이스 풀(Connection Pool)이란 무엇인지, 어떤 이점이 있는지
    - 키(Key)의 개념 및 종류(Primary Key, Foreign Key, Unique Key 등)는 무엇인지
    - 인덱스(Index)의 개념과 성능 최적화에 미치는 영향은 무엇인지
    - 객체 관계 매핑(ORM)이란 무엇인지, 이를 사용하는 이유는 무엇인지
- 데이터베이스 이상현상과 정규화
    - 이상현상이란 무엇인지, 이를 방지하는 방법은 무엇인지
    - 정규화의 목적과 주요 정규형은 무엇인지
- 트랜잭션과 RDBMS vs NoSQL
    - 트랜잭션이란 무엇인지, ACID 속성은 무엇인지
    - RDBMS와 NoSQL의 차이점은 무엇인지
- 고급 데이터베이스 개념
    - 데이터베이스 리플리케이션이란 무엇인지, 어떤 장점이 있는지
    - 데이터 파티셔닝이란 무엇인지, 어떤 방식이 있는지
    - 옵티마이저의 역할은 무엇인지
    - 데이터 무결성 제약 조건에는 어떤 것들이 있는지

## Git & GitHub
- Git 기본 개념
    - Git과 GitHub의 차이점은 무엇인지
    - Git에서 Staging Area는 어떤 역할을 하는지
    - Git과 SVN의 차이점은 무엇인지
- Git 명령어 및 기능
    - Merge와 Pull Rebase의 차이점은 무엇인지
    - git stash란 무엇인지, 언제 사용하는지
    - git cherry-pick의 개념과 사용 사례는 무엇인지

## 디자인 패턴 
- 싱글톤 패턴
    - 자바의 싱글톤과 스프링의 싱글톤의 차이점은 무엇인지
    - 싱글톤 패턴의 장단점은 무엇인지
    - 싱글톤 패턴을 사용할 때 발생할 수 있는 동시성 문제는 무엇인지, 이를 해결하는 방법은 무엇인지

## 개발 방법론
- TDD (Test-Driven Development)
    - TDD(Test-Driven Development)란 무엇인지, 어떤 장점이 있는지
- DDD (Domain-Driven Design)
    - DDD(Domain-Driven Design)의 개념과 핵심 원칙은 무엇인지
- 애자일 개발 방법론
    - 애자일의 핵심 원칙과 장점은 무엇인지
    - 애자일과 스크럼의 차이점은 무엇인지
    - 스크럼에서 스프린트란 무엇인지

## 알고리즘 & 자료구조
- 알고리즘
    - 시간 복잡도와 Big-O 표기법은 무엇인지
    - Prim 알고리즘을 이용한 최소 신장 트리(MST) 생성 방법은 무엇인지
    - Greedy 알고리즘의 개념과 예제는 무엇인지
    - 대표적인 정렬 알고리즘의 종류와 각각의 개념은 무엇인지
- 자료구조
    - 힙의 개념과 활용 사례는 무엇인지
    - 해시의 개념과 충돌 해결 방법은 무엇인지
    - B-Tree와 B+Tree의 차이점은 무엇인지

## 컴퓨터 구조 & 운영체제
- 컴퓨터 구조
    - 2의 보수란 무엇인지
    - 패리티 비트와 해밍 코드의 개념은 무엇인지
    - 고정 소수점과 부동 소수점의 차이점은 무엇인지
- 운영체제
    - 프로세스와 스레드의 차이점은 무엇인지
    - 교착 상태의 조건과 해결 방법은 무엇인지
    - TCP와 UDP의 차이점은 무엇인지
    - 가상 메모리란 무엇인지
    - 세마포어의 개념과 활용 방법은 무엇인지