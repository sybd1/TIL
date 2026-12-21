## [2026-12-21] LLM 워크플로: 패턴, 운영 개념, 우리 부호화 구조

### 오늘 배운 핵심 개념 (What I Learned)
#### 워크플로란
- **일의 순서를 코드나 설계로 미리 정해 두고, 그 안에서 AI를 부품처럼 쓰는 방식**이다.
- 다음에 무엇을 할지 **코드가 정한다.** AI가 스스로 정하면 에이전트다.
- 권장 순서: **단일 호출 → 워크플로 → 에이전트.** 평가로 효과가 확인될 때만 복잡도를 올린다. (Anthropic "Building effective agents", 2024)

| | 워크플로 | 에이전트 |
|---|---|---|
| 다음 할 일을 누가 정하나 | 코드 | AI |
| 단계 수 | 정해져 있음 | 상황 따라 달라짐 |
| 도구 사용 | 필요한 자료를 코드가 미리 넣어 줌 | AI가 검색·계산 같은 도구를 골라 씀 |
| 장점 | 예측 가능, 비용·시간 상한이 분명, 디버깅 쉬움 | 복잡하고 열린 문제에 유연함 |
| 단점 | 정해 두지 않은 상황에 약함 | 단계가 많을수록 실수가 쌓이고, 비용·시간이 늘고, 결과가 덜 예측 가능 |

#### LLM 워크플로 기본 패턴 5가지
| 패턴 | 개념 | 실무 예시 | 우리 프로젝트 |
|---|---|---|---|
| **프롬프트 체이닝** (Prompt chaining) | 일을 단계로 나눠 앞 단계 결과를 다음 단계 입력으로 넘긴다. 단계 사이에 검사를 넣기도 한다 | 목차 작성 → 검토 → 본문 작성, 문구 작성 → 번역 | 부호 초안 → 구조적 요약(코드 계산) → 보고서 초안 |
| **라우팅** (Routing) | 입력을 먼저 분류해서 알맞은 경로나 모델로 보낸다 | 고객 문의를 환불·기술·일반으로 나눔, 쉬운 질문은 작은 모델 | 없음 |
| **병렬화** (Parallelization) | 나눠서 동시에 처리(분할)하거나, 같은 일을 여러 번 시켜 투표한다 | 긴 문서를 장별로 동시에 요약, 보안 검사 여러 번 돌려 다수결 | 반응 14개를 10개씩 동시에 처리(분할) |
| **오케스트레이터-워커** (Orchestrator-workers) | 중심 AI가 일을 나누고 하위 AI에게 맡긴 뒤 결과를 합친다. 나눌 개수를 미리 모를 때 쓴다 | 여러 파일을 고치는 코딩 작업, 여러 출처 리서치 | 없음 |
| **평가자-개선자** (Evaluator-optimizer) | 하나가 답을 내고 다른 하나가 평가해 피드백을 주면 고친다 | 번역 검토 후 재번역, 초안 → 비평 → 수정 | 규칙 위반 시 위반 내용을 주고 다시 묻기(평가는 **코드**가 함) |

#### 우리 부호화는 "한 방향"이 아니라 "코드가 정한 길 안에서 몇 번 되돌아가는" 구조
```text
Spring: 반응영역 판정(코드)
   ↓
AI 서버: AI 호출 ──형식이 틀림──→ 틀린 점을 알려 주고 다시 호출 (최대 3번)
   ↓
AI 서버: 규칙 검사(코드) ──위반──→ 위반 목록을 붙여 한 번 다시 호출
   ↓
AI 서버: 형태질 값을 표에서 꺼냄, 확신도 조정(코드)
   ↓
Spring: 다시 규칙 검사(코드) → 상태 표시(확신 낮음 / 규칙 불일치 등)
   ↓
임상심리사: 수락 또는 수정
```
- 되돌아갈지 말지를 **AI가 아니라 코드가 정한다.** 그래서 반응 하나당 AI 호출 수의 상한이 정해져 있다.
- AI가 받는 내용은 `coding-v7.md` 하나가 아니다.
    - 지시문: `coding-v7.md` + `{{include}}`로 끼워 넣는 규칙 문서 2개(`coding-rules.md`, `special-rules.md`)
    - 반응별 입력: 카드, 프로그램이 정한 영역, 가린 반응·질문 단계, 형태질 표 항목 이름
    - 출력 형식: JSON 스키마(형식이 틀린 답은 받지 않음)
    - 전체 내용의 지문(`prompt_fingerprint`)을 남겨 "같은 v7인데 내용이 다른" 경우를 구분한다.

