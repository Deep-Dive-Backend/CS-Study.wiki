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