## [2026-12-03] ReAct, Agent Memory, Safety Rules, Agent Guard, Planner

### 오늘 배운 핵심 개념 (What I Learned)
#### 큰 그림
> 01 Tool 호출 → 02 ReAct(결과 보고 다음 행동) → 03 Memory(대화 조건 기억) → 05·06 안전장치(언제 멈출지) → 10 Planner(할 일 목록 먼저 정하기)

- 어제는 create_agent가 알아서 하는 Agent를 썼다. 오늘은 그 안쪽 반복 구조를 **LangGraph로 직접 조립**하고, 그 반복에 **안전장치**를 붙였다.

#### ReAct (Reasoning + Acting)
- 도구 결과를 읽고(추론) 다음 행동을 고르는(행동) 방식이다.
    - 예: strict 검색 → `NOT_FOUND` + retry_hint를 받음 → 모델이 조건을 줄여 broad로 재검색 → `FOUND` → 답변
- 정보가 부족하면 도구를 부르지 않고 **되묻는다.** (입장료·식비가 없으면 "얼마인가요?"라고 질문)

| 용어 | 뜻 |
|---|---|
| Action | 모델의 도구 요청 (`AIMessage.tool_calls`) |
| Observation | 도구 실행 결과 (`ToolMessage`) |
| Final Answer | 도구 요청 없이 끝난 마지막 AI 답변 |

- `bind_tools(tools)`: 모델에게 사용 가능한 도구의 이름·설명·입력 계약을 연결한다. **모델이 도구를 요청할 수 있게만** 해 주고, 실행은 하지 않는다.
    - `parallel_tool_calls=False`: 한 응답에서 여러 도구를 동시에 요청하지 않게 한다. 다음 응답에서 다시 요청하는 것(반복)까지 막는 건 아니다.
    - `tool_choice="none"`: 도구 요청을 아예 못 하게 한다. (06에서 FOUND 뒤 답변만 쓰게 할 때 사용)
- `MessagesState`: `messages` 키 하나를 가진 미리 만들어진 State. messages에는 **이어 붙이는 Reducer가 이미 들어 있다.**
    - 그래서 노드는 `{"messages": [response]}`처럼 **새 메시지 하나만** 반환하면 된다.
- `ToolNode(tools)`: 마지막 AIMessage의 tool_calls를 보고 해당 도구를 실행해서, **같은 id를 붙인 ToolMessage**를 만들어 주는 미리 만들어진 노드.
- `tools_condition`: 미리 만들어진 라우팅 함수. 마지막 AI 응답에 도구 요청이 있으면 `"tools"`로, 없으면 `END`로 보낸다.
    - 그래서 도구 노드 이름을 반드시 `"tools"`로 등록해야 한다.
- 순환 경로: `agent → tools → agent → ...` 도구 요청이 없어질 때까지 반복한다.

```text
START → agent ─(도구 요청 있음)→ tools ─→ agent (다시)
              └(도구 요청 없음)→ END
```

- `[SystemMessage(...), *state["messages"]]`: `*`는 리스트를 **펼쳐서** 원소 하나하나로 넣는 문법이다.
    - `[a, *[b, c]]` → `[a, b, c]` (펼치지 않으면 `[a, [b, c]]`가 된다)

#### Agent Memory (대화 조건을 Tool 인자로)
- `create_agent(..., checkpointer=InMemorySaver())` + `config={"configurable": {"thread_id": "student-1"}}`
    - 같은 thread_id면 이전 대화 기록이 이어진다.
- 이름·동행인·예산을 한 번 말해 두면, 다음 질문에서 다시 말하지 않아도 모델이 기록을 읽고 **도구 인자에 채워 넣는다.**
    - 20만 원 → 후보 3개, "15만 원으로 변경" → 같은 질문에 `max_budget: 150000`, 후보 2개
- 예산 변경은 옛 문장을 지우는 게 아니라 **새 문장이 추가**된다. 모델이 가장 최근 조건을 골라 쓴다.
- 조건만 알려 준 턴, 변경만 한 턴에서는 도구를 부르지 않는다. 필요할 때만 부른다.
- `agent.get_state(config).values["messages"]`로 저장된 기록을 확인하고, `message.type == "human"`으로 사용자 말만 골라 본다.

#### Safety Rules (재시도·Fallback·Handoff)
- Agent가 끝없이 재시도하면 비용이 들고 멈추지 않는다. 그래서 **결과 코드 + 시도 횟수**로 언제 멈출지 정한다.

| 결과 코드 | 처리 | 종료 상태 |
|---|---|---|
| `FOUND` | 성공 종료 | success |
| `NOT_FOUND`, `TIMEOUT` (재시도 가능) | 한도 미만이면 다시 검색 | - |
| 재시도 가능하지만 한도 도달 | 대체 안내 (**Fallback**) | fallback |
| `AUTH_ERROR` (재시도 불가) | 즉시 담당자 확인 (**Handoff**) | handoff |

