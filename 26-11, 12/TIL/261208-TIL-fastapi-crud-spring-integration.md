## [2026-12-08] FastAPI 요청 Body·응답·에러, PUT/PATCH, Spring ↔ FastAPI 연동

### 오늘 배운 핵심 개념 (What I Learned)
#### FastAPI 요청 흐름
```text
요청 → Uvicorn → FastAPI → 등록된 함수 실행
응답 ← Uvicorn ← FastAPI ← 함수의 반환값 (dict/객체 → JSON)
```
- Uvicorn: 포트를 열고 HTTP 요청을 받는 **서버**
- FastAPI: 경로 연결, 입력 검증, 응답 변환을 담당하는 **앱**

#### 요청 Body (03)
- 함수 인자의 타입이 **Pydantic 모델**이면 FastAPI는 그 값을 **요청 본문(JSON)** 에서 읽는다. (Spring의 `@RequestBody`)
- 한 함수에 Path, Body, Query를 함께 받을 수 있다.
    - `item_id: int` → URL `{item_id}`와 이름이 같으므로 **Path**
    - `item: ItemCreate` → Pydantic 모델이므로 **Body**
    - `notify: bool = False` → 둘 다 아니므로 **Query** (`?notify=true`)
- `Field(...)`로 값 규칙을 건다. 규칙을 어기면 함수가 실행되기 전에 **422**를 돌려준다.
    - `min_length`, `max_length`: 문자열 길이
    - `gt=0`: 0 초과, `ge=0`: 0 이상
    - `str | None = None`: 보내지 않아도 되는 선택 필드
        - `|`: "또는". 타입은 `str` 또는 `None` (None 허용)
        - `= None`: 기본값. 안 보내면 None이 들어가므로 **선택 필드**가 된다.
        - `= None`이 없으면 None을 보낼 수는 있지만 **반드시 보내야 하는 필수 필드**다.

| 파라미터 종류 | FastAPI가 판단하는 기준 | Spring |
|---|---|---|
| Path | URL `{}`에 같은 이름이 있음 | `@PathVariable` |
| Query | 단순 타입(int, str, bool)이고 경로에 없음 | `@RequestParam` |
| Body | Pydantic 모델 타입 | `@RequestBody` + DTO |
| Form / File | `Form()`, `File()`, `UploadFile` | `@RequestParam`, `@RequestPart MultipartFile` |

#### 응답 모델과 에러 (04)
- `response_model=UserResponse`: 함수가 무엇을 반환하든 **응답 모델에 정의된 필드만** 내보낸다.
    - `/unsafe-user`: dict를 그대로 반환해서 **password까지 노출**된다.
    - `/safe-user`: `UserResponse`에 password가 없으므로 응답에서 **빠진다.**
    - Spring에서 Entity를 그대로 반환하지 않고 **응답 DTO**를 따로 만들던 것과 같은 이유이다.
- `raise HTTPException(status_code=404, detail="...")`: 원하는 상태 코드와 메시지로 에러 응답을 보낸다.
    - Spring의 `throw new ResponseStatusException(HttpStatus.NOT_FOUND, "...")`와 같다.
    - 결과 JSON: `{"detail": "사용자를 찾을 수 없습니다."}`
- `find_user()`처럼 **"찾고, 없으면 404"를 함수 하나로 묶어 두면** 조회, 수정, 삭제에서 재사용할 수 있다. (Spring의 `findById().orElseThrow()` 패턴)

#### PUT과 PATCH (05)
| | PUT | PATCH |
|---|---|---|
| 의미 | 자원 **전체 교체** | 자원 **일부만 수정** |
| 요청 모델 | `TaskReplace`: title·priority·completed 필수, description 선택 | `TaskUpdate`: 모든 필드가 선택 (`None` 기본값) |
| 안 보낸 필드 | 필수 필드면 422, 선택 필드(description)면 **None으로 바뀜** | 기존 값 유지 |
| 핵심 코드 | `TaskResponse(id=task_id, **request.model_dump())` | `task.model_copy(update=request.model_dump(exclude_unset=True))` |

- `**request.model_dump()`: 객체를 dict로 바꾼 뒤 `**`로 펼쳐서 키워드 인자로 넘긴다.
    - `TaskResponse(id=1, title="...", priority="high", ...)`와 같다.