#### 워크플로를 운영할 때 쓰는 실무 개념
| 개념 | 뜻 | 우리 프로젝트 |
|---|---|---|
| **비동기 작업 + 상태 조회** | 오래 걸리는 일은 "시작했어요"만 답하고, 진행 상태를 따로 조회하게 한다 | 부호화 분석: 202 응답 + `GET /analysis/status` |
| **진행률 표시** | 상태 조회에 진행 정보를 함께 준다 | 끝난 반응 수 + 반응당 시간으로 예상 시간 계산(오늘 추가) |
| **재시도와 백오프** | 실패하면 기다리는 시간을 늘려 가며 다시 시도한다 | AI 서버 재요청 3번, 1초부터 2배씩 |
| **타임아웃** | 단계마다 최대 시간을 정한다 | 반응 하나 200초, LLM 호출 60초 |
| **폴백** (Fallback) | 실패하면 다른 방법으로 대신한다 | AI 실패 시 "AI 제안 없음"으로 두고 사람이 직접 입력 |
| **사람 검토 단계** (Human-in-the-loop) | 중요한 단계에서 사람이 승인해야 넘어간다 | 부호 확정, 점수 확정, 보고서 확정 |
| **상태 기계** (State machine) | 정해진 상태와 허용된 전환만 둔다 | WRITING → EXAMINATION → ENCODING → SUMMARY → REPORT → COMPLETE |
| **멱등성** (Idempotency) | 같은 요청이 두 번 와도 결과가 한 번과 같다 | 분석 버튼을 두 번 눌러도 한 번만 돈다 |
| **관측성** (Observability) | 단계별 시간·토큰·비용·실패를 기록한다 | AI 서버 로그(반응별 시간, 토큰), `ai_feedback` |

#### 실무 도구
| 종류 | 도구 | 용도 |
|---|---|---|
| LLM 워크플로 | LangGraph, LlamaIndex Workflows | AI 단계와 분기·반복을 그래프로 짠다 |
| 내구성 실행 (Durable execution) | Temporal, AWS Step Functions | 서버가 꺼져도 멈춘 단계부터 이어서 실행한다 |
| 데이터 파이프라인 | Airflow, Prefect | 정해진 시간에 데이터 처리 단계를 순서대로 돌린다 |
| 노코드 자동화 | n8n, Zapier | 화면에서 블록을 연결해 업무를 자동화한다 |
| 작업 큐 | Celery, RabbitMQ, Kafka | 오래 걸리는 일을 줄 세워 나눠 처리한다 |

#### RAG, LangChain, 그래프, 에이전트는 각각 푸는 문제가 다르다
| 기술 | 정체 | 주로 푸는 문제 |
|---|---|---|
| RAG | 기법 | 모르는 지식·최신 정보 넣기, 근거 있는 답, 출처 표시 |
| LangChain | 개발 도구 | 품질 기법이 아니라 **조립 편의** |
| 그래프 | GraphRAG / LangGraph | 관계 질문에 강한 지식 정리 / 작업 순서·분기·재시도 제어 |
| 에이전트 | 설계 방식 | 품질보다 **할 수 있는 일의 범위**를 넓힘 |
- RAG는 자료가 입력 창에 다 들어가면 **통째로 넣는 게 같거나 나은 경우가 많다.** (Anthropic Contextual Retrieval, 2024: 약 20만 토큰보다 작으면 통째로 넣기를 먼저 고려)
- 청크 크기 흔한 시작값: 200~1,000토큰, 10~20% 겹침, 3~10개 검색. 결국 **같은 평가 문항으로 "자료 없음 / 통째로 / RAG"를 비교해서 정한다.**

