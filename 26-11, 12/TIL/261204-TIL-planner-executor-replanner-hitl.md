## [2026-12-04] Agentic Workflow: Executor·Validator, Replanner, Human-in-the-loop

### 오늘 배운 핵심 개념 (What I Learned)
#### 큰 그림
```text
사용자 목표 + 요청 조건
  → Planner   (첫 실행 계획 생성)          ← 모델
  → Executor  (계획에 적힌 작업 실행)       ← 코드
  → Validator (실행 결과를 조건과 비교)     ← 코드
      ├ 통과 → 종료
      ├ 실패 + 횟수 소진 → 종료
      └ 실패 + 횟수 남음 → Replanner (실패 원인으로 판단)  ← 모델
             ├ retry → 수정 plan 반영, retries + 1 → Executor로 돌아가 다시 실행
             └ stop  → 이유를 남기고 종료
```
- **모델**이 하는 일: 첫 계획, 수정/중단 판단 (생각)
- **코드**가 하는 일: 실제 작업 실행, 결과 검증, 반복 한도 적용 (실행과 확인)
- 성공 여부는 모델의 "성공했어요"라는 말이 아니라 **코드로 짠 검사**가 판정한다.

#### Pydantic 정리: 스키마, model_dump, model_validate
- 스키마(Schema): 데이터의 구조와 규칙을 정한 설계도. 필드 이름, 타입, 필수 여부, 값 범위 등을 미리 정한다.
    - 자바의 필드 + Bean Validation + 타입 자동 변환을 합친 것과 비슷하다.
    - 예: `people: int = Field(default=3, ge=1, le=10)` → 정수, 1 이상 10 이하
- `model_dump()`: Pydantic **객체 → 딕셔너리**로 바꾼다.
- `model_validate(딕셔너리)`: **딕셔너리 → 검증된 객체**로 바꾼다. model_dump의 반대 방향이다.
    - 규칙에 안 맞으면 `ValidationError`가 난다.
    - `Plan.model_validate({"goal": "...", "tasks": [...], "success_criteria": [...]})`
    - `Plan(goal=..., tasks=...)`처럼 직접 만드는 것과 같은 검사를 하지만, 이미 딕셔너리로 가진 데이터(JSON, API 응답 등)를 객체로 바꿀 때 쓴다.
- `@field_validator("tasks")`: 필드 **하나**를 검사하는 규칙 (예: 같은 Task 중복 금지)
- `@model_validator(mode="after")`: 객체가 다 만들어진 뒤 **여러 필드의 관계**를 검사하는 규칙
    - `ReplanDecision`: `action == "retry"`인데 `plan`이 None이면 에러. retry하려면 수정 계획이 반드시 있어야 한다.

#### 02. Executor와 Validator
- `TripRequest`: 날씨·인원·예산·아이 동반 여부를 담는 요청 객체. 모델에게 줄 조건과 코드 검증 기준을 **같은 객체**로 쓴다.
- Executor: Plan의 작업 **이름(문자열)** 을 실제 **함수**에 연결해 순서대로 실행한다.
    - 함수 등록 딕셔너리 `TASK_HANDLERS = {"budget": execute_budget, ...}`
        - 값이 함수 자체(괄호 없음)라서 `TASK_HANDLERS[task](request, context)`로 꺼내서 호출한다.
    - 공유 `context` 딕셔너리: 앞 작업의 결과를 저장하고 다음 작업이 읽는다. (destination이 찾은 후보를 budget이 읽음)
- Validator: 실제 결과(context, draft)를 요청 조건과 비교해서 `ValidationReport(passed, failed_conditions)`를 만든다.
    - 검사 내용: 각 Task의 결과가 있는지, 장소·날씨·아이 동반·예산 조건
