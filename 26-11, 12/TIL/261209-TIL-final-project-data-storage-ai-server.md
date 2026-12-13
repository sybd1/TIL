## [2026-12-09] 파이널 프로젝트: 데이터 저장 위치와 개인정보, AI 서버 분리, 데이터 플라이휠

### 오늘 배운 핵심 개념 (What I Learned)
#### "로컬 저장"은 백엔드가 어디서 도느냐에 따라 달라진다
- 저장은 **브라우저가 아니라 백엔드가 실행되는 컴퓨터**에서 일어난다.
    - 개발 중: 백엔드를 내 PC에서 실행 → 내 PC의 `data` 폴더에 저장 → "로컬 저장"처럼 보임
    - AWS 배포 후: 모든 이용자의 기록이 **서버 디스크 한곳**에 모임
```text
이용자 A의 브라우저 ─┐
이용자 B의 브라우저 ─┼─▶ AWS 서버(백엔드) ─▶ 서버 디스크 / DB
이용자 C의 브라우저 ─┘
```
- **개발 환경에서 보이는 모습이 배포 후에도 같다고 가정하면 안 된다.** "데이터가 실제로 어느 컴퓨터에 쌓이는가"를 배포 기준으로 다시 확인해야 한다.

#### 저장 위치 후보 비교
| 방식 | 장점 | 단점 |
|---|---|---|
| 각자 PC에 설치 (로컬 파일) | 데이터가 PC 밖으로 안 나감 | PC마다 Java·Node 설치와 업데이트, **API 키를 PC마다 둬야 해서 유출 위험** |
| 브라우저 저장소 (IndexedDB) | 설치 없음, 서버에 기록 없음 | 아래 표 참고 |
| **서버 DB (선택)** | 설치 없음, 어느 PC에서나 내 기록, 백업 한곳, API 키는 서버에만, 대시보드 바로 가능 | 서버가 털리면 한 번에 유출 → 로그인·이름 미저장·암호화로 대응 |

#### IndexedDB를 쓰지 않은 이유
- IndexedDB: 브라우저 안에 들어 있는 작은 DB. 웹사이트가 이용자 PC에 데이터를 저장할 수 있다.

| 구분 | 문제 |
|---|---|
| 보안 | 브라우저는 IndexedDB를 **암호화하지 않는다.** 같은 PC 사용자는 개발자 도구(F12)로 볼 수 있다. 병원 공용 PC면 특히 위험 |
| 보안 | **XSS**(사이트에 악성 스크립트가 들어오는 공격)가 생기면 저장된 기록을 전부 읽힌다 |
| 보안 | 다른 PC로 옮기려면 백업 파일이 필요하고, 이 파일이 USB·메일로 돌아다니며 유출될 수 있다 |
| 손실 | 브라우저 기록 삭제, 시크릿 창, 디스크 부족이면 사라진다. 다른 PC·브라우저·주소에서는 안 보인다 |
| 개발 | 저장 코드를 백엔드에서 프론트로 옮겨야 해서 수정량이 크다 |
- 암호화를 넣을 수는 있지만, 비밀번호를 잊으면 서버에 아무것도 없으니 **복구할 방법이 없다.**
- **저장 위치를 나누는 것만이 보안은 아니다.** 서버 한 곳의 위험을 없애는 대신 PC 한 대 한 대가 약한 고리가 된다.

