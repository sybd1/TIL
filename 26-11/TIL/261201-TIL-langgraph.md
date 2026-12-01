## [2026-12-01] Advanced RAG, LangGraph

### 오늘 배운 핵심 개념 (What I Learned)
#### Hit@2, RR@2
- Hit@2: 상위 2개 안에 정답이 있으면1, 없으면 0
- RR@2: 정답이 1위면1, 2위면 0.5, 없으면 0
    - 기호 @는 영어 전치사 'at'을 줄여 쓴 것으로, "상위 2개 지점(at rank 2)에서 측정한 Hit"이라는 뜻이다.
- MRR@2: 여러 질문의 RR 평균. 정답을 얼마나 앞쪽에 놓았는지 비교한다.
- 공정한 비교를 위해 모든 검색 방법의 최종 근거 수를 같게(TOP_K=2) 맞춘다.

#### LLM-as-a-judge (답변 평가)
- LLM에게 평가 기준과 자료를 주고 판정(score)과 이유(reason)를 받는다.
- 근거 충실성(Faithfulness): 답변이 근거에 실제로 있는 내용인가? 입력은 근거 + 답변.
- 답변 정확성(Correctness): 질문에 핵심을 빠짐없이 답했나? 입력은 질문 + 기준 답변 + 답변.
    - 근거에 있는 말만 해도 핵심(예: 환불 비율)을 빠뜨리면 충실성 1, 정확성 0이 된다.
- with_structured_output(AnswerGrade): 모델 응답을 Pydantic 객체로 바로 받는다. Literal[0, 1]로 점수를 0, 1만 허용한다.
- 심사 LLM도 틀릴 수 있으니 reason을 사람이 원문과 대조한다.

#### LangGraph 기본: State, Node, Edge
> 상태(State)를 전달하며 노드(Node)와 연결 경로(Edge)를 실행하는 라이브러리

| 용어 | 비유 | 코드 |
|---|---|---|
| State | 작업자들이 돌려 보는 공유 메모장 | `class LessonState(TypedDict)` |
| Node | 메모장을 보고 일하는 작업자 | `retrieve`, `generate` 함수 |
| Edge | 작업자 사이의 화살표(순서) | `add_edge(START, "retrieve")` |

- State: 노드들이 공유하는 작업 데이터(딕셔너리). TypedDict로 키와 타입을 선언한다.
    - TypedDict는 선언일 뿐이고, Pydantic BaseModel처럼 실행 중에 타입을 검사하지 않는다.
- Node: 현재 상태를 받아서 **바꿀 키만** dict로 반환하는 함수이다 (부분 반환).
    - 노드는 입력 딕셔너리를 직접 고치지 않는다. 반환값을 상태에 반영하는 건 그래프 실행기의 일이다.
- Edge: 노드 사이의 실행 순서. START는 시작점, END는 끝점이다.

#### 그래프 만드는 순서
1. `StateGraph(State)`: 어떤 모양의 상태를 공유할지 정하고 설계를 시작한다.
2. `add_node("이름", 함수)`: 함수를 노드로 등록한다.
3. `add_edge(A, B)`: A 다음에 B를 실행한다.
4. `compile()`: 설계도를 실행 가능한 그래프로 만든다.
5. `invoke(초기상태)`: 실행하고 최종 상태를 돌려받는다.

#### 체인 vs 그래프
- 결과는 같다. 차이는 **부분 반환을 누가 합치느냐**이다.
- 체인: 다음 단계로 반환값만 넘어가서 나머지 키(question 등)를 잃는다. 그래서 `{**state, **retrieve(state)}`로 직접 합쳐야 한다.
- 그래프: 노드가 일부 키만 반환해도 그래프가 공유 상태에 자동으로 반영한다. 그래서 question이 그대로 남아 있다.
- `{**a, **b}`: 딕셔너리를 풀어서 합친다. 같은 키가 있으면 뒤(b)의 값이 이긴다.

#### stream으로 상태 변화 보기
- `stream(초기상태, stream_mode="values")`: 노드가 끝날 때마다 **합쳐진 전체 상태**를 하나씩 보여 준다.
    - 시작 상태 → calculate_total 후 → make_message 후, 총 3번 출력된다.