- `NotRequired[...]`: TypedDict에서 **처음에는 없어도 되는 키**. 해당 노드가 반환할 때 추가된다. (context, draft, validation)
- 그래프: `START → executor → validator → END` (아직 실패해도 고치는 경로는 없음)
- 결과: 예산 이하 후보 중 가장 저렴한 "서울책보고 75,000원"으로 초안을 만들고 passed=True

#### 03. Replanner (실패하면 수정하거나 중단)
- Replanner: 실패 보고서를 읽고 **retry(수정 Plan으로 재실행)** 또는 **stop(중단)** 을 판단하는 모델 역할.
    - 작업 누락·순서 오류 → Plan을 고치면 해결 가능 → retry
    - 예산 부족 → Plan을 고쳐도 해결 불가 → stop
- `ReplanDecision`: `action: Literal["retry", "stop"]`, `reason: str`, `plan: Plan | None`
- 라우팅 함수 두 개
    - `after_validation`: 통과면 END, retries가 한도 이상이면 END, 아니면 "replanner"
    - `after_replan`: retry면 "executor", stop이면 END
    - retry 시 **Planner가 아니라 Executor로** 돌아간다. 수정된 Plan을 이미 받았기 때문이다.
- 반복 한도 두 가지
    - `max_retries`: 업무 규칙. 수정 재실행 횟수 한도 (최초 실행은 세지 않음)
    - `recursion_limit`: 그래프 단계 상한. 마지막 안전망
- `lambda state: planner(state, plan_for_goal)`: 노드는 state 하나만 받는데, 함수를 하나 더 넘기고 싶을 때 lambda로 감싼다.
- `replan_model.invoke`를 **괄호 없이** 넘긴다 → 지금 호출하는 게 아니라 "나중에 이걸 호출해"라고 함수 자체를 전달 (콜백)
- 예산 5만 원 사례: retry 1번 → 또 예산 초과 → stop. 해결할 수 없으면 실패를 숨기지 않고 이유를 남기고 멈추는 게 맞는 동작이다.

#### 04. Human-in-the-loop (도구 실행 전 사람 승인)
- 예약·결제·삭제처럼 **되돌리기 어려운 도구**는 실행 전에 사람의 승인을 받는다.
- `HumanInTheLoopMiddleware(interrupt_on={"save_reservation": {"allowed_decisions": ["approve", "reject"]}})`
    - `interrupt_on`: 어떤 도구를 호출하기 전에 멈출지 지정
    - `allowed_decisions`: 사람이 고를 수 있는 결정 종류 (승인 approve, 거절 reject)
- 미들웨어(middleware): 모델·도구 호출 **사이에 끼어들어** 추가 동작을 하는 장치
- 멈춘 상태를 기억해야 이어서 실행할 수 있으므로 `checkpointer=InMemorySaver()`와 `thread_id`가 필요하다.
- 흐름
    1. `agent.invoke(질문, config)` → 도구 호출 직전에 멈춤. 결과에 `"__interrupt__"` 키가 생김
    2. `result["__interrupt__"][0].value["action_requests"][0]["args"]`로 무엇을 실행하려는지 확인 (place, people)
    3. 이 시점에 예약 목록은 아직 0건
    4. `agent.invoke(Command(resume={"decisions": [{"type": "approve"}]}), config=같은 config)` → 승인하면 도구 실행, 1건 저장
    5. 거절: `{"type": "reject", "message": "이번 예약은 취소합니다."}` → 도구가 실행되지 않음, 목록 그대로
- `Command(resume=...)`: 멈춘 그래프를 **같은 thread_id**로 이어서 실행하는 명령