#### 서버에 모으되 지키는 방법
| 위험 | 대응 | 관련 개념 |
|---|---|---|
| 기록으로 사람을 알아냄 | **애초에 이름을 받지도 저장하지도 않는다.** 코드(C-0001)만 쓴다 | 데이터 최소화, 가명처리 |
| 원문에 실명이 섞임 | AI로 보내기 전, 기록 저장 전에 실명·기관·연락처를 `[이름]`, `[기관]`, `[연락처]`로 바꾼다 | 마스킹 |
| 다른 이용자가 내 기록을 봄 | 모든 API를 로그인한 사람의 `user_id`로 거른다. **화면이 아니라 서버에서** 막는다 | 인가(Authorization), 행 단위 접근 제어 |
| 관리자가 남의 기록을 봄 | 관리자는 공지·문의·계정·대시보드만 관리 | 최소 권한 원칙 |
| 서버·DB 유출 | HTTPS, DB 저장 암호화, 자동 백업, 접속 IP 제한 | |
| 비밀번호·API 키 유출 | 비밀번호는 bcrypt, DB 비밀번호와 API 키는 **환경 변수**로만 받음 | 비밀 정보는 코드·파일에 쓰지 않음 |
- **가장 확실한 보호는 처음부터 저장하지 않는 것**이다. 유출되어도 누구의 기록인지 알 수 없다.
- 대가: 이름을 저장하지 않으니 "내담자 이름과 같은 글자 찾기" 방식의 자동 마스킹은 못 쓴다. 호칭 패턴("○○ 선생님") + 검사자 체크 + 사람 확인으로 보완한다.

#### 로그는 "누가"가 있어야 지표가 된다
- 기존 `accuracy-log.jsonl`(파일 로그)에는 누가 남긴 기록인지 칸이 없었다.
    - 전체 일치율은 계산할 수 있다.
    - 하지만 이용자별 정확도, 한 사람이 기록을 너무 많이 남겼는지, 팀 테스트 기록 걸러내기는 할 수 없다.
- **IP로는 사람을 구분할 수 없다.** 병원 PC들은 같은 IP로 나가는 경우가 많고, IP 자체도 개인정보로 볼 수 있다.
- 해결: 파일 대신 **DB 표 `ai_feedback`에 `user_id`와 함께** 저장 → SQL로 바로 집계 (`GROUP BY user_id`)
- JSONL(줄마다 JSON 하나)은 간단히 쌓기엔 좋지만, 조건 검색·집계·사람별 분석이 필요하면 DB 표가 낫다.

#### DB 설계 결정
- 최종 표 7개: `users`, `notice`, `request`, `file`, `exam_content`, `ai_feedback`, `exam_timing`
- **검사 내용은 JSON 한 칸**(`exam_content.document`)에 둔다.
    - 기존 코드의 검사 문서 구조를 그대로 옮길 수 있어서 수정이 가장 적다.
    - 대신 JSON 안의 값으로 검색·집계하기는 불편하다. 집계가 필요한 값(정확도, 시간)은 별도 표로 뺐다.
    - MySQL의 JSON 타입 칸, JPA에서는 문자열이나 변환기(AttributeConverter)로 다룬다.
- **`ai_feedback`, `exam_timing`은 외래키로 묶지 않는다.**
    - 외래키로 묶으면 검사를 지울 때 같이 지워지거나(CASCADE) 삭제가 막힌다.
    - 통계 기록은 원본 검사를 지워도 남아야 하므로 일부러 느슨하게 연결했다.
    - 외래키는 "항상 붙여야 하는 것"이 아니라, **두 데이터의 수명이 같은지**를 보고 정한다.
- **서버 시간대**: AWS 기본값은 UTC라 그대로 두면 기록 시각이 **9시간 어긋난다.** `Asia/Seoul`로 맞춘다. (JVM `-Duser.timezone`, MySQL `time_zone`, `spring.jackson.time-zone` 등)

#### 계정 방식: 관리자 키
- 일반 이용자(임상심리사)는 회원가입 즉시 사용한다.
- 관리자는 가입할 때 **서버 환경 변수에 지정한 관리자 키**를 맞게 입력해야 만들 수 있다.
    - 아무나 관리자로 가입하는 것을 막는다. 키는 코드에 쓰지 않고 환경 변수로만 둔다.
- 역할(Role)로 권한을 나눈다: `ADMIN`, `CLINICIAN` → Spring Security에서 URL별 권한 설정

#### AI 호출을 Python(FastAPI) 서버로 분리
```text
브라우저(Next.js) ──▶ Spring Boot ──(내부 호출)──▶ Python AI 서버(FastAPI) ──▶ LLM API
                         │
                         └──▶ MySQL (저장은 Spring만)
```
| 어디서 | 하는 일 |
|---|---|
| Spring Boot | 로그인·권한, 화면용 API, 규칙 계산, 결과 검증, **DB 저장** |
| Python AI 서버 | 프롬프트 파일과 버전, LLM 호출, 마스킹, AI 출력 JSON 형식 검사, 정답 세트 시험 |

