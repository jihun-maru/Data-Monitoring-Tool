# PLAN.md — 데이터 영속성 POC 구현 계획

## 목표

JSON 파일 기반 Repository 패턴을 도입하여 데이터 저장·불러오기 구조를 구현하고,
Sample / Order / ProductionLine 전체 CRUD를 완성한다.
프로세스 재시작 후에도 데이터가 유지됨을 검증한다.

---

## 완료된 베이스라인 (1차 POC)

MVC 스켈레톤 코드 구현 완료. 아래 Phase들은 이미 통과 상태이며 수정 대상이 아니다.

| Phase | 상태 | 내용 |
|-------|------|------|
| Phase 1 | ✅ 완료 | 패키지 뼈대 (model / controller / view / tests / main.py) |
| Phase 2 | ✅ 완료 | Model 레이어 (Sample, Order, OrderStatus, ProductionLine) |
| Phase 3 | ✅ 완료 | Controller 레이어 (5개 Controller, 비즈니스 로직 포함) |
| Phase 4 | ✅ 완료 | View 레이어 (6개 View, 역할 분리 준수) |
| Phase 5 | ✅ 완료 | main.py 진입점 조립 |
| Phase 6 | ✅ 완료 | 전체 E2E 통합 테스트 6개 시나리오 통과 |

---

## 신규 구현 Phase (2차 POC — 데이터 영속성)

### Phase 7. `persistence/` 패키지 뼈대 + BaseRepository

#### 생성 파일

```
persistence/
├── __init__.py
└── base_repository.py
```

#### BaseRepository 인터페이스

```python
from abc import ABC, abstractmethod
from pathlib import Path

class BaseRepository(ABC):
    def __init__(self, file_path: str): ...   # data/ 경로 주입

    @abstractmethod
    def save_all(self, entities: list) -> None: ...   # 전체 덮어쓰기

    @abstractmethod
    def load_all(self) -> list: ...                   # 파일에서 전체 로드

    def _read_json(self) -> list: ...                 # 파일 없으면 [] 반환
    def _write_json(self, data: list) -> None: ...    # 파일 생성 포함
```

- `data/` 디렉토리가 없으면 자동 생성
- 파일이 없으면 빈 리스트/딕셔너리로 초기화

#### 검증

```bash
python -c "from persistence.base_repository import BaseRepository; print('OK')"
```

---

### Phase 8. 구체 Repository 3종 구현

#### 8-1. `persistence/sample_repository.py` — SampleRepository

```python
class SampleRepository(BaseRepository):
    def save_all(self, samples: list[Sample]) -> None: ...
    def load_all(self) -> list[Sample]: ...
    def find_by_id(self, sample_id: str) -> Optional[Sample]: ...
    def save(self, sample: Sample) -> None: ...      # upsert (신규/업데이트)
    def delete(self, sample_id: str) -> None: ...
```

직렬화: `Sample` → `dict` (5개 필드 그대로)
역직렬화: `dict` → `Sample` (생성자 호출)

#### 8-2. `persistence/order_repository.py` — OrderRepository

```python
class OrderRepository(BaseRepository):
    def save_all(self, orders: list[Order]) -> None: ...
    def load_all(self) -> list[Order]: ...
    def find_by_id(self, order_id: str) -> Optional[Order]: ...
    def save(self, order: Order) -> None: ...        # upsert
    def delete(self, order_id: str) -> None: ...
    def find_by_status(self, status: OrderStatus) -> list[Order]: ...
```

직렬화: `status` 필드는 `OrderStatus.value` (문자열) 로 저장
역직렬화: 문자열 → `OrderStatus[value]` 로 복원

#### 8-3. `persistence/production_repository.py` — ProductionRepository

```python
class ProductionRepository(BaseRepository):
    def save_state(self, production_line: ProductionLine) -> None: ...
    def load_state(self) -> Optional[dict]: ...      # raw dict 반환
    # save_all / load_all은 production.json 단일 객체 대응으로 재정의
```

- `production.json` 구조: `{"current_job": {...} | null, "queue": [...]}`
- `ProductionJob`은 `order_id`, `sample_id`, `actual_qty`, `total_time`, `produced_qty` 직렬화

#### 검증

```bash
python -c "
from persistence.sample_repository import SampleRepository
from persistence.order_repository import OrderRepository
from persistence.production_repository import ProductionRepository
print('imports OK')
"
```

---

### Phase 9. Controller → Repository 연동

기존 Controller는 인메모리 `dict` / `list`를 사용했다.
Repository를 주입받아 조회·변경 시 JSON에 즉시 반영하도록 수정한다.

#### 수정 대상

| Controller | 변경 내용 |
|------------|----------|
| `SampleController` | `samples: dict` → `SampleRepository` 주입, 모든 읽기/쓰기를 repository 경유 |
| `OrderController` | `orders: list` → `OrderRepository` 주입, 상태 변경 후 `save()` 호출 |
| `MonitoringController` | `OrderRepository`, `SampleRepository` 주입으로 데이터 조회 |
| `ShippingController` | `OrderRepository` 주입 |
| `ProductionController` | `ProductionRepository` 주입, `advance_production()` 후 `save_state()` 호출 |