- Retry: 같은 작업을 다시 시도. Fallback: 포기하고 대체 안내. Handoff: 사람(담당자)에게 넘김.
- 권한 오류는 몇 번 다시 해도 똑같이 실패하므로 재시도하지 않는다.
- `SafetyState`: 안전 판단에 필요한 값을 모아 둔 State(TypedDict)이다.
    - `attempts`(시도 횟수), `max_attempts`(한도), `latest_result`(최신 결과 코드), `status`, `termination_reason`(종료 이유), `final_response`(최종 안내)
- 라우팅 함수(`route_after_search`)는 상태를 바꾸지 않고 **다음 노드 이름만 반환**한다. 판단 순서: 성공 → 재시도 불가 → 재시도 가능 & 한도 미만 → 나머지는 Fallback.
- `recursion_limit`: 그래프 실행 단계(노드 실행 횟수) 상한. 넘으면 `GraphRecursionError`.
    - 업무 규칙(`max_attempts`)이 먼저 멈춰야 정상이다. recursion_limit은 **종료 조건을 빠뜨렸을 때의 마지막 안전망**이다.
    - 종료 엣지가 없는 그래프(`build_broken_graph`)는 recursion_limit=5에서 차단되었다.

#### Agent Guard (실제 Agent에 안전장치 연결)
- 05의 규칙을 실제 모델·Tool 반복(02 ReAct)에 붙인 것이다.
- `AgentSafetyState(MessagesState)`: messages에 안전 필드(attempts 등)를 더한 State. MessagesState를 **상속**해서 확장했다.
- guard 노드: Tool 실행 **뒤에** 최신 ToolMessage를 읽어 attempts +1, latest_result를 기록한다.
    - 이미 실행된 도구를 취소하는 기능은 아니다. 실행 전 차단은 `route_after_agent`(제공 함수)가 맡는다.

```text
START → agent ─→ tools → guard ─(FOUND / 재시도 가능)→ agent
          │                  ├(AUTH_ERROR)→ finalize_handoff → END
          │                  └(한도 도달)→ finalize_fallback → END
          └(도구 요청 없음 등)→ finalize_... → END
```

- 실제 결과
    - 조용한 실내 장소: strict 실패 → broad 성공 → success (2회)
    - 회원 전용 장소: AUTH_ERROR → handoff (1회)
    - 반려동물 숙박: strict 실패 → broad 실패 → 한도 2회 → fallback (MAX_ATTEMPTS)
- `build_integrated_agent_graph(guard_tool_result, route_after_guard)`: 함수를 **괄호 없이** 넘긴다. 실행 결과가 아니라 함수 자체를 넘겨서, 그래프가 나중에 호출하게 한다.

#### Planner (10_workflow)
> 목표 → Planner: 작업 목록·순서 결정 → Executor: 실제 함수 실행 → Validator: 결과 검사

- Task: 계획에 들어가는 작업 하나 (requirements, weather, destination, budget, compose)
- Planner: 목표에 필요한 Task만 골라 **순서를 정하는** 역할. 실제 실행은 다음 단계(Executor)가 한다.
- Plan: `goal`, `tasks`(순서 있는 작업 이름 목록), `success_criteria`(완료 기준)를 가진 Pydantic 객체.
    - tasks는 등록된 Task 이름만 허용하고, 중복도 막는다 (`field_validator`).
- `with_structured_output(Plan)`: 모델 응답을 Plan 객체로 바로 받고 형식을 검증한다.
- `plan.model_dump()`: Pydantic 객체를 딕셔너리로 바꾼다.
- 작업 사이에는 **의존 관계**가 있다. 장소 후보가 있어야 비용을 계산할 수 있으므로 destination → budget 순서.
- 결과 비교
    - 비용만: `['requirements', 'destination', 'budget']`
    - 전체 일정: `['requirements', 'destination', 'budget', 'compose']`
- success_criteria가 적혀 있다고 실제로 그 조건을 만족한 건 아니다. 검사는 Validator가 한다.

#### Agent vs Workflow(Planner) 다시 비교
- Agent(ReAct): 한 걸음씩 결과를 보고 다음 행동을 정한다. 유연하지만 예측하기 어렵다.
- Planner 방식: 먼저 전체 계획(할 일 목록)을 세우고 그대로 실행한다. 예측 가능하고 검사하기 쉽다.