### 코드 예시 (Code)
```python
# 1) Executor: 작업 이름 → 함수
TASK_HANDLERS = {"requirements": execute_requirements, "weather": execute_weather,
                 "destination": execute_destination, "budget": execute_budget, "compose": execute_compose}

def execute_plan(request: TripRequest, plan: Plan):
    context: Context = {}
    path = []
    for task in plan.tasks:
        TASK_HANDLERS[task](request, context)   # 함수를 꺼내 호출, 결과는 context에 쌓임
        path.append(task)
    if "draft" not in context:
        raise ValueError("전체 일정 Plan에는 compose Task가 필요합니다.")
    return context, context["draft"], path


# 2) Replanner 반복 경로
def after_validation(state: WorkflowState):
    if state["validation"].passed:
        return END
    if state["retries"] >= state["max_retries"]:
        return END
    return "replanner"

def after_replan(state: WorkflowState):
    return "executor" if state["action"] == "retry" else END

builder = StateGraph(WorkflowState)
builder.add_node("planner", lambda state: planner(state, plan_for_goal))
builder.add_node("executor", executor)
builder.add_node("validator", validator)
builder.add_node("replanner", lambda state: replanner(state, decide_replan))
builder.add_edge(START, "planner")
builder.add_edge("planner", "executor")
builder.add_edge("executor", "validator")
builder.add_conditional_edges("validator", after_validation)
builder.add_conditional_edges("replanner", after_replan)


# 3) Human-in-the-loop
agent = create_agent(
    model=ChatOpenAI(model="gpt-4.1-mini", temperature=0),
    tools=[save_reservation],
    middleware=[HumanInTheLoopMiddleware(
        interrupt_on={"save_reservation": {"allowed_decisions": ["approve", "reject"]}})],
    checkpointer=InMemorySaver(),
)
config = {"configurable": {"thread_id": "reservation-approve"}}

pending = agent.invoke({"messages": [{"role": "user", "content": "서울책보고 체험을 3명으로 예약해줘."}]}, config=config)
if pending.get("__interrupt__"):
    print(pending["__interrupt__"][0].value["action_requests"][0]["args"])   # 승인 대기 내용
    agent.invoke(Command(resume={"decisions": [{"type": "approve"}]}), config=config)
```

### 문제 해결 및 에러 (Troubleshooting / 헷갈린 점)
- **`request.model_dump` 괄호 누락** (02 1-1)
    - 출력: `조건: <bound method BaseModel.model_dump of TripRequest(...)>`
    - 괄호가 없으면 메서드를 **호출하지 않고 메서드 자체**가 문자열에 들어간다. → `request.model_dump()`
- **`BUDGET = 2000_000`** (02 1-1): 200만 원이 됐다. 의도한 20만 원은 `200_000`. 숫자 속 `_`는 자릿수 구분용일 뿐이라 위치를 잘못 찍어도 에러가 안 난다.
- **`load_dotenv` 괄호 누락** (03 첫 셀): 함수를 호출하지 않아서 .env를 읽지 않는다. 이번엔 다른 모듈(component2 등)이 불러 줘서 실행된 것으로 보인다. → `load_dotenv()`
- **`from openai import decisions`** (03 1-2): 쓰지 않는 import라 지워도 된다.
- **순서 오류 사례에서 retry가 아니라 stop이 나왔다** (03 2-2)
    - 기대: budget → destination → compose 순서 오류 → 순서를 고쳐 retry
    - 실제: 실패 이유에 "조건을 만족하는 장소가 선택되지 않았습니다"가 같이 있어서, 모델이 예산 문제로 오해하고 stop
    - 배운 점: Replanner 판단은 **모델이 하는 것이라 항상 기대대로 나오지 않는다.** 그래서 반복 한도와 검증은 코드가 맡는다. 실패 메시지를 명확하게 써 주는 것도 중요하다.
- `apporoval_config` (04): 오타지만 같은 이름으로 계속 써서 동작에는 문제없다.
- 함수를 넘길 때 괄호 유무
    - `replan_model.invoke` → 함수 자체를 전달 (나중에 호출)
    - `replan_model.invoke(...)` → 지금 호출하고 결과를 전달


### 내일 공부할 내용 (Next)
- 10_workflow 전체 흐름 복습: Planner → Executor → Validator → Replanner → Human-in-the-loop