- `model_dump(exclude_unset=True)`: **요청에 실제로 들어온 필드만** dict로 만든다.
    - `{"completed": true}`만 보내면 → `{"completed": True}` (title 등은 아예 없음)
    - 그냥 `model_dump()`이면 → `{"title": None, ..., "completed": True}`가 되어 기존 값을 None으로 덮어쓴다.
- `model_copy(update={...})`: 기존 객체를 복사하면서 **dict에 있는 필드만 바꾼** 새 객체를 만든다.
- **"안 보냄"과 "null을 보냄"은 다르다.**
    - 안 보냄 → `exclude_unset=True`로 제외되어 기존 값 유지
    - `"title": null`을 보냄 → 들어온 값이므로 dict에 남는다. 제목을 없앨 수는 없으니 직접 검사해서 422를 보낸다.
    - `description`은 원래 비워도 되는 값이라 null 검사 목록에서 뺐다.
- `Literal["low", "normal", "high"]`: 세 값 중 하나만 허용한다. (Java의 enum 역할)

#### 파일 서비스 (06 FastAPI, 포트 8002)
- 파일은 JSON이 아니라 **multipart/form-data**로 보낸다.
    - `file: Annotated[UploadFile, File()]`: 업로드 파일
    - `description: Annotated[str, Form(min_length=1, max_length=100)]`: 같이 보내는 텍스트 칸
- `async def` + `await file.read(...)`: 파일 읽기는 기다리는 작업이라 비동기로 처리한다.
- `UPLOAD_DIR.mkdir(exist_ok=True)`: 폴더를 만든다. `exist_ok=True`면 이미 있어도 에러 없이 넘어간다.
- 저장 구조: 실제 파일(`{uuid}.txt`)과 정보 파일(`{uuid}.json`)을 **한 쌍**으로 저장한다.
    - 원래 파일명 대신 **uuid로 저장** → 같은 이름의 파일이 서로 덮어쓰지 않고, 이상한 파일명으로 인한 문제를 막는다.
    - 정보 JSON은 DB 대신 쓰는 간단한 저장소이다. 실무에서는 이 정보는 DB에, 파일은 S3 같은 저장소에 둔다.
- `FileInfo.model_validate_json(문자열)`: JSON 문자열을 읽어 검사하고 객체로 바꾼다. (지난번 `model_validate`는 dict → 객체)
- `FileResponse(path, media_type=..., filename=원래이름)`: 파일을 내려받게 한다. 저장 이름은 uuid여도 사용자는 원래 이름으로 받는다.
- 상태 코드 정리

| 코드 | 뜻 | 오늘 쓰인 곳 |
|---|---|---|
| 201 Created | 생성됨 | 업로드 성공 (`status_code=201`) |
| 204 No Content | 성공, 본문 없음 | 삭제 성공 |
| 404 Not Found | 없음 | 없는 파일 ID |
| 413 Content Too Large | 너무 큼 | 1MB 초과 |
| 415 Unsupported Media Type | 지원 안 하는 형식 | txt/pdf가 아니거나 확장자와 형식이 다름 |
| 422 Unprocessable Entity | 입력 규칙 위반 | Field 규칙 위반, PATCH의 null |
| 502 Bad Gateway | 뒤쪽 서버가 이상한 응답 | Spring: FastAPI 응답 실패 |
| 503 Service Unavailable | 뒤쪽 서버를 쓸 수 없음 | Spring: FastAPI가 꺼져 있음 |

#### Spring ↔ FastAPI 연동 (06 spring_app, 포트 8080)
```text
브라우저(index.html)
   │  fetch("/api/files")
   ▼
Spring (8080) FileBridgeController     ← 사용자가 만나는 입구
   │  FastApiFileClient (RestClient로 HTTP 요청)
   ▼
FastAPI (8002) /api/v1/files            ← 실제 파일 처리
```
- Spring은 Python 함수를 직접 실행하지 않는다. **HTTP 요청으로 FastAPI를 호출**한다. (다른 회사 API를 부르는 것과 똑같은 방식)
- `application.yaml`에 FastAPI 주소를 적고 `@Value("${fastapi.url}")`로 주입한다. 주소가 바뀌어도 코드를 고치지 않는다.
- `RestClient`: Spring에서 HTTP 요청을 보내는 도구
    - `.get().uri("/api/v1/files").retrieve().body(FileInfo[].class)`: JSON 배열 → `FileInfo[]`
    - `.toBodilessEntity()`: 204처럼 본문이 없는 응답을 받을 때
    - `.toEntity(byte[].class)`: 파일처럼 바이트 그대로 받을 때
