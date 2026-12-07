## [2026-12-07] LangSmith(추적·평가), FastAPI 시작

### 오늘 배운 핵심 개념 (What I Learned)
#### LangSmith
- LLM 애플리케이션과 AI 에이전트를 **추적, 디버깅, 평가, 모니터링**하는 전용 플랫폼이다.
- 프로그램이 요청을 처리하는 동안 **중간 단계의 입력과 출력**을 화면에서 펼쳐 볼 수 있다.
    - 최종 답이 틀렸을 때, 어느 단계에서 잘못된 값이 만들어졌는지 찾을 수 있다.
- 준비: `.env`에 `LANGSMITH_API_KEY` 등 환경변수를 추가한다.

#### Trace와 Run
| 용어 | 뜻 | 예시 |
|---|---|---|
| Run | 기록된 실행 **하나하나** (함수 한 번, 모델 호출 한 번, 노드 한 번) | `search_destination("비")` 실행 |
| Trace | 요청 하나의 **전체 기록**. Run들이 부모-자식 트리로 묶인 것 | `plan_trip` 안에 `search_destination`이 들어 있는 전체 |

```text
Trace: plan_trip("비")                ← 부모 Run
  └─ search_destination("비") → "서울책보고"   ← 자식 Run
  → "오늘은 서울책보고에 가보세요."
```

#### @traceable
- 함수가 실행될 때 **들어온 입력값과 나간 출력값을 기록**하게 하는 데코레이터이다.
- `@traceable` 함수 안에서 다른 `@traceable` 함수를 부르면 자식 Run으로 기록된다.
- LangChain 모델 호출, LangGraph 그래프는 `@traceable`을 붙이지 않아도 자동으로 노드별 Run이 기록된다. (04b: executor, validator 노드가 각각 Run으로 보임)
    - `invoke(inputs, config={"run_name": "lesson-budget-graph"})`: Trace에 보일 이름을 정한다.

#### tracing_context
- **이 `with` 블록 안에서만** 추적을 켜거나 끄는 설정이다.
    - `tracing_context(enabled=False)`: 블록 안 실행을 기록하지 않음 (로컬 확인용, 비용·전송 없음)
    - `tracing_context(enabled=True, client=client, project_name=project)`: 어느 계정(client)의 어느 프로젝트에 기록할지 정해서 전송
- `client.flush()`: 프로그램이 끝나기 전에 **전송 대기 중인 기록을 다 보낼 때까지 기다린다.** 안 하면 바로 종료돼서 기록이 일부 안 올라갈 수 있다.
    - LangGraph 쪽은 `wait_for_all_tracers()`가 같은 역할

#### 검증 실패 vs 실행 예외 (03, 04a)
| | 검증 실패 | 실행 예외 |
|---|---|---|
| 프로그램 | 끝까지 실행됨 | 중간에 **멈춤** (에러) |
| 결과 | `validation.passed = False`, 실패 이유 있음 | Draft·Validation 자체가 없음 |
| 예시 | baseline: 장소 검색을 건너뛰어 후보가 비어 있음 | runtime_error: 초안 작성 전에 ValueError |
| Trace에서 | 각 Run의 입력·출력을 보며 어디서 빈 값이 생겼는지 추적 | 에러가 난 Run이 표시됨 |

- 04a fixed: 장소 검색 단계를 추가해서 후보 목록이 채워지고 검증을 통과했다.
- 결과만 보면 "실패"로 똑같아 보여도, Trace를 보면 **어느 단계의 출력이 비어 있는지** 바로 보인다.

#### Dataset과 Experiment (05, 06)
- Dataset: 평가용 **입력 + 기대 결과**를 모아 LangSmith에 저장한 것 (이번엔 3가지 사례)
- Experiment: 특정 버전의 코드로 Dataset 전체를 실행하고 채점한 **기록 한 번**
- `client.evaluate(target, data=, evaluators=[...], experiment_prefix=, metadata=)`
    - `target`: 평가할 코드 (baseline_target = 수정 전, fixed_target = 수정 후)
    - `evaluators`: 실제 결과와 기대 결과를 비교해 점수를 주는 채점 함수
    - `workflow_evaluator(outputs, reference_outputs)`: PASS/FAIL뿐 아니라 **실패 이유가 기대와 같은지**도 본다. (예산 부족으로 거절한 것 ≠ Task를 빠뜨려 실패한 것)
- **같은 Dataset**으로 baseline과 fixed를 각각 평가하고, LangSmith 화면에서 사례별 점수를 나란히 비교한다.
    - 07 Advanced RAG에서 검색 방법 3개를 같은 질문 8개로 비교했던 것과 같은 원리

#### 추적 → 평가 → 개선 반복
1. 서비스 운영 → LangSmith에 질문·답변(Trace) 기록
2. 평가(코드 채점 또는 LLM-as-a-judge) → 점수를 feedback으로 저장
3. 오답을 유형별로 묶기 (검색 실패? 프롬프트 모호? 특정 주제?)
4. 원인에 맞게 프롬프트·RAG 설정·코드 수정 (Claude Code 같은 도구로 자동화 가능)
5. **고정된 평가 Dataset으로 재평가** → 점수가 오르면 반영, 떨어지면 폐기
6. 1로 돌아가 반복

- 이건 모델을 다시 학습시키는 게 아니라, **모델을 둘러싼 프롬프트·검색·코드를 개선**하는 것이다.
- 자동화하더라도 5번의 "고정된 Dataset으로 비교" 단계와 사람의 최종 확인은 남겨야 한다. 안 그러면 특정 사례만 맞히고 다른 사례는 망가지는 수정이 반영될 수 있다.

