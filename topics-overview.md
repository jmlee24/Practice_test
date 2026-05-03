# 정보처리기사 실기 12개 출제 영역

> NCS 기반 단원 구조. 각 영역의 단답/약술/코드 출제 비중 표시.

## 빠른 요약 표

| # | 영역 | 단답 | 약술 | 코드 | 학습 우선순위 |
|---|---|---|---|---|---|
| 1 | 요구사항-UML | ★★★ | ★★★ | - | ★★★★ |
| 2 | 화면설계-UI | ★★ | ★ | - | ★★ |
| 3 | 애플리케이션설계 (디자인패턴) | ★★★★ | ★★★ | - | ★★★★★ |
| 4 | 인터페이스설계 | ★★ | ★★ | - | ★★★ |
| 5 | 데이터입출력 (자료구조) | ★★ | ★ | ★★★★ | ★★★★ |
| 6 | 통합구현 | ★ | ★ | - | ★★ |
| 7 | 패키징-형상관리 | ★★★ | ★★ | - | ★★★ |
| 8 | 테스트 | ★★★ | ★★★ | - | ★★★★ |
| 9 | 인터페이스구현 | ★ | ★ | - | ★★ |
| 10 | SQL-DB | ★★★★ | ★★★ | ★★★★★ | ★★★★★ |
| 11 | 프로그래밍언어 | ★★ | ★ | ★★★★★ | ★★★★★ |
| 12 | OS-네트워크-보안-신기술 | ★★★★★ | ★★★ | - | ★★★★ |

---

## 1. 요구사항-UML

- 요구공학 4단계: 도출/분석/명세/검증
- 요구사항 분류: 기능/비기능
- UML 4+1 뷰: 논리/구현/프로세스/배포/유스케이스
- UML 다이어그램 9종: Use Case, Class, Sequence, Activity, State, Component, Deployment, Object, Package
- 럼바우(Rumbaugh) 분석: 객체 → 동적 → 기능 모델링
- 빈출 단답: "객체 간 메시지 흐름 다이어그램", "정적 구조 표현 다이어그램"
- 빈출 약술: UML 다이어그램의 종류와 용도

## 2. 화면설계-UI

- UI 유형: CLI/GUI/NUI/VUI/OUI
- UI 표준/지침: WCAG, KWCAG
- UI 설계 도구: 와이어프레임/스토리보드/프로토타입
- 빈출 단답: NUI/VUI 의미, 와이어프레임 정의

## 3. 애플리케이션설계 (디자인패턴) ⭐

- 객체지향 4대 특성: 캡슐화/상속/다형성/추상화
- SOLID 원칙: SRP/OCP/LSP/ISP/DIP
- 결합도(약→강): 자료/스탬프/제어/외부/공통/내용
- 응집도(약→강): 우연/논리/시간/절차/통신/순차/기능
- GoF 디자인 패턴 23종: 생성(5)/구조(7)/행위(11)
- 아키텍처 패턴: MVC, 레이어드, 파이프-필터, 브로커, P2P
- 미들웨어: MOM, RPC, ORB, WAS, TP-Monitor
- 빈출 단답: "팩토리 메서드는 어느 분류?", "결합도 가장 약한 것"
- 빈출 약술: SOLID 원칙 5개 설명, GoF 분류 설명

## 4. 인터페이스설계

- 시스템 인터페이스 요구사항
- 미들웨어 종류와 특징
- EAI: Point-to-Point, Hub&Spoke, Bus, Hybrid
- ESB

## 5. 데이터입출력 (자료구조) ⭐

- 자료구조: 스택/큐/덱/그래프/트리(이진/BST/AVL/B-Tree)
- 정렬 알고리즘: 버블/선택/삽입/퀵/병합/힙/쉘 시간복잡도
- 검색: 이진 탐색, 해싱
- 빈출 코드: 스택 구현, 정렬 알고리즘 추적, 트리 순회 결과

## 6. 통합구현

- 단위 모듈, 통합 개발 환경
- IDE/협업 도구

## 7. 패키징-형상관리

- 패키징 도구
- 릴리즈 노트
- DRM (Digital Rights Management): 워터마크/암호화/라이선스
- 형상관리: SVN, Git, CVS
- Git 명령어: clone/add/commit/push/pull/branch/merge/rebase
- 빈출 단답: "분산 형상관리 도구"