#### Python 데코레이터 (우리 AI 서버 코드에서 쓰는 것)
- **데코레이터**: 함수나 클래스 위에 `@이름`을 붙여, 원래 코드를 고치지 않고 기능을 덧붙이거나 등록하는 문법이다.
    - `@deco` + `def f(): ...`는 `f = deco(f)`와 같다. 함수를 받아서 (바뀐) 함수를 돌려주는 함수다.
    - 괄호가 있는 `@app.get("/health")`는 **데코레이터를 만드는 함수**를 먼저 부르고, 그 결과로 함수를 감싼다.
- `ai-server/`(app, eval, tests)에서 쓰는 데코레이터 (develop 2026-12-21 기준, 쓰인 횟수)

| 데코레이터 | 종류 | 하는 일 | 우리 코드에서 쓰는 곳 |
|---|---|---|---|
| `@app.get`, `@app.post` (5) | FastAPI | 함수를 URL 주소에 연결(라우팅) | `main.py`: `GET /health`, `POST /coding/suggest`, `POST /ocr/read` |
| `@router.post` (1) | FastAPI | 라우터 묶음에 주소 등록. 나중에 `app.include_router()`로 붙인다 | `report_api.py`: 보고서 초안 `/internal/reports/draft` |
| `@app.middleware("http")` (1) | FastAPI | 모든 요청이 함수에 닿기 전에 먼저 거치는 코드 | `main.py`: `X-Internal-Token` 공유 비밀 확인, 틀리면 401 |
| `@app.exception_handler(...)` (1) | FastAPI | 특정 예외가 나면 대신 응답을 만든다 | `main.py`: 요청 형식 오류(422)를 원문 없이 칸 이름만 로그에 남기고 응답 |
| `@dataclass` (7) | 표준 라이브러리 | `__init__`, `__repr__`, `__eq__`를 자동으로 만들어 주는 데이터 클래스. `frozen=True`면 만든 뒤 값을 못 바꾼다 | `config.py` `Settings`(frozen), `prompts.py` `Prompt`(frozen), `coding.py` `Trace`(요청 1건 기록) |
| `@property` (10) | 내장 | 메서드를 속성처럼 괄호 없이 읽게 한다 | `prompts.py`: `prompt.fq_table`, `prompt.rule_recheck` 같은 옵션 확인 |
| `@lru_cache` (4) | 표준 라이브러리 | 같은 인자로 다시 부르면 저장해 둔 결과를 돌려준다(메모이제이션) | `report_prompts.py`: 보고서 프롬프트 파일을 매번 다시 읽지 않음 |
| `@staticmethod` (1) | 내장 | `self` 없이 클래스 안에 두는 함수 | `llm.py`: HTTP 응답 코드를 보고 다시 시도할 오류인지 가르는 함수 |
| `@pytest.fixture` (23) | pytest | 테스트 준비물을 만들어 테스트 함수 인자로 넣어 준다. `autouse=True`면 모든 테스트에 자동 적용 | 테스트마다 환경 변수 비우기(`monkeypatch.delenv`) |
| `@pytest.mark.parametrize` (112) | pytest | 같은 테스트를 여러 입력값으로 반복 실행 | AI 오류 종류별(429, 400, 500, JSON 아님)로 응답 코드가 맞는지 확인 |

```python
# 1) FastAPI: 주소 연결 + 미들웨어 + 예외 처리 (ai-server/app/main.py, 줄임)
@app.middleware("http")
async def require_token(request: Request, call_next):
    sent = request.headers.get(TOKEN_HEADER, "")
    # 시간이 일정하게 걸리는 비교로 확인한다(추측 공격 방지)
    request.state.authorized = not token or hmac.compare_digest(sent.encode(), token.encode())
    if not request.state.authorized and request.url.path != "/health":
        return JSONResponse(status_code=401, content={"message": "인증이 필요합니다."})
    return await call_next(request)      # 통과하면 원래 주소 함수로 넘긴다

@app.exception_handler(RequestValidationError)
async def invalid(_: Request, exc: RequestValidationError):
    # 칸 이름만 남기고 값(원문)은 로그에 남기지 않는다
    log.warning("요청 형식 오류: %s", [".".join(map(str, e["loc"])) for e in exc.errors()])
    return JSONResponse(status_code=422, content={"message": "요청 형식이 올바르지 않습니다."})

@app.post("/coding/suggest", response_model=SuggestResponse)
async def suggest(req: SuggestRequest):     # 요청 본문은 Pydantic이 형식을 검사한 뒤 들어온다
    return await coding.suggest(req, llm, current_prompt(), s)
```

