### Entity Relationship Diagram

<img width="1467" height="1579" alt="Entity Relationship Diagram 1" src="https://github.com/user-attachments/assets/4dec0c97-a158-4125-a47c-be94d7d34803" />


<img width="2268" height="999" alt="Entity Relationship Diagram 2" src="https://github.com/user-attachments/assets/b717f4e0-e189-4fa6-8597-7ed51dd3a8dc" />

### ERD 설계 의도 및 핵심 전략
- DDD 애그리거트(Aggregate) 개념 반영 → 도메인 간 결합도 최소화, 서비스 확장성·독립성 극대화

#### 1. ID 참조 기반 디커플링
- **설계 의도**
  - FK 제약조건 강하게 걸면 도메인 간 결합도 상승
  - MSA 전환, 도메인 로직 변경 시 여파가 시스템 전체로 확산
- **적용 내용**
  - `member`, `product`, `cart`, `payment`, `wallet`, `settlement` 등 핵심 테이블 → 직접 FK 대신 ID 기반 간접 참조
  - `cartitem` → `product_id` 참조
  - `payment` → `wallet_id`, `purchase_id`, `offer_id` 참조
- **기대 효과**
  - DB 레벨 의존성 제거 → 애그리거트별 비즈니스 로직에 집중 가능
  - 도메인(회원·결제·정산 등) 분리 시 스키마 수정 최소화

#### 2. 애그리거트 경계의 물리적 분리
- **설계 의도**
  - 같은 애그리거트 내부 → 1:N 강결합
  - 다른 애그리거트 간 → ID 참조로 분리
- **적용 내용**
  - 상품: `product` – `product_image` – `story` → 단일 애그리거트로 강결합
  - 장바구니: `cart` – `cartitem` → 생명주기 공유, 단일 애그리거트
  - 결제/예치금/정산: `payment`, `pg_payment`, `wallet`, `wallet_log`, `settlement` → 도메인별 분리 + ID 참조

#### 3. 스냅샷(Snapshot) 패턴으로 불변성 확보
- **설계 의도**
  - `product`, `offer` 정보는 판매자에 의해 언제든 변경 가능
  - 정산·결제·주문 내역은 원천 데이터 변경에 영향받지 않아야 함
- **적용 내용**
  - `offer_snapshot` 테이블에 `price_snapshot`, `model_number_snapshot` 별도 보관 → 결제/정산 시점 유효성 유지
  - `purchase`, `offer`에 스냅샷 데이터(상품명, 가격 등) 직접 포함 → N+1 조회 방지, 데이터 불일치 방지

#### 4. 금융·트랜잭션 도메인의 무결성 및 추적성
- **설계 의도**
  - 잔액(`balance`)만 관리 시 오작동·누락 발생 → 원인 추적 불가
  - 잔액 테이블과 변동 이력(Log) 테이블 분리 필요
- **적용 내용**
  - `wallet` → 현재 잔액만 보관
  - `wallet_log` → 모든 입출금 트랜잭션 기록
  - `settlement_policy` / `CopyOfsettlement_policy` → 정책 변경 이력이 기존 정산 내역에 영향 없는 불변 구조

##

### Domain Model Diagram (JPA Entity)

JPA Entity 간 연관관계를 기반으로 주요 도메인 모델의 구조를 표현했습니다.

각 Aggregate 내부의 구성 요소와 Aggregate 간 참조 방식을 확인할 수 있습니다.

<img width="1110" height="510" alt="Domain Model Diagram" src="https://github.com/user-attachments/assets/7c58a1f4-0f12-4338-8e0d-f0efd6abdb44" />