#### main.py 수정

```python
# 기존: 인메모리 초기화
samples = {}
orders = []

# 변경: Repository 초기화 + 기존 데이터 로드
sample_repo = SampleRepository("data/samples.json")
order_repo = OrderRepository("data/orders.json")
production_repo = ProductionRepository("data/production.json")

# Controller에 Repository 주입
sample_ctrl = SampleController(sample_repo)
order_ctrl = OrderController(order_repo, sample_repo, production_line, production_repo)
# ...
```

#### 검증

```bash
python -c "import main"
python tests/test_integration.py
```

기존 통합 테스트 6개 시나리오가 Repository 연동 후에도 동일하게 통과해야 한다.

---

### Phase 10. 영속성 전용 테스트 작성 (`test_persistence.py`)

> **사전 조건:** `tests/test_persistence.py` 파일은 Phase 10 agent가 구현한다.
> Phase 7~9 검증 스크립트(`test_phase7.py`, `test_phase8.py`, `test_phase9.py`)는
> 각 Phase agent 실행 전에 이미 존재하며, agent가 구현 완료 후 해당 스크립트로 검증한다.

#### 파일: `tests/test_persistence.py`

##### 테스트 시나리오

| 번호 | 시나리오 | 검증 내용 |
|------|----------|----------|
| P-1 | Sample CRUD | 생성→조회→재고수정→삭제, 파일에 반영 확인 |
| P-2 | Order CRUD | 생성→상태변경→조회→삭제, status 직렬화 확인 |
| P-3 | ProductionLine 저장/복원 | enqueue 후 save → 새 인스턴스로 load → 동일 상태 확인 |
| P-4 | 재시작 시뮬레이션 | Repository A로 데이터 저장 → Repository B(같은 파일) 로드 → 동일성 검증 |
| P-5 | 빈 파일 초기화 | 파일 미존재 시 빈 상태로 정상 초기화 확인 |
| P-6 | upsert 동작 | 동일 ID로 두 번 save 시 중복 없이 최신값으로 유지 |

##### 테스트 격리

- 각 테스트는 임시 디렉토리(`tempfile.mkdtemp()`)에 JSON 파일을 생성하고 종료 후 삭제
- `data/` 실제 파일을 오염시키지 않는다

#### 검증 명령

```bash
python tests/test_persistence.py
```

---

### Phase 11. 최종 통합 검증

모든 Phase(7~10)가 완료된 후 전체 시스템이 정상 동작하는지 검증한다.
`tests/test_final.py` 는 이미 작성되어 있으며 아래 두 단계를 수행한다.

#### 단계 1 — 전체 Phase 테스트 순차 실행

`test_final.py` 내부에서 아래 스크립트들을 subprocess로 순차 실행하고 결과를 집계한다.

| 순서 | 스크립트 | 검증 대상 |
|------|----------|----------|
| 1 | `tests/test_phase1.py` | 패키지 뼈대 구조 |
| 2 | `tests/test_phase2.py` | Model 레이어 |
| 3 | `tests/test_phase3.py` | Controller 레이어 (리팩터링 후) |
| 4 | `tests/test_phase4.py` | View 레이어 |
| 5 | `tests/test_phase7.py` | BaseRepository |
| 6 | `tests/test_phase8.py` | 구체 Repository 3종 |
| 7 | `tests/test_phase9.py` | Controller Repository 연동 |
| 8 | `tests/test_integration.py` | E2E 6개 시나리오 |
| 9 | `tests/test_persistence.py` | 영속성 CRUD 시나리오 |

#### 단계 2 — 전체 영속성 E2E (재시작 시나리오)

실제 "프로세스 재시작"을 시뮬레이션하는 2-세션 시나리오:

| 세션 | 수행 내용 |
|------|----------|
| 세션 1 | 시료 2개 등록, 재고 충분 주문 승인(CONFIRMED), 재고 부족 주문 승인(PRODUCING) |
| 세션 2 | 동일 JSON 파일로 새 Repository/Controller 인스턴스 생성 (재시작), ProductionLine 상태 복원, 출고 처리, 생산 완료 |

#### 검증 항목

| 항목 | 검증 내용 |
|------|----------|
| 전체 스크립트 | 9개 Phase 스크립트 모두 exit 0 |
| 세션 1 | 시료 2개, CONFIRMED 1건, PRODUCING 1건 생성 |
| 세션 2: 데이터 유지 | 재시작 후 시료 2개 / CONFIRMED 1건 / PRODUCING 1건 유지 |
| 세션 2: ProductionLine 복원 | current_job 복원 확인 |
| 세션 2: 출고 | CONFIRMED 주문 RELEASE 전환 |
| 세션 2: 생산 완료 | advance_production() 후 CONFIRMED 전환, 재고 반영 |
| 파일 구조 | 39개 필수 파일 모두 존재 |

