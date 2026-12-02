## [2026-12-02] LangGraph Reducer·Routing, AI Agent Tool 호출

### 오늘 배운 핵심 개념 (What I Learned)
#### Reducer: 덮어쓰지 말고 합치기
- 기본 동작: 노드가 반환한 값은 그 키를 **덮어쓴다**. (어제 path를 `state["path"] + [...]`로 직접 이어 붙인 이유)
- Reducer: 노드가 반환한 값을 기존 값과 **어떻게 합칠지** 정하는 규칙이다.
- `Annotated[list[str], operator.add]`: "타입은 list[str]이고, 새 값이 오면 `+`로 이어 붙여라"라는 뜻이다.
    - `Annotated[타입, 추가정보]`: 타입에 꼬리표를 붙이는 문법. LangGraph는 그 꼬리표를 Reducer로 읽는다.
    - `operator.add`: `a + b`를 함수로 쓴 것. 리스트끼리는 이어 붙이기가 된다.
- 그래서 노드는 `{"notes": [새 메모 하나]}`처럼 **새로 추가할 것만** 반환하면 된다.
    - destination → budget → meal 순서로 실행하면 notes가 1개 → 2개 → 3개로 쌓인다.

#### Routing: 조건에 따라 다음 노드 고르기
> START → classify ─┬→ budget → END
>                   ├→ destination → END
>                   └→ general → END

- Router Node(`classify`): 질문을 분류해서 `route` 값을 State에 기록한다. 이동은 하지 않는다.
- 라우팅 함수(`choose_route`): State를 읽고 **다음 노드 이름(문자열)을 반환**한다.
    - 반환 타입을 `Literal["budget", "destination", "general"]`로 적으면 갈 수 있는 노드 이름이 정해진다.
- `add_conditional_edges("classify", choose_route)`: classify가 끝나면 choose_route를 실행하고, 그 반환값 이름의 노드로 이동한다.
    - `add_edge`: 항상 같은 곳으로 간다 (고정 화살표).
    - `add_conditional_edges`: 함수 결과에 따라 갈 곳이 달라진다 (갈림길).
- `stream_mode="updates"`: 노드마다 **그 노드가 반환한 부분만** `{노드이름: 반환값}`으로 보여 준다.
    - `"values"`는 합쳐진 전체 상태, `"updates"`는 바뀐 부분만.

#### Question Router (RAG가 필요한 질문만 검색)
> 분류 → 검색 → 근거 답변
> 분류 → 일반 답변

- 문서가 필요한 질문(아쿠아리움, 입장료 등)은 `retrieve → rag_answer`, 아니면 `general`로 보낸다.
- 필요 없는 질문까지 검색하면 비용이 들고 관련 없는 근거가 섞인다. 그래서 먼저 분류한다.
- `classify`는 `route`에 `"rag"`/`"general"`을 기록하고, `route_after_classify`가 그것을 **실제 노드 이름**(`"retrieve"`/`"general"`)으로 바꿔 준다.
- `InMemoryVectorStore.from_texts(문자열리스트, embedding=...)`: 문자열 리스트를 바로 임베딩해서 저장한다.
- `store.similarity_search(질문, k=2)`: 질문과 가장 비슷한 문서 2개를 Document 리스트로 반환한다. (retriever 없이 저장소에서 바로 검색)
- 일반 질문 경로에서는 context가 빈 리스트 그대로 남는다. 검색을 안 했다는 증거이다.
- `recursion_limit`: 그래프 한 번 실행에서 **노드를 최대 몇 번까지 실행할지** 정하는 안전장치. 반복(루프)이 끝나지 않을 때 무한 실행을 막는다. 넘으면 에러가 난다.
    - `graph.invoke(초기상태, config={"recursion_limit": 10})`

