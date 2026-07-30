### Git Branch Strategy (git-flow)

팀 협업 효율과 안정적인 코드 관리를 위해 Git-flow를 참고한 Feature Branch 전략을 사용했습니다.

#### Branch 구조
- **main**
  - 운영 및 배포 기준 브랜치
  - 항상 배포 가능한 안정적인 상태 유지
- **develop**
  - 기능 개발이 통합되는 브랜치
  - 여러 feature 브랜치가 merge되는 기준
- **feature/\***
  - 기능 단위 개발 브랜치
  - 담당자가 독립적으로 개발 후 PR을 통해 develop에 반영
  - 예: `feature/#9-order_domain_entity`, `feature/#36-offer_accepted_event`

<br>

#### Branch Flow
1. **Develop 기준 Feature Branch 생성**
   - `develop` → `feature/#기능명` 형태로 분기
   - 기능별로 브랜치를 분리해 서로의 작업에 영향 없도록 관리
2. **기능 개발 완료 후 PR 생성**
   - 바로 merge하지 않고 Pull Request로 전환
   - 구현 여부뿐 아니라 도메인 설계 방향, 코드 구조, 예외 처리 방식까지 함께 검토
3. **Code Review 및 승인 후 Merge**
   - 모든 PR은 팀원 리뷰·승인 완료 후 merge
   - 개선 필요한 부분은 Comment로 논의
   - 설계 의도와 트레이드오프까지 공유해 팀 전체가 검증하는 개발 문화 지향
4. **Rebase Merge 전략 적용**
   - feature 브랜치 커밋을 develop 위로 재배치, 불필요한 Merge Commit 방지
   - 커밋 히스토리를 선형으로 유지
     - 어떤 변경이 어떤 기능에서 발생했는지 추적 용이
     - 장애 발생 시 변경 지점 파악·원인 분석 용이
5. **배포**
   - 검증 완료된 develop 기준으로 배포
   - `develop → Build & Test → Deploy` 흐름을 CI/CD로 자동화

<br>

#### 운영 방향
- PR은 단순 병합 과정이 아니라, 구현 방식과 설계 의도를 공유하고 팀의 코드 품질 기준을 맞추는 과정으로 활용

##

### Commit Convention

#### 커밋 제목 형식
```
<type>(<domain>): #<issue> <내용>
```

#### type 종류
- `feat` : 새로운 기능 추가
- `fix` : 버그 수정
- `docs` : 문서 변경
- `style` : 코드 스타일 변경 (포매팅, 세미콜론 등)
- `refactor` : 코드 리팩토링
- `test` : 테스트 코드 추가/수정
- `chore` : 빌드 프로세스, 도구 설정 등 기타 작업

예)
```
feat(product): #12 상품 조회 로직 구현
fix(order): #24 오퍼 상태 변경 로직 수정
refactor(financial): #36 결제 흐름 구조 개선
```

#### 원칙
- 커밋은 하나의 목적을 가지는 작은 단위로 분리
- 작업 내용을 명확히 표현해 코드 리뷰와 변경 이력 추적을 쉽게 유지

##

### Code Convention

- 기본 코딩 컨벤션은 **구글 스타일 자바 컨벤션 문서** 기준을 따름
- 변수명·메서드명·클래스명·상수명은 팀 네이밍 컨벤션을 따름
- TODO 등 디버그용 주석 및 임시 코드는 커밋 전 제거
- 인덴트는 최대 2~3단계 권장, 그 이상은 메서드 분리 또는 Early Return 고려
- 인자값 3개 이상일 경우 줄바꿈 고려
- 하나의 메서드는 하나의 책임만 갖도록 작성 (결합도·응집도 고려)
- PR 전 코드 분석 도구로 스타일 점검 후 제출