#### FastAPI
- Python으로 REST API 서버를 만드는 웹 프레임워크. Spring의 `@RestController` 역할이다.
- 설치: `pip install fastapi uvicorn`
- `uvicorn`: FastAPI 앱을 실제로 띄워 주는 **HTTP 서버**이다. (Spring Boot의 내장 Tomcat 같은 역할)
    - `python -m uvicorn 12_fastapi.01_fastapi_start.main:app --reload`
    - `모듈경로:app` → 그 파일 안의 `app` 객체를 실행
    - `--reload`: 코드를 저장하면 서버가 자동으로 재시작 (개발용)
- `http://localhost:8000/docs`: 자동 생성되는 API 문서. Spring에서 쓰던 **Swagger**처럼 바로 요청을 테스트할 수 있다.
- 파이썬 **딕셔너리를 반환하면 FastAPI가 JSON 응답으로** 바꿔 준다.

| Spring | FastAPI |
|---|---|
| `@GetMapping("/hello/{name}")` | `@app.get("/hello/{name}")` |
| `@PathVariable String name` | 함수 인자 `name: str` (URL의 `{name}`과 이름이 같으면 경로 값) |
| `@RequestParam(defaultValue="0") int skip` | 함수 인자 `skip: int = 0` (경로에 없으면 쿼리 파라미터) |
| `@Min(1)`, `@Max(10)` (Bean Validation) | `Path(ge=1)`, `Query(ge=1, le=10)` |
| DTO 클래스 + `ResponseEntity<List<ItemDto>>` | Pydantic `BaseModel` + `response_model=list[ItemResponse]` |

- 검사 옵션 (Pydantic `Field`에서 본 것과 같다)
    - `ge`: 이상(≥, greater or equal), `gt`: 초과(>, greater than)
    - `le`: 이하(≤, less or equal), `lt`: 미만(<, less than)
- `Annotated[int, Path(ge=1)]`: "타입은 int이고, 경로 값이며 1 이상이어야 한다"는 꼬리표를 붙이는 문법. (08 Reducer의 `Annotated[list, operator.add]`와 같은 문법)
- 타입을 적어 두면 FastAPI가 **자동으로 변환하고 검사**한다. `/items/abc`나 `/items/0`을 요청하면 함수가 실행되기 전에 422 에러를 돌려준다.
- `category: str | None = None`: 선택 파라미터. 안 보내면 None.
- `filtered[skip : skip + limit]`: 슬라이싱으로 페이지네이션을 구현한다.


### 코드 예시 (Code)
```python
# 1) LangSmith: @traceable + tracing_context
from langsmith import Client, traceable, tracing_context

@traceable
def search_destination(weather: str) -> str:
    return "서울책보고" if weather == "비" else "석촌호수"

@traceable
def plan_trip(weather: str) -> str:
    place = search_destination(weather)        # 자식 Run으로 기록됨
    return f"오늘은 {place}에 가보세요."

client = Client(api_key=api_key)
with tracing_context(enabled=True, client=client, project_name="travel-workflow-내별칭"):
    print(plan_trip("비"))
client.flush()                                 # 전송이 끝날 때까지 기다림


# 2) 같은 Dataset으로 수정 전/후 비교
client.evaluate(
    fixed_target,                              # 평가할 코드
    data=lesson_dataset_name(),                # 입력 + 기대 결과
    evaluators=[workflow_evaluator],           # 채점 함수
    experiment_prefix="workflow-fixed",
    metadata={"version": "fixed"},
)


# 3) FastAPI
from typing import Annotated
from fastapi import FastAPI, Path, Query
from pydantic import BaseModel

app = FastAPI(title="Request Parameters")

class ItemResponse(BaseModel):
    id: int
    name: str
    category: str

@app.get("/items/{item_id}")
def read_item(item_id: Annotated[int, Path(ge=1)]):          # 경로 값, 1 이상
    return {"item_id": item_id}                               # dict → JSON

@app.get("/items", response_model=list[ItemResponse])
def list_items(
    skip: Annotated[int, Query(ge=0)] = 0,                    # ?skip=0
    limit: Annotated[int, Query(ge=1, le=10)] = 3,            # ?limit=3 (1~10)
    category: str | None = None,                              # ?category=python (선택)
):
    filtered = [item for item in ITEMS if category is None or item.category == category]
    return filtered[skip : skip + limit]
```

### 문제 해결 및 에러 (Troubleshooting / 헷갈린 점)
- **`tracing_context`가 뭔지 헷갈림** → `with` 블록 범위 안에서만 추적을 켜고 끄는 스위치. 어디(client, project)로 보낼지도 여기서 정한다.
- **실행했는데 LangSmith에 기록이 안 보일 때**: 환경변수(API 키) 확인, `enabled=True`인지 확인, 프로그램 끝나기 전에 `client.flush()`를 했는지 확인
- 수업 코드는 `--run`을 붙여야만 실제로 LangSmith에 전송한다. 붙이지 않으면 로컬에서만 실행된다.
    - `argparse`의 `action="store_true"`: 옵션을 붙이면 True, 생략하면 False
- uvicorn 실행 명령의 경로는 **파일 경로(/)가 아니라 모듈 경로(.)** 로 쓴다. `12_fastapi/01_fastapi_start/main.py` → `12_fastapi.01_fastapi_start.main:app`
- FastAPI 파라미터 구분: 경로 `{}`에 같은 이름이 있으면 Path, 없으면 Query, Pydantic 모델 타입이면 Body(JSON)


### 내일 공부할 내용 (Next)
- FastAPI 이어서: 요청 Body(POST), 에러 처리
- 배운 Agent를 FastAPI 엔드포인트로 감싸서 Spring과 연결해 보기