#### Workflow vs Agent
| | Workflow | Agent |
|---|---|---|
| 누가 도구를 고르나 | **개발자**가 정한 if 조건 | **모델**이 도구와 인자를 요청 |
| 흐름 | 질문 → 조건으로 작업 선택 → 실행 → 답변 | 질문 → 모델이 도구 요청 → 프로그램이 실행 → 모델이 결과를 읽고 다음 행동 선택 |
| 장점 | 예측 가능, 비용 적음 | 예상 못 한 요청에도 유연 |

- Agent: 모델의 도구 요청에 따라 프로그램이 등록된 도구를 실행하고, 결과를 다시 모델에게 전달하는 실행 흐름이다.
    - 모델은 도구를 **직접 실행하지 않는다.** "이 도구를 이 인자로 실행해 줘"라고 요청만 한다.
- Agentic: "Agent처럼 동작하는"이라는 형용사. 모델이 스스로 다음 행동을 고르는 정도가 높을수록 더 Agentic하다고 한다.

#### Tool 계약 (Tool Contract)
- 모델이 도구를 올바르게 요청하려면 세 가지가 필요하다. 이것을 Tool 계약이라고 한다.
    1. **이름**: `estimate_day_budget.name` (함수 이름)
    2. **설명**: `estimate_day_budget.description` (docstring)
    3. **입력 Schema**: `args_schema` (인자 이름·타입·설명)
- `@tool`: 일반 함수를 **Tool 객체로 바꿔 주는 데코레이터**이다.
    - 데코레이터: 함수 위에 `@이름`을 붙여서 그 함수를 감싸 기능을 추가하는 문법.
    - 일반 함수에는 `args_schema`가 없지만, Tool 객체에는 있다.
    - Tool 객체는 `도구.invoke({"인자": 값})`처럼 **딕셔너리로** 실행한다.
- `"""docstring"""`: 함수 설명문. 모델이 이 설명을 읽고 언제 이 도구를 쓸지 판단한다.
- `@tool(args_schema=BudgetInput)`: Pydantic 클래스로 입력 규칙을 따로 정한다.
    - `Field(description="여행 인원수")`: 모델이 인자의 의미를 알 수 있게 한다.
    - `Field(min_length=1)`: 빈 문자열을 막는 검증 규칙.

#### 오류 두 종류
| 오류 | 언제 | 예시 | 예외 |
|---|---|---|---|
| 입력 오류 (Schema 검증 실패) | 함수 **실행 전** | 필수 인자 meal_budget 누락 | `ValidationError` |
| 업무 오류 (업무 규칙 위반) | 함수 **실행 중** | 인원 0명 | `ValueError` |

- 입력 형식은 Schema가, 업무 규칙(인원 1명 이상 등)은 함수 내부가 책임진다.

#### Agent 실행과 기록 읽기
- `create_agent(model=, tools=[...], system_prompt=)`: 모델과 도구를 연결한 Agent를 만든다.
- `agent.invoke({"messages": [{"role": "user", "content": 질문}]}, config={"recursion_limit": 12})`
- 실행 흐름 (예산 질문)
    1. 모델 → Agent: `AIMessage.tool_calls`로 "estimate_day_budget을 (3명, 35000, 20000)으로 실행해 줘" 요청
    2. Agent → 모델: 도구를 실행하고 결과 165000을 `ToolMessage`로 전달
    3. 모델: 결과를 읽고 최종 답변 작성 → Agent가 답변을 포함한 상태 반환
- 요청과 결과는 **id로 짝지어진다.** `tool_call["id"]` == `ToolMessage.tool_call_id`
    - 한 번에 여러 도구를 요청해도 어떤 결과가 어떤 요청의 것인지 알 수 있다.
- 도구 이름이 예상과 같아도(PASS) 인자나 결과가 맞는지는 따로 확인해야 한다. 이름 비교는 "올바른 도구를 골랐나"까지만 보장한다.