- **이름 규칙 차이 맞추기**: Python은 `original_name`(snake_case), Java는 `originalName`(camelCase)
    - `@JsonAlias("original_name") String originalName`으로 JSON 이름과 Java 필드를 연결한다.
- 파일 전달: Spring이 받은 `MultipartFile`을 다시 multipart 본문으로 만들어 FastAPI에 보낸다. 이때 `body.add("file", ...)`, `body.add("description", ...)`의 **이름은 FastAPI 함수의 인자 이름과 같아야** 한다.
- 에러 번역: FastAPI의 에러를 Spring이 사용자용 에러로 바꿔서 돌려준다.
    - `RestClientResponseException`: FastAPI가 **응답은 했지만** 4xx/5xx → 그 상태 코드를 그대로 전달 (`FASTAPI_REJECTED`)
    - `RestClientException`: FastAPI에 **연결 자체가 안 됨** → 503 (`FASTAPI_UNAVAILABLE`)
    - `@ExceptionHandler`를 컨트롤러에 두면 메서드마다 try-catch를 쓰지 않아도 된다.
- `uploads/`에 `spring 업로드 확인`이라는 설명의 `sample.txt`가 저장되어 있다. **Spring을 거친 업로드가 FastAPI까지 정상 도착한 것을 확인했다.**

#### AI 연동 준비 (06 ai, 포트 8003)
- 파일 연동과 같은 구조로, Spring이 질문을 받아 FastAPI AI 서버(8003)에 전달한다.
- `FastApiAiClient`: 연결 대기 3초, 응답 대기 **90초**로 설정했다. LLM 답변은 오래 걸릴 수 있기 때문이다.
- `AiQuestion(@NotBlank @Size(max = 1000) String question)`: 빈 질문은 **Spring에서 먼저 400**으로 막는다. FastAPI에 직접 보내면 FastAPI가 422로 막는다. (입구와 안쪽 둘 다 검사)
- `/conversations/{id}/answers`: 대화 ID(`student-a`, `student-b`)별로 기억을 나눈다. 지난주의 `thread_id`와 같은 개념이다.
- 아직 `AiController`에 엔드포인트 메서드가 없고, `FastApiAiClient`에도 요청 메서드가 없다. AI FastAPI 서버 코드도 아직 없다. → 이어서 진행


### 코드 예시 (Code)
```python
# 1) Path + Body + Query를 한 번에
class ItemCreate(BaseModel):
    name: str = Field(min_length=1, max_length=50)
    price: float = Field(gt=0)
    tax: float | None = Field(default=None, ge=0)

@app.put("/items/{item_id}")
def update_item(item_id: int, item: ItemCreate, notify: bool = False):
    return {"item_id": item_id, "item": item, "notify": notify}


# 2) 응답 모델로 민감 정보 숨기기 + 404
class UserResponse(BaseModel):          # password 없음
    id: int
    username: str
    display_name: str

@app.get("/users/{user_id}", response_model=UserResponse)
def get_user(user_id: int):
    user = users.get(user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="사용자를 찾을 수 없습니다.")
    return user                          # password가 있어도 응답에서 빠짐


# 3) PUT(전체 교체) vs PATCH(일부 수정)
@app.put("/tasks/{task_id}", response_model=TaskResponse)
def replace_task(task_id: int, request: TaskReplace):
    find_task(task_id)
    replaced = TaskResponse(id=task_id, **request.model_dump())
    tasks[task_id] = replaced
    return replaced

@app.patch("/tasks/{task_id}", response_model=TaskResponse)
def update_task(task_id: int, request: TaskUpdate):
    task = find_task(task_id)
    changed = request.model_dump(exclude_unset=True)   # 보낸 필드만
    for field in ("title", "priority", "completed"):   # 직접 보낸 null 막기
        if field in changed and changed[field] is None:
            raise HTTPException(status_code=422, detail=f"{field}에는 null을 보낼 수 없습니다!")
    updated = task.model_copy(update=changed)          # 그 필드만 덮어쓰기
    tasks[task_id] = updated
    return updated


# 4) 파일 목록: .json 정보 파일만 읽어 FileInfo 리스트로 반환
@app.get("/api/v1/files", response_model=list[FileInfo])
def list_files():
    files = []
    for filename in sorted(os.listdir(UPLOAD_DIR)):
        if filename.endswith(".json"):
            path = UPLOAD_DIR / filename
            files.append(FileInfo.model_validate_json(path.read_text(encoding="utf-8")))
    return files                                       # for 바깥
```