```python
# 2) @dataclass(frozen=True) + @property (ai-server/app/prompts.py, 줄임)
@dataclass(frozen=True)
class Prompt:
    version: int
    text: str
    fingerprint: str
    options: frozenset = frozenset()

    @property
    def fq_table(self) -> bool:          # prompt.fq_table 처럼 괄호 없이 읽는다
        return "fq_table" in self.options
```

```python
# 3) @lru_cache: 같은 프롬프트 파일은 한 번만 읽는다 (ai-server/app/report_prompts.py, 줄임)
@lru_cache(maxsize=4)
def load_report_prompt(prompts_dir: Path | str, version: int = REPORT_PROMPT_VERSION):
    path = Path(prompts_dir) / f"report-v{version}.md"
    ...
```

```python
# 4) pytest: 준비물(fixture)과 여러 입력 반복(parametrize) (ai-server/tests/test_pr31_review.py, 줄임)
@pytest.fixture(autouse=True)
def clean_env(monkeypatch):
    for n in ENV:
        monkeypatch.delenv(n, raising=False)     # 내 PC 환경 변수가 테스트에 섞이지 않게

@pytest.mark.parametrize("script", [
    [FatalLLMError("HTTP 400")],
    [RetryableLLMError("HTTP 500"), RetryableLLMError("HTTP 500")],
    ["JSON 아님"],
])
def test_non_quota_failures_never_use_quota_code(script):
    ...                                          # 입력 3개로 같은 테스트를 3번 돈다
```

- 헷갈린 점
    - `@lru_cache`는 **인자가 같으면 파일이 바뀌어도 옛 결과를 돌려준다.** 그래서 부호화 프롬프트(`prompts.py`)는 `lru_cache` 대신 파일 수정 시각을 함께 보는 직접 만든 캐시(`_cache`)를 쓴다. 규칙 파일을 고치면 서버를 다시 켜지 않아도 새 내용을 읽는다.
    - `@dataclass(frozen=True)`는 값을 못 바꾸게 막아서, 여러 요청이 동시에 같은 설정·프롬프트 객체를 써도 안전하다.
    - FastAPI 미들웨어는 **등록한 모든 주소**에 적용된다. 그래서 `/health`만 예외로 통과시키는 조건을 따로 넣었다.

### 코드 예시 (Code)
```java
// 1) 비동기 작업 + 진행률: 상태 조회에 끝난 반응 수와 예상 시간을 함께 준다 (CodingService, 오늘 추가)
public AnalysisStatus status(long examId) {
    AnalysisStatus s = jobs.getOrDefault(examId, AnalysisStatus.NONE);
    AnalysisProgress p = progress.get(examId);
    if (!"RUNNING".equals(s.status()) || p == null) {
        return s;
    }
    return new AnalysisStatus("RUNNING", null, p.done(), p.total(),
            p.elapsedMs(System.currentTimeMillis()), p.expectedMs(msPerResponse));
}

// 반응을 10개씩 동시에 보내므로 전체 예상 시간 ≈ 묶음 수 × 반응 하나에 걸리는 시간
long expectedMs(long fallbackMs) {
    long per = averageMs() < 0 ? fallbackMs : averageMs();   // 끝난 반응이 없으면 최근 평균
    int rounds = (total + concurrency - 1) / concurrency;
    return rounds * per;
}
```

