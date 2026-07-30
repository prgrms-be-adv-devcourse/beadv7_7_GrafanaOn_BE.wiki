저희는 모범 사례를 그대로 따르기보다, 주어진 인프라 제약 안에서 **비용 효율성 · 무중단 배포 · 확장성**을 확보하는 방향으로 서버 아키텍처를 설계했습니다.


<img width="1073" height="498" alt="Server Architecture" src="https://github.com/user-attachments/assets/845d9805-376f-4a3f-be67-73f91b74d6f6" />

##

#### 1. 단일 EC2(t3.large) 내 Docker 컨테이너화
- **Why?**
  - 비용 절감: ALB, RDS, 별도 CI/CD 서버까지 분리하면 초기 비용·관리 부담이 큼
  - 격리성 확보: Gateway, Spring Boot(Blue/Green), PostgreSQL, Self-hosted Runner를 컨테이너 단위로 분리해 충돌 방지

#### 2. Spring Cloud Gateway 기반 L7 라우팅 & 무중단 전환
- **Why?**
  - 비용 대체: ALB 대신 SCG로 reverse proxy 역할 수행
  - 무중단 배포: Green 버전 Health Check 통과 시 트래픽을 8080(Blue) → 8081(Green)로 즉시 전환
  - 보안 일원화: SSL/TLS 종단을 Gateway 한 곳에서 처리

#### 3. AWS S3 기반 미디어 분리
- **Why?**
  - Stateless 유지: 정적 파일을 EC2에 저장하면 재배포 시 유실 위험, 스토리지도 낭비
  - 확장 대응: 파일을 S3로 분리해 EC2 scale-out에도 영향 없음

#### 4. GitHub Actions Self-hosted Runner
- **Why?**
  - 보안: Cloud Runner는 외부에서 EC2로 SSH/Docker API를 열어야 해 위험
  - 속도: EC2 내부에서 직접 실행해 이미지 전송 지연 최소화

#### 5. 배포 자동화 CI/CD (Blue/Green)
- **Why?**
  1. Push/PR 시 자동 빌드·테스트
  2. Green 컨테이너 기동
  3. Health Check로 정상 동작 검증
  4. 검증 통과 시에만 트래픽 스위칭
  5. Blue 안전하게 종료/롤백


##
### 트레이드오프 및 겪었던 어려움
- **단일 EC2 구성**
  - 리소스 제한: Gateway, Blue/Green 두 버전, DB, Runner가 한 서버 자원을 나눠 써서 성능 여유가 크지 않음
  - 장애 지점 집중: 서버 하나에 이슈가 생기면 전체 서비스에 영향
- **ALB 미사용 (SCG 직접 구현)**
  - ALB가 기본 제공하는 라우팅·헬스체크·트래픽 전환 로직을 애플리케이션(Gateway) 레벨에서 직접 구현해야 해서 초기 구현 난이도가 높았음
  - 장애 시 자동 복구를 Gateway 설정으로 직접 다뤄야 함
- **S3 분리**
  - 파일 업로드/조회마다 네트워크 호출이 추가돼 로컬 디스크 대비 약간의 지연 발생
- **Self-hosted Runner**
  - CI/CD 빌드가 운영 서버 리소스를 함께 사용해, 배포 시점에 운영 트래픽과 자원 경합 가능성 있음
  - Runner 자체 장애 시 별도 복구 조치가 필요
- **Blue/Green 파이프라인**
  - 배포 순간에는 두 버전이 동시에 떠 있어야 해서, 단일 EC2 자원 제약과 맞물려 메모리·CPU 여유를 세심하게 관리해야 했음