- 처음(12/07)에는 "API를 한 번 부르는 구조라 Python 서버가 필요 없다"며 Spring에서 직접 호출하기로 했었다.
- **실무에서 서버를 나누는 기준은 코드 양이 아니라 "누가 맡고 어떻게 운영하는가"이다.**
    - AI 담당이 따로 있다
    - Python 전용 도구(LangChain, 평가 도구 등)가 필요하다
    - AI 쪽을 자주 고친다 (Spring을 다시 배포하지 않고 AI 서버만 바꿀 수 있음)
- 나누면 생기는 문제와 대응
    - 서버가 하나 늘어남 → 같은 AWS 서버에 **Docker Compose**로 함께 띄운다.
    - 고장 지점이 늘어남 → Spring에 **타임아웃**을 두고, 실패하면 사용자에게 "잠시 후 다시 시도"를 보여준다. (수업 06의 503 처리와 같음)
    - 민감한 원문이 지나가는 곳이 늘어남 → AI 서버는 **외부에 열지 않고 Spring만** 부를 수 있게 한다. AI 서버 로그에 원문을 남기지 않는다.
    - 데이터 일관성 → **DB는 Spring만 만진다.** AI 서버는 결과만 돌려준다.
    - **API 키는 AI 서버의 환경 변수에만** 둔다. Spring과 브라우저는 키를 모른다.
- 개발 중에는 AI 서버를 켜지 않아도 Spring이 **더미 응답**으로 동작하게 둔다. 다른 팀원이 AI 서버 없이도 개발할 수 있다.
- LLM 호출에 쓸 기능
    - **구조화된 출력(Structured Output)**: 허용된 값(enum)만 나오도록 형식을 강제한다. (수업의 `with_structured_output`, Pydantic `Literal`과 같은 원리)
    - **프롬프트 캐싱**: 매번 똑같이 보내는 긴 규칙 문서의 비용·시간을 줄인다.

#### 데이터 플라이휠 (AI 개선 순환)
```text
이용자가 AI 결과를 [수락] / [고쳐서 확정]
   → ai_feedback에 AI 값과 확정 값이 쌓임
   → 많이 틀리는 항목 분석
   → 프롬프트 보강, 고친 사례를 few-shot 예시로 추가
   → 정답 세트로 다시 평가해서 점수가 안 떨어졌는지 확인
   → 배포 → 다시 사용
```
- 기록에 **모델 이름과 프롬프트 버전**을 함께 남겨야, 버전별로 정확도를 비교할 수 있다.
- **수락률 ≠ 진짜 정확도.** 틀린 답도 그냥 수락할 수 있다. 고정된 정답 세트 평가와 같이 본다. (LangSmith Dataset/Experiment와 같은 원리)
- 이용자가 고친 값도 항상 정답은 아니다. 정답 세트나 few-shot에 넣기 전에 전문가가 확인한다.
- 규칙으로 정할 수 있는 것(표 조회, 계산)은 AI가 아니라 **코드로** 처리한다.

#### 효과 측정
- 시간은 **자동 측정**(단계별 시각을 `exam_timing`에 기록)과 **설문**을 함께 쓴다. 설문에 검사 번호를 적게 해서 실제 기록과 연결한다.
- 서비스 사용 전/후를 비교할 때
    - 같은 사람이 같은 문제를 다시 풀면 **학습 효과**가 섞인다.
    - 다른 사람끼리 비교하면 **개인차**가 섞인다.
    - 그래서 **교차 설계**(사람과 문제 순서를 바꿔 가며 비교)를 쓴다.