## 8. 테스트

- 화이트박스: 기초 경로/조건/루프/제어 흐름
- 블랙박스: 동치분할/경계값/원인효과/오류추정/비교
- 단위/통합/시스템/인수 테스트
- 알파/베타 테스트
- V 모델
- 회귀 테스트
- xUnit, Selenium 등 도구
- 빈출 단답: "동치 분할은 어느 테스트?", "V 모델 정의"
- 빈출 약술: 화이트박스 vs 블랙박스 비교

## 9. 인터페이스구현

- 데이터 통신 형식: JSON/XML/YAML
- IPSec, SSL/TLS, S-HTTP

## 10. SQL-DB ⭐⭐

- 정규화 1NF/2NF/3NF/BCNF/4NF/5NF
- 함수 종속, 부분/이행적/다치 종속
- 이상현상: 삽입/갱신/삭제
- 키 종류: 기본/후보/슈퍼/대체/외래
- 무결성 제약: 개체/참조/도메인/사용자정의
- ACID, 트랜잭션 상태, 회복기법, 동시성 제어
- DDL: CREATE, ALTER, DROP, RENAME, TRUNCATE
- DML: SELECT, INSERT, UPDATE, DELETE
- DCL: GRANT, REVOKE
- TCL: COMMIT, ROLLBACK, SAVEPOINT
- JOIN, 서브쿼리, GROUP BY/HAVING, WINDOW 함수
- 빈출 코드: SELECT문 작성, JOIN, GROUP BY 작성, 정규화 단계 식별
- 빈출 단답: "트랜잭션 ACID 4요소", "개체 무결성"

## 11. 프로그래밍언어 ⭐⭐

- C: 포인터, 배열, 구조체, malloc/free, 비트연산
- Java: 클래스/객체, 상속/오버라이딩, 인터페이스, 예외, 컬렉션
- Python: 슬라이싱, 딕셔너리, 리스트 컴프리헨션, 람다, map/filter
- 빈출 코드: C 포인터 추적, Java 다형성 결과, Python 슬라이싱 결과, 코드 작성

## 12. OS-네트워크-보안-신기술 ⭐

### OS
- 프로세스/스레드, PCB, 컨텍스트 스위칭
- 스케줄링: FCFS, SJF, SRT, HRN, RR, Priority
- 임계구역, 세마포어, 모니터
- 교착상태 4조건, 처리(예방/회피/탐지/회복), 은행원 알고리즘
- 페이지 교체: FIFO/LRU/LFU/Optimal/NUR
- 디스크 스케줄링: FCFS/SSTF/SCAN/C-SCAN/LOOK

### 네트워크
- OSI 7계층, TCP/IP 4계층
- TCP vs UDP, 3-way handshake
- IP 주소 클래스, 서브넷마스크, IPv6
- HTTP 메서드/상태코드, DNS, DHCP, ICMP, ARP
- 라우팅: RIP/OSPF/BGP, 정적/동적

### 보안
- CIA 3요소
- 인증 4요소(지식/소유/존재/행동)
- 접근통제: DAC/MAC/RBAC
- 대칭키: DES/3DES/AES/SEED/ARIA
- 비대칭키: RSA/ECC/ElGamal
- 해시: MD5/SHA/HAS-160
- 보안 위협: SQL Injection, XSS, CSRF, DDoS, APT, 랜섬웨어, 제로데이
- IDS/IPS, 방화벽 종류, VPN
- 무선 보안: WEP/WPA/WPA2/WPA3

### 신기술
- 클라우드: IaaS/PaaS/SaaS/FaaS
- MSA, Docker, Kubernetes
- DevOps, CI/CD
- 블록체인 합의(PoW/PoS/PoA/PBFT)
- 빅데이터 5V, NoSQL 4종(K-V/Doc/Column/Graph)
- Hadoop, Spark
- IoT(MQTT, CoAP), 5G(eMBB/URLLC/mMTC)
- SDN, NFV, MEC, 디지털트윈
- 양자컴퓨터, 양자내성암호
- 메타버스, 제로트러스트, MLOps

## Sources

- 본 폴더 자매 자료: `../필기/subjects-overview.md`, `../필기/key-concepts.md`
- [정보처리기사 출제기준 - Q-net](https://www.q-net.or.kr/cst006.do?id=cst00601&code=1202&gSite=Q)