### 코드 예시 (Code)
```python
# 1) ReAct 그래프 직접 조립
from langchain_core.messages import SystemMessage
from langgraph.graph import START, MessagesState, StateGraph
from langgraph.prebuilt import ToolNode, tools_condition

tools = [destination_lookup, estimate_day_budget]
model_with_tools = ChatOpenAI(model="gpt-4.1-mini", temperature=0).bind_tools(tools, parallel_tool_calls=False)

def call_model(state: MessagesState):
    response = model_with_tools.invoke([SystemMessage(content=SYSTEM_PROMPT), *state["messages"]])
    return {"messages": [response]}          # 새 메시지만 반환 → MessagesState가 이어 붙임

builder = StateGraph(MessagesState)
builder.add_node("agent", call_model)
builder.add_node("tools", ToolNode(tools))   # 이름은 반드시 "tools"
builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", tools_condition)  # 요청 있으면 tools, 없으면 END
builder.add_edge("tools", "agent")           # 결과를 들고 다시 모델로
react_graph = builder.compile()

react_graph.invoke({"messages": [{"role": "user", "content": 질문}]}, config={"recursion_limit": 10})


# 2) 안전 규칙: 결과 코드 + 횟수로 다음 노드 이름 반환
def route_after_search(state: SafetyState):
    result = state["latest_result"]
    if result == "FOUND":
        return "finalize_success"
    if result in NON_RETRYABLE_RESULTS:          # AUTH_ERROR
        return "finalize_handoff"
    if result in RETRYABLE_RESULTS and state["attempts"] < state["max_attempts"]:
        return "search_destination"              # 재시도
    return "finalize_fallback"


# 3) guard: Tool 실행 뒤 결과를 상태에 기록
def guard_tool_result(state: AgentSafetyState):
    latest_tool_message = find_latest_tool_message(state["messages"])
    if latest_tool_message is None:
        return {"latest_result": "NOT_RUN", "observations": state["observations"] + ["ToolMessage 없음"]}
    attempt = state["attempts"] + 1
    return {
        "attempts": attempt,
        "latest_result": result_code_from_tool_message(latest_tool_message),
        "observations": state["observations"] + [f"{attempt}번째 Tool 결과: {latest_tool_message.content}"],
    }


# 4) Planner: 목표 → Plan 객체
planner = ChatOpenAI(model="gpt-4.1-mini", temperature=0).with_structured_output(Plan)
task_guide = "\n".join(f"- {name}: {description}" for name, description in TASK_DESCRIPTIONS.items())
plan = planner.invoke(planner_instruction + goal)
print(plan.tasks)          # ['requirements', 'destination', 'budget']
```

### 문제 해결 및 에러 (Troubleshooting / 헷갈린 점)
- **숨겨진 제공 함수가 많아서 흐름이 안 보였다.** → 제공 함수는 "이미 만들어 둔 노드/그래프 조립"이다. 내가 쓴 함수가 **어디에 끼워지는지**만 보면 된다.
    - `build_safety_graph(route_selector)`: 내부에서 `add_conditional_edges("search_destination", route_selector)`로 내 라우팅 함수를 등록한다.
    - `build_integrated_agent_graph(guard_node, guard_route)`: 내부에서 `add_node("guard", guard_node)`, `add_edge("tools", "guard")`, `add_conditional_edges("guard", guard_route)`로 등록한다.
- **오타 1: `"finaliz_fallback"`** (05 Safety Rules)
    - 증상: "계속 실패" 사례가 `running 3`, 안내 빈칸으로 끝났고, `wrote to unknown channel branch:to:finaliz_fallback, ignoring it` 경고가 떴다.
    - 원인: 라우팅 함수가 **존재하지 않는 노드 이름**을 반환해서 이동할 곳이 없었다. 그래서 fallback 노드가 실행되지 않고 status가 초기값 running 그대로 남았다.
    - 해결: `"finalize_fallback"`으로 수정. 라우팅 함수의 반환값은 등록한 노드 이름과 정확히 같아야 한다. (`Literal[...]`로 반환 타입을 적어 두면 실수를 줄일 수 있다)
- **오타 2: `"observeations"`** (06 guard_tool_result)
    - State에 없는 키라서 관찰 기록이 `observations`에 남지 않는다. → `"observations"`로 수정.
- **오타 3: `confi={"recursion_limit": 20}`** (06 3-3)
    - 에러 없이 실행됐지만 config가 전달되지 않아서, 내가 정한 recursion_limit이 아니라 기본값이 적용된다. → `config=`로 수정.
- `ToolMessage`: 도구를 실행한 결과를 모델에게 다시 전달하는 메시지. `tool_call_id`로 어떤 요청의 결과인지 짝지어진다.
- 라우팅 함수(노드 이름 문자열 반환)와 노드 함수(dict 반환)를 헷갈리지 말 것.


### 내일 공부할 내용 (Next)
- 10_workflow 02_Executor_Validator: Plan의 Task를 실제 함수로 실행하고 결과 검사
- 03_Replanner, 04_Reservation_Approval