### 코드 예시 (Code)
```java
// 1) 본인 기록만 조회: 화면이 아니라 서버에서 user_id로 거른다
@GetMapping("/api/exams")
public List<ExamSummary> myExams(@AuthenticationPrincipal LoginUser user) {
    return examService.findByUserId(user.getId());
}

@GetMapping("/api/exams/{id}")
public ExamDetail getExam(@PathVariable Long id, @AuthenticationPrincipal LoginUser user) {
    Exam exam = examRepository.findById(id).orElseThrow(NotFoundException::new);
    if (!exam.getUserId().equals(user.getId())) {
        throw new NotFoundException();   // 남의 기록이면 "없다"고 응답 (존재 여부도 숨김)
    }
    return ExamDetail.from(exam);
}
```

```python
# 2) Python AI 서버: Spring만 부르는 내부 API, 출력 형식은 Pydantic으로 검사
from typing import Literal
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI(title="AI Server")

class SuggestRequest(BaseModel):
    response_text: str = Field(min_length=1, max_length=2000)

class SuggestResponse(BaseModel):
    code: str
    reason: str
    confidence: Literal["low", "medium", "high"]
    masked_text: str          # 가린 원문을 돌려주고, 저장은 Spring이 한다
    model: str
    prompt_version: str

@app.post("/internal/v1/suggest", response_model=SuggestResponse)
def suggest(req: SuggestRequest):
    masked = mask_names(req.response_text)     # LLM에 보내기 전에 가리기
    ...
```

```yaml
# 3) 비밀 정보와 시간대는 환경 변수·설정으로
spring:
  datasource:
    password: ${DB_PASSWORD}       # 파일에 직접 쓰지 않는다
  jackson:
    time-zone: Asia/Seoul
admin:
  signup-key: ${ADMIN_SIGNUP_KEY}
ai-server:
  url: ${AI_SERVER_URL:http://localhost:8000}
```

### 문제 해결 및 에러 (Troubleshooting / 헷갈린 점)
- **"로컬 저장"이라고 생각했는데 배포하면 서버 저장이었다.** 개발 중에는 백엔드가 내 PC에서 돌아서 착각했다. → 배포 구조 기준으로 저장 위치를 다시 확인하고 서버 DB로 바꿨다.
- **로그인이 없어서 모든 이용자가 모든 기록을 볼 수 있었다.** → 이용자도 로그인하고, 서버에서 `user_id`로 거른다.
- **파일 로그에 "누가"가 없어서 이용자별 지표를 못 냈다.** → DB 표로 옮기고 `user_id`를 추가했다.
- **앞선 결정이 바뀌었다(12/07 Spring 직접 호출 → 12/09 Python 서버 분리).** 담당자가 쓰려는 언어를 확인하지 않고 "효율"만 보고 정했었다. → 구조를 바꾸는 결정은 **맡을 사람에게 먼저 묻는다.**
- **문서 간 "확인 필요"가 "확정"처럼 옮겨졌다.** 다른 문서의 문구를 가져오면서 미정이던 내용을 정해진 것처럼 썼다. → 옮길 때도 상태(확정/제안/미정)를 그대로 유지한다.
- **"고쳤다"고 보고했는데 일부만 반영되어 있었다.** → 실제로 반영한 곳과 준비만 한 곳을 나눠서 말한다.
- 이전 날 메모: Git Bash의 curl로 한글 JSON을 보내면 인코딩이 깨져 400이 난다. Avast가 HTTPS를 가로채서 Gradle 다운로드 시 `-Djavax.net.ssl.trustStoreType=Windows-ROOT`가 필요했다.

### 내일 공부할 내용 (Next)
- 팀 회의: 저장 방식 변경, 소속 기관 칸 여부, Python·FastAPI 버전과 배포 방식 확정
- Spring ↔ AI 서버 요청·응답 형식을 API 명세서에 정하기
- 코드: 이용자 로그인과 `user_id` 필터, `client_name` 삭제, 검사 내용을 DB로 이동, `ai_feedback`·`exam_timing` 표, 서버 시간대 설정
- Python AI 서버 만들기, Spring의 더미 AI 호출을 실제 AI 서버 호출로 바꾸기
- AWS에서 로그·지표 확인 방법(CloudWatch 등) 알아보기, 입력 길이 제한과 프롬프트 인젝션 방지