```python
# 2) 평가자-개선자: 평가는 규칙 코드가 하고, 위반이면 위반 내용을 붙여 한 번 다시 묻는다 (ai-server/app/coding.py)
def recheck_message(user: str, first: dict, issues: list[str]) -> str:
    shown = {k: first[k] for k in ("dq", "det", "fq", "pair", "cont", "p", "z", "sp", "s")}
    return "\n".join([
        user, "",
        "이전 답:", json.dumps(shown, ensure_ascii=False), "",
        "프로그램의 기호 조합 규칙 검사에서 다음 문제가 나왔습니다:",
        *[f"- {i}" for i in issues], "",
        "반응과 질문 단계를 다시 보고, 규칙에 맞게 판단해 전체 JSON을 다시 내세요. "
        "규칙에 맞추려고 수검자가 말하지 않은 기호를 새로 넣지는 마세요.",
    ])
```

```javascript
// 3) 상태 조회(폴링): 2초마다 상태를 보고, 진행 정보가 있으면 진행 창에 넘긴다 (CodingSection.js)
while (alive.current) {
  await new Promise((resolve) => setTimeout(resolve, 2000));
  const s = await api.analysisStatus(id);
  if (s.status === "FAILED") throw new Error(s.error);
  if (s.status === "DONE") { setDoc(await api.getAnalysis(id)); return; }
  if (s.total != null) setProgress({ ...s, receivedAt: Date.now() });
}
```

### 문제 해결 및 에러 (Troubleshooting / 헷갈린 점)
- **AI가 일하는 동안 화면에 아무것도 안 나와 오류로 오해할 수 있었다.** → 진행 창 추가(이슈 #59, PR #60).
    - 부호화는 끝난 반응 수를 셀 수 있어 실제 진행률을 보여 준다.
    - 보고서는 AI를 한 번 불러 서버도 진행률을 모른다. 최근 작성 시간으로 **예상**이라고 적고 보여 준다.
    - 예상 시간 기본값은 짐작하지 않고 실제 AI로 재서 정했다(부호화 반응당 11.0초·19.4초 → 15초, 보고서 22.1초 → 22초).
    - 진행률은 끝나기 전 99%를 넘지 않게 하고, 예상을 넘기면 "거의 끝났습니다"로 바꿨다.
- **반응을 10개씩 동시에 보내면 가장 느린 반응이 전체 시간을 정한다.** 평균으로 계산한 예상 시간보다 실제가 조금 길 수 있다.
- **"꺼진 옵션을 켜면 정확도가 오를까?"** → 이미 v5에서 켜 봤지만 같은 설정을 두 번 돌린 흔들림(고칠 칸 1.63~1.77) 안이었다. **60문항 한 번으로는 5% 안팎 차이를 가를 수 없다.** 작은 개선은 2~3번 돌려 평균을 낸다.
- **보고서 RAG 자료가 내 폴더에 없었다.** 로컬 브랜치가 develop보다 커밋 26개 뒤처져 있었다. → 커밋하지 않은 수정은 `git stash`로 보관하고 develop을 받았다. 어느 브랜치 기준인지 먼저 확인해야 한다.
- **보고서 RAG 자료는 조각 3개(약 3,100자)뿐이고 한 번에 3개를 가져와서, 사실상 통째로 넣는 것과 같았다.** 다루는 범위도 "통제와 스트레스 내성" 한 영역뿐이라 초안이 "해석 기준이 제공되지 않았다"고 썼다.
- **분석 진행 상태가 서버 메모리(Map)에만 있다.** 서버를 다시 켜면 진행 중이던 분석 상태가 사라진다. 사용자가 늘면 작업 큐나 DB에 상태를 저장해야 한다.

### 내일 공부할 내용 (Next)
- LangGraph로 지금 부호화 흐름(호출 → 규칙 검사 → 재질문)을 그래프로 옮기면 어떻게 되는지 그려 보기
- 내구성 실행(Temporal, AWS Step Functions)과 작업 큐(Celery 등)의 차이
- 결정인 단서(`cues`) 옵션을 같은 문항으로 2~3번 돌려 효과 다시 재기
- 보고서 RAG 자료가 영역별로 늘어날 때 청크 크기·검색 개수를 평가로 정하는 방법