#### 실행 명령

```bash
python tests/test_final.py
```

또는 단계별 순차 실행:

```bash
python tests/test_phase1.py && \
python tests/test_phase2.py && \
python tests/test_phase3.py && \
python tests/test_phase4.py && \
python tests/test_phase7.py && \
python tests/test_phase8.py && \
python tests/test_phase9.py && \
python tests/test_integration.py && \
python tests/test_persistence.py && \
python tests/test_final.py
```

#### 기대 출력

```
==================================================
최종 통합 검증 — 전체 Phase E2E
==================================================

[단계 1] Phase별 테스트 스크립트 순차 실행
--------------------------------------------------
[PASS] Phase 1: 패키지 뼈대 구조 (tests/test_phase1.py)
[PASS] Phase 2: Model 레이어 (tests/test_phase2.py)
...
[PASS] Phase 10: 영속성 CRUD 시나리오 (tests/test_persistence.py)

[단계 2] 전체 영속성 E2E 시나리오
--------------------------------------------------
[PASS] 세션 1: 시료 2개 등록 + 주문 2건 처리 완료
[PASS] 세션 2: 시료 2개 유지 (재시작 후)
[PASS] 세션 2: CONFIRMED 주문 1건 유지
[PASS] 세션 2: PRODUCING 주문 1건 유지
[PASS] 세션 2: ProductionLine 상태 복원 (current_job)
[PASS] 세션 2: 재시작 후 출고 처리 정상
[PASS] 세션 2: 재시작 후 advance_production() 성공
[PASS] 세션 2: 생산 완료 → CONFIRMED
[PASS] 세션 2: 생산 완료 후 S002 재고 증가

[단계 3] 패키지 구조 최종 확인
--------------------------------------------------
[PASS] 파일 존재: persistence/__init__.py
...
==================================================
✓ 최종 통합 검증 완료 — 모든 항목 통과
  전체 영속성 POC 구현 완성
```

---

## 의존성 흐름 (갱신)

```
main.py
  └─► Controller (유스케이스 조율)
        ├─► Model (상태 변경)
        ├─► Repository (영속화) ──► data/*.json
        └─► View (입출력)
```

Repository는 Controller에서만 호출한다. View와 Model은 Repository를 직접 참조하지 않는다.

---

## 체크리스트

### Phase 7 — BaseRepository
- [ ] `persistence/__init__.py`
- [ ] `persistence/base_repository.py` — `_read_json`, `_write_json`, 추상 메서드

### Phase 8 — 구체 Repository
- [ ] `persistence/sample_repository.py` — CRUD + 직렬화
- [ ] `persistence/order_repository.py` — CRUD + status 직렬화
- [ ] `persistence/production_repository.py` — save_state / load_state

### Phase 9 — Controller 연동
- [ ] `SampleController` Repository 주입으로 리팩터링
- [ ] `OrderController` Repository 주입으로 리팩터링
- [ ] `MonitoringController` Repository 주입으로 리팩터링
- [ ] `ShippingController` Repository 주입으로 리팩터링
- [ ] `ProductionController` Repository 주입으로 리팩터링
- [ ] `main.py` Repository 초기화 + 의존성 주입

### Phase 10 — 테스트 (`test_persistence.py`)
- [ ] `tests/test_persistence.py` — 시나리오 P-1 ~ P-6 작성 및 통과
- [ ] `python tests/test_integration.py` 재통과 (기존 시나리오 회귀 없음)
- [ ] `python tests/test_persistence.py` 전체 통과

### Phase 11 — 최종 통합 검증 (`test_final.py`)
- [ ] `python tests/test_final.py` 전체 통과
  - [ ] 단계 1: Phase 1~4, 7~10 스크립트 9개 모두 exit 0
  - [ ] 단계 2: 세션 1(데이터 생성) + 세션 2(재시작 후 복원·조작) E2E 통과
  - [ ] 단계 3: 필수 파일 구조 전체 확인

### 사전 작성 테스트 파일 (각 Phase agent 실행 전 존재)
- [x] `tests/test_phase7.py` — Phase 7 agent 검증용 (이미 작성)
- [x] `tests/test_phase8.py` — Phase 8 agent 검증용 (이미 작성)
- [x] `tests/test_phase9.py` — Phase 9 agent 검증용 (이미 작성)
- [x] `tests/test_final.py`  — Phase 11 최종 검증용 (이미 작성)

### 최종 확인
- [ ] `data/*.json` `.gitignore` 추가 (완료)
- [ ] 전체 순차 실행 통과:
  ```bash
  python tests/test_phase1.py && python tests/test_phase2.py && \
  python tests/test_phase3.py && python tests/test_phase4.py && \
  python tests/test_phase7.py && python tests/test_phase8.py && \
  python tests/test_phase9.py && python tests/test_integration.py && \
  python tests/test_persistence.py && python tests/test_final.py
  ```