- `invoke()`는 최종 상태만, `stream()`은 중간 과정까지 보여 준다.
- 노드끼리는 상태를 통해 값을 주고받는다. (calculate_total이 만든 total_price를 make_message가 읽음)
- LLM 토큰 스트리밍과는 다른 개념이다.

#### 기본 동작은 덮어쓰기
- 노드가 반환한 값은 그 키의 기존 값을 **덮어쓴다**.
- 그래서 path를 이어 붙이려면 `state["path"] + ["make_message"]`처럼 직접 기존 값을 더해서 반환해야 한다.
- 매번 이렇게 하기 번거로움 → 다음 수업의 Reducer가 "덮어쓰지 말고 합쳐라"를 정한다.


### 코드 예시 (Code)
```python
from typing import TypedDict
from langgraph.graph import START, END, StateGraph


# State: 공유 메모장의 모양
class TripState(TypedDict):
    place: str
    travelers: int
    ticket_price: int
    total_price: int
    message: str
    path: list[str]


# Node: 바꿀 키만 반환
def calculate_total(state: TripState) -> dict:
    total = state["travelers"] * state["ticket_price"]
    return {"total_price": total, "path": ["calculate_total"]}


def make_message(state: TripState) -> dict:
    message = (f"{state['place']} 여행자 {state['travelers']}명의 예상 입장료는 "
               f"{state['total_price']:,}원 입니다.")
    return {"message": message, "path": state["path"] + ["make_message"]}  # 덮어쓰기라서 직접 이어 붙임


# Edge로 순서를 정하고 compile
builder = StateGraph(TripState)
builder.add_node("calculate_total", calculate_total)
builder.add_node("make_message", make_message)
builder.add_edge(START, "calculate_total")
builder.add_edge("calculate_total", "make_message")
builder.add_edge("make_message", END)
trip_graph = builder.compile()

trip_initial = {"place": "서울스카이", "travelers": 2, "ticket_price": 31000,
                "total_price": 0, "message": "", "path": []}

# 노드 함수만 직접 호출하면 → 바꿀 것만 반환, 원본은 그대로
print(calculate_total(trip_initial))  # {'total_price': 62000, 'path': ['calculate_total']}

# stream: 노드마다 합쳐진 전체 상태 (3번 출력)
for snapshot in trip_graph.stream(trip_initial, stream_mode="values"):
    print(snapshot)

# 최종 결과
# 서울스카이 여행자 2명의 예상 입장료는 62,000원 입니다. ['calculate_total', 'make_message']


# 체인으로 같은 일을 하려면 직접 합쳐야 한다
def retrieve_chain_step(state):
    return {**state, **retrieve(state)}  # 원래 상태 + 바뀐 부분
```

### 문제 해결 및 에러 (Troubleshooting / 헷갈린 점)
- 노드가 `context`, `path`만 반환했는데 그래프 결과에 `question`이 남아 있는 이유: 그래프는 반환값을 기존 공유 상태에 **합쳐서** 반영하기 때문이다. 체인은 반환값 자체가 다음 입력이라 `{**state, ...}`가 필요했다.
- `calculate_total(trip_initial)`을 직접 호출해도 trip_initial의 total_price는 0 그대로이다. 노드 함수는 반환만 하고 원본을 고치지 않는다.
- calculate_total은 `path: ["calculate_total"]`, make_message는 `state["path"] + [...]`로 서로 다르게 반환한다. 기본이 덮어쓰기라서, 첫 노드는 빈 리스트에 하나를 넣는 것과 같고 두 번째 노드는 기존 값을 직접 이어 붙여야 한다.
- 노트북에서는 `build_graph()`를 같은 이름으로 두 번 정의했다. 한 파일에서는 뒤의 정의가 앞을 덮어쓰므로 `build_trip_graph()`로 이름을 구분했다.


### 내일 공부할 내용 (Next)
- 02_Reducer_And_Routing: Reducer로 상태를 덮어쓰지 않고 합치기, 조건에 따라 다음 노드를 고르는 Routing
- 03_Question_Router