### 코드 예시 (Code)
```python
# 1) Reducer: notes는 덮어쓰지 않고 이어 붙인다
import operator
from typing import Annotated, TypedDict, Literal

class ResearchState(TypedDict):
    topic: str
    notes: Annotated[list[str], operator.add]

def find_budget(state: ResearchState) -> dict:
    return {"notes": [f"예산 조사: {state['topic']}의 입장료 정보를 찾았습니다."]}  # 새 것만 반환


# 2) Routing: 함수가 다음 노드 이름을 반환
def choose_route(state: RouteState) -> Literal["budget", "destination", "general"]:
    return state["route"]

builder.add_edge(START, "classify")
builder.add_conditional_edges("classify", choose_route)   # 갈림길
for node in ("budget", "destination", "general"):
    builder.add_edge(node, END)


# 3) Tool 계약: 이름 + 설명(docstring) + 입력 Schema
from langchain_core.tools import tool
from pydantic import BaseModel, Field

class BudgetInput(BaseModel):
    """예산 계산 Tool의 입력 규칙(계약)"""
    travelers: int = Field(description="여행 인원수")
    ticket_price: int = Field(description="1인 기준 입장료")
    meal_budget: int = Field(description="1인 기준 식비")

@tool(args_schema=BudgetInput)
def estimate_day_budget(travelers: int, ticket_price: int, meal_budget: int) -> int:
    """인원수와 1인 비용을 사용하여 여행자의 하루 전체 예산을 계산"""
    return calculate_day_budget(travelers, ticket_price, meal_budget)

estimate_day_budget.invoke({"travelers": 3, "ticket_price": 35000, "meal_budget": 20000})  # 165000


# 4) Agent 실행 후 요청과 결과를 id로 짝짓기
agent = create_agent(model=model, tools=[estimate_day_budget, search_destination],
                     system_prompt="너는 여행 도우미이다. 필요한 경우에만 Tool을 사용한다.")
messages = agent.invoke({"messages": [{"role": "user", "content": question}]},
                        config={"recursion_limit": 12})["messages"]

requests = []
for message in messages:
    if isinstance(message, AIMessage):
        requests.extend(message.tool_calls)

# 딕셔너리 컴프리헨션: {키: 값 for 변수 in 반복대상 if 조건}
results_by_id = {m.tool_call_id: m for m in messages if isinstance(m, ToolMessage)}

for call in requests:
    observation = results_by_id.get(call["id"])
    print(call["name"], call["args"], observation.content if observation else None)
```

### 문제 해결 및 에러 (Troubleshooting / 헷갈린 점)
- **컴프리헨션(comprehension) 문법**: 반복문을 한 줄로 써서 리스트/딕셔너리를 만드는 문법이다. (메모에 "인헨프레션"이라고 적은 것)
    - 리스트: `[doc.page_content for doc in docs]`
    - 딕셔너리: `{m.tool_call_id: m for m in messages if isinstance(m, ToolMessage)}`
- `classify`가 바로 다음 노드로 이동하는 게 아니다. classify는 State에 route를 **기록**만 하고, 이동은 `add_conditional_edges`에 등록한 라우팅 함수가 결정한다.
- 라우팅 함수는 dict가 아니라 **노드 이름 문자열**을 반환한다. 일반 노드(dict 반환)와 다르다.
- `isinstance(message, AIMessage)`: 메시지 리스트에는 HumanMessage, AIMessage, ToolMessage가 섞여 있어서 종류별로 골라내야 한다.
- `results_by_id.get(call["id"])`: `[]` 대신 `.get()`을 쓰면 키가 없을 때 에러 대신 None을 돌려준다.
- 모델은 도구를 실행하지 않는다. 실행은 프로그램(Agent)이 하고, 모델은 요청과 결과 해석만 한다.


### 내일 공부할 내용 (Next)
- 09_Agentic 02_ReAct: 도구 결과를 읽고 다음 행동 고르기 (검색 실패 후 재검색, 정보 부족 시 되묻기)
- 03_Agent_Memory ~ 06_Agent_Guard