```powershell
# FastAPI (12_ai-agent 폴더에서)
python -m uvicorn 12_fastapi.06_spring_integration.fastapi.main:app --reload --port 8002

# Spring
Set-Location .\12_fastapi\06_spring_integration\spring_app\
.\gradlew.bat bootRun
```

```java
// 5) Spring에서 FastAPI 호출
public FileInfo[] listFiles() {
    return restClient.get()
            .uri("/api/v1/files")
            .retrieve()
            .body(FileInfo[].class);     // JSON 배열 → Java 배열
}

public record FileInfo(
        String id,
        @JsonAlias("original_name") String originalName,   // snake_case ↔ camelCase
        long size,
        String description
) {}
```

### 문제 해결 및 에러 (Troubleshooting / 헷갈린 점)
- **파일이 2개인데 목록에 1개만 나옴** → `return files`가 `for` 안쪽에 들어가 첫 반복에서 함수가 끝났다. `for`와 같은 들여쓰기로 옮겨서 해결.
- **PUT에서 필드를 빼고 보냈더니 null이 됨** → PUT은 전체 교체라서 선택 필드(description)는 기본값 None으로 바뀐다. 필수 필드(title 등)를 빼면 null이 아니라 422가 난다.
- **PATCH에서 `model_dump()`만 쓰면 안 된다.** 안 보낸 필드가 None으로 채워져 기존 값을 지운다. 반드시 `exclude_unset=True`를 쓴다.
- **`response_model`이 없으면 dict 전체가 응답으로 나간다.** 비밀번호 같은 값은 반환 dict에서 빼거나 응답 모델로 걸러야 한다.
- **Spring의 RestClient 예외 구분**
    - FastAPI가 꺼져 있음 → `RestClientException` → 503
    - FastAPI가 404/415/413 응답 → `RestClientResponseException` → 상태 코드 전달
    - `RestClientResponseException`이 `RestClientException`의 자식이라, 둘 다 있으면 더 구체적인 쪽이 먼저 잡힌다.
- **Python ↔ Java JSON 이름 불일치**: `@JsonAlias`가 없으면 `originalName`이 null로 들어온다. 에러가 나지 않아서 놓치기 쉽다.
- 포트가 서버마다 다르다: Spring 8080, 파일 FastAPI 8002, AI FastAPI 8003. `application.yaml`의 주소와 uvicorn 실행 포트(`--port 8002`)가 맞아야 한다.
- 내 코드에서 확인한 것
    - `delete_file()`의 에러 메시지만 `"파일을 찾을 수 없습니다!!!"`로 다른 곳(`"...없습니다."`)과 다르다. 사소하지만 맞춰 두면 좋다.
    - `list_files`, `delete_file`에는 `tags=["files"]`가 없어서 `/docs`에서 다른 그룹(default)에 표시된다.
    - `delete_file()`은 `status_code=204`를 데코레이터에 이미 적었으므로 `return None`만 해도 된다. `Response(status_code=204)`를 직접 반환해도 동작은 같다.
    - `AiController`, `FastApiAiClient`에 아직 쓰이지 않는 import가 많다(`Valid`, `Pattern`, `PathVariable`, `MediaType` 등). AI 엔드포인트를 작성하면서 사용하게 될 것들이다.


### 내일 공부할 내용 (Next)
- AI FastAPI 서버(8003) 작성: `POST /api/v1/ai/answers`, 대화 ID별 기억 (`/conversations/{id}/answers`)
- `AiController`의 엔드포인트와 `FastApiAiClient`의 요청 메서드 완성
- `ai-api-test.http`로 확인: 정상 답변, 공백 질문(400/422), FastAPI 종료 시 503, RAG 근거 파일명, 대화 A/B 기억 분리
