## [2026-12-10] 파이널 프로젝트: GitHub 협업 흐름, 계정·비밀번호 찾기 보안, 시드 데이터, API 운영 설계

### 오늘 배운 핵심 개념 (What I Learned)
#### GitHub 협업 흐름: 이슈 → 브랜치 → PR → 병합
```text
이슈 #4 만들기 ─▶ 브랜치 feature/4-demo-exams ─▶ 커밋 ─▶ PR #5 ("Closes #4") ─▶ 리뷰·병합 ─▶ 이슈 자동 닫힘
```
- **이슈 하나에 일 하나.** 브랜치 이름에 이슈 번호를 넣으면(`feature/<번호>-<내용>`) 어떤 일 때문에 만든 브랜치인지 바로 보인다.
- 커밋 메시지나 PR 본문에 `Closes #4`를 쓰면, PR이 병합될 때 그 이슈가 **자동으로 닫힌다.**
- 커밋 메시지 머리말 (Conventional Commits)
    - `feat:` 새 기능, `fix:` 버그 수정, `docs:` 문서, `chore:` 설정·잡일
- 일이 여러 개인데 같은 파일(예: `api.js`, `TopBar.js`)을 함께 고친다면, **이슈는 일마다 따로, PR은 하나로** 묶었다. PR을 나누면 공통 파일 병합 순서 때문에 충돌이 생기기 쉽다.
- GitHub CLI(`gh`)로 터미널에서 이슈·PR을 만들 수 있다. (`gh issue create`, `gh pr create`)

#### 이슈·PR 템플릿
- `.github/ISSUE_TEMPLATE/*.yml`: 이슈 양식 (작업 등록, 버그 신고 등). 입력 칸, 필수 여부, 예시 글씨(placeholder)를 정할 수 있다.
- `.github/pull_request_template.md`: PR을 열면 본문에 자동으로 채워지는 양식
- `config.yml`의 `blank_issues_enabled: false`: 양식 없는 빈 이슈를 막는다.
- 주의할 점
    - 템플릿은 **기본 브랜치(main)에 있어야** 보인다.
    - 템플릿의 `labels`는 저장소에 **그 라벨이 미리 있어야** 붙는다.
    - 양식의 `name`은 **3글자 이상**이어야 한다. (아래 Troubleshooting)
- 모든 템플릿에 "실제 개인정보·API 키를 적지 않았다" 필수 체크를 넣었다. 이슈는 팀원 모두가 보는 곳이라 민감 정보가 새기 쉽다.

#### 회원가입·로그인 (Spring Security 세션 방식)
- 이메일을 아이디로 쓴다. 저장 전 `trim().toLowerCase()`로 **정규화**한다. `A@x.com`과 `a@x.com`이 다른 계정이 되지 않게 한다.
- 비밀번호는 `PasswordEncoder`(bcrypt)로 암호화해서 저장한다. 비교는 `encoder.matches(입력값, 저장값)`.
- 관리자와 일반 이용자는 같은 `users` 표에 두고 **role**(`ADMIN`, `USER`)로 나눈다. 로그인할 때 role까지 확인해서, 관리자 계정으로 이용자 로그인이 통과하지 않게 했다.
- 로그인 성공 시 직접 세션에 인증 정보를 넣는다.
    - `SecurityContext`에 인증 정보 저장 → `SecurityContextRepository`로 세션에 저장
    - `req.changeSessionId()`: 로그인하면 **세션 ID를 새로 바꾼다.** 공격자가 미리 심어 둔 세션 ID를 그대로 쓰지 못하게 하는 것이다(세션 고정 공격 방지).
- 상태를 바꾸는 요청(POST 등)에는 **CSRF 토큰**이 필요하다. 쿠키 세션 방식은 다른 사이트에서 몰래 요청을 보내게 하는 공격(CSRF)에 약하기 때문이다.
    - 수업 때 배운 JWT 방식과의 차이: JWT는 매 요청에 토큰을 직접 붙이고, 세션 방식은 브라우저가 쿠키를 자동으로 보낸다.

#### 비밀번호 찾기의 보안 규칙
| 규칙 | 이유 |
|---|---|
| 가입하지 않은 이메일에도 **같은 응답**("가입한 이메일이면 보냈습니다") | 응답 차이로 어떤 이메일이 가입했는지 알아내는 것(계정 열거)을 막는다 |
| 같은 이메일은 **1분에 한 번** (넘으면 429) | 메일 폭탄, 남의 비밀번호를 계속 바꿔 버리는 장난을 막는다 |
| **메일을 먼저 보내고, 성공해야** 비밀번호를 바꾼다 | 메일이 실패했는데 비밀번호만 바뀌면 사용자가 로그인을 못 한다 |
| 임시 비밀번호는 `SecureRandom`으로, 헷갈리는 글자(0/O, 1/l/I) 제외 | `Random`은 예측 가능하다. 보안용 난수는 `SecureRandom` |
| 영문·숫자를 반드시 한 개씩 넣고 섞기(셔플) | 비밀번호 규칙(영문+숫자)을 항상 만족시키기 위해 |
| `temp_password = true`로 표시 → 로그인하면 **비밀번호 변경 화면으로** | 메일로 오간 비밀번호를 계속 쓰지 않게 한다 |
| 변경할 때 현재 비밀번호 확인, 같은 비밀번호 금지 | 로그인된 PC를 다른 사람이 쓰는 경우를 막는다 |

#### Spring Mail과 "없어도 되는 Bean"
- `spring-boot-starter-mail`을 추가하고, 메일 서버 정보는 **환경 변수로만** 받는다.
    - `SPRING_MAIL_HOST`, `SPRING_MAIL_PORT`, `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD`
    - Spring Boot는 환경 변수 `SPRING_MAIL_HOST`를 설정 `spring.mail.host`로 자동으로 바꿔 읽는다(relaxed binding).
    - Gmail은 계정 비밀번호가 아니라 **앱 비밀번호**를 쓴다.
- 메일 서버 설정이 없으면 `JavaMailSender` Bean이 만들어지지 않는다. 그래서 바로 주입받지 않고 `ObjectProvider<JavaMailSender>`로 받는다.
    - `sender.getIfAvailable()`: Bean이 있으면 꺼내고, 없으면 null
- 환경별로 다르게 동작시킨다 (`mail-log-fallback`)
    - 개발용(h2): 메일 서버가 없으면 임시 비밀번호를 **서버 로그**에 남긴다 → 메일 없이 개발 가능
    - 서비스용(mysql): 503 "지금은 메일을 보낼 수 없습니다"

#### Spring Profile과 설정
- `application.yml`을 `---`로 나눠 **프로필별 설정**을 둔다. 개발용(h2)에서만 시연 데이터를 넣고, 메일 로그 대체를 켠다.
- 값은 **설정 파일에 기본값**을 두고, 필요할 때만 **환경 변수로 덮어쓴다**: `${MAIL_FROM:}` (없으면 빈 값)
    - 코드를 고치지 않고 개발·서비스 환경마다 다른 값을 쓸 수 있다.

#### 시연 데이터 자동 넣기 (DemoDataSeeder)
- `ApplicationRunner`를 구현하면 **서버가 다 켜진 직후 한 번** `run()`이 실행된다.
- `@ConditionalOnProperty(inksight.demo-data=true)`: 설정이 켜진 환경(개발용)에서만 이 Bean을 만든다. 서비스 DB에 가짜 데이터가 들어가지 않는다.
- `ClassPathResource("data/demo-exams.json")`: `src/main/resources` 안의 파일을 읽는다. JSON → `List<DemoExam>`(record)로 변환.
- **멱등성(idempotent)**: 몇 번 실행해도 결과가 같게 만든다. 같은 코드의 데이터가 하나라도 있으면 넣지 않는다 → 서버를 다시 켜도 두 번 들어가지 않는다.
- 넣다가 실패해도 경고 로그만 남기고 서버는 켜지게 했다. 시연 데이터 때문에 서버 전체가 죽으면 안 되기 때문이다.
- 손으로 넣는 대신 서버가 넣게 하면, **저장소를 내려받은 누구의 컴퓨터에서나 같은 데이터**가 된다.

#### 최신 공지 1개 API
- Spring Data JPA 메서드 이름으로 쿼리 만들기: `findFirstByOrderByCreatedAtDescIdDesc()`
    - 작성 시각 내림차순, 같으면 id 내림차순으로 정렬해서 **첫 번째 하나**. 반환 타입은 `Optional<Notice>`
- 공지가 없으면 **204 No Content**로 응답한다. 프론트는 204면 띠를 안 그린다.
    - `notices.latest().map(ResponseEntity::ok).orElse(ResponseEntity.noContent().build())`

#### API 운영 설계 (API 명세서 작성하며 배운 것)
- **API 주소는 API 명세서에서, 요청·응답 값 이름은 테이블 정의서를 따라** 정한다. 문서끼리 이름이 달라지지 않게 한다.
- **계산할 수 있는 값은 저장하지 않는다.** 상태 표시(status)는 칸으로 두지 않고 응답할 때 계산한다. 따로 저장하면 원본 값과 서로 어긋날 수 있다.
- **오래 걸리는 작업은 작업 번호 방식(비동기)**
```text
POST /analysis           → 202 Accepted + job_id   (바로 응답, 뒤에서 처리)
GET  /analysis/status    → RUNNING 12/30 → DONE / FAILED
GET  /codings            → 결과 조회
```
    - 요청을 끝날 때까지 붙잡고 있으면 타임아웃, 새로고침 문제가 생긴다. 202는 "받았고 처리 중"이라는 뜻이다.
    - 여러 건은 동시에 몇 개씩(예: 5개) 나눠 요청해서 속도와 외부 API 제한을 맞춘다.
- **재시도 규칙**: 다시 해서 나아질 수 있는 실패만 다시 보낸다.
    - 재시도 O: 429(요청 많음), 5xx(서버 오류), 시간 초과, 형식 오류
    - 재시도 X: 400(잘못된 요청), 인증 실패, 거절 → 몇 번 보내도 같은 결과
    - 간격은 점점 늘린다(지수 백오프). 수업 때 배운 TIMEOUT(재시도 가능) vs AUTH_ERROR(재시도 불가)와 같은 원리.
- **사용량 제한**: 사용자별·검사별 하루 횟수를 넘으면 **429 Too Many Requests**. 외부 AI API 비용 폭주와 서비스 마비를 막는다.
- **타임아웃 값은 추측하지 말고 재서 정한다.** 응답 시간을 기록해 두고, "100번 중 99번이 끝나는 시간(p99)보다 조금 길게" 잡는다.
- **LLM이 스스로 말하는 확신도는 실제 정답률과 잘 맞지 않는다.** 기준값은 "확신도 구간별 실제 일치율"을 재서 정한다(보정, calibration).
- 외래키 CASCADE 여부(검사를 지우면 기록도 지울지)는 데이터의 수명이 같은지 보고 팀이 정한다.


### 코드 예시 (Code)
```java
// 1) 비밀번호 찾기: 같은 응답 + 1분 제한 + 메일 성공 후 변경
@Transactional
public void resetPassword(String email) {
    String id = normalize(email);
    Instant now = Instant.now();
    Instant last = lastReset.get(id);
    if (last != null && now.isBefore(last.plus(Duration.ofMinutes(1)))) {
        throw new ApiException(HttpStatus.TOO_MANY_REQUESTS, "1분에 한 번 보낼 수 있습니다.");
    }
    lastReset.put(id, now);
    AdminUser u = users.findByLoginId(id).orElse(null);
    if (u == null) return;                    // 가입 안 한 이메일도 컨트롤러는 같은 메시지로 응답

    String temp = tempPassword();             // SecureRandom
    mailer.sendTempPassword(id, temp);        // 실패하면 예외 → 아래로 안 내려감
    u.setPassword(encoder.encode(temp));
    u.setTempPassword(true);                  // 다음 로그인 때 변경 화면으로
}


// 2) 있을 수도, 없을 수도 있는 Bean
public PasswordMailer(ObjectProvider<JavaMailSender> sender, ...) { this.sender = sender; }

public void sendTempPassword(String to, String temp) {
    JavaMailSender mail = sender.getIfAvailable();
    if (mail == null) {
        if (logFallback) { log.warn("[개발용] 임시 비밀번호: {}", temp); return; }
        throw new ApiException(HttpStatus.SERVICE_UNAVAILABLE, "지금은 메일을 보낼 수 없습니다.");
    }
    ...
}


// 3) 서버가 켜질 때 한 번, 개발용에서만, 두 번 들어가지 않게
@Component
@ConditionalOnProperty(name = "inksight.demo-data", havingValue = "true")
public class DemoDataSeeder implements ApplicationRunner {
    @Override
    public void run(ApplicationArguments args) {
        List<DemoExam> list = readJson("data/demo-exams.json");
        if (list.stream().anyMatch(e -> examFiles.existsByClientCode(e.clientCode()))) {
            return;                           // 이미 있으면 넣지 않음 (멱등성)
        }
        ...
    }
}


// 4) 최신 공지 1개, 없으면 204
Optional<Notice> findFirstByOrderByCreatedAtDescIdDesc();

@GetMapping("/api/notices/latest")
public ResponseEntity<NoticeItem> latest() {
    return notices.latest().map(ResponseEntity::ok)
                  .orElse(ResponseEntity.noContent().build());
}
```

```yaml
# 5) 이슈 양식 (.github/ISSUE_TEMPLATE/1-task.yml)
name: 작업 등록                # 3글자 이상!
title: "[작업] "
labels: ["작업"]               # 저장소에 라벨이 있어야 붙는다
body:
  - type: textarea
    id: done
    attributes:
      label: 완료 조건
      placeholder: "- [ ] 새로고침해도 입력한 내용이 남아 있다"
    validations:
      required: true
```

### 문제 해결 및 에러 (Troubleshooting / 헷갈린 점)
- **이슈 템플릿 5개 중 1개만 보였다.**
    - 원인: 양식 `name`은 3글자 이상이어야 하는데 "작업, 버그, 논의, 문서"가 2글자였다. "변경 요청"만 통과했다.
    - 공식 형식 검사기(SchemaStore)로는 이 오류가 안 잡혔다. **GitHub 화면에서 그 파일을 직접 열어 보니** "Name is too short" 오류가 떠 있었다.
    - 해결: "작업 등록, 버그 신고, 논의 안건, 문서 작업"으로 바꿨다.
- **시연 데이터를 넣고 서버를 강제로 껐더니 리스트가 비었다.**
    - 원인: 검사 목록은 H2 DB, 검사 내용은 JSON 파일에 따로 저장한다. 파일은 즉시 디스크에 쓰이지만, H2는 변경을 잠깐 모았다가 쓴다. 강제 종료하면 **파일만 남고 DB의 마지막 변경은 사라져서** 둘이 어긋났다.
    - 해결: 다시 넣고, 서버가 켜질 때 자동으로 넣도록(`DemoDataSeeder`) 바꿨다. 개발 서버는 X 버튼 대신 **Ctrl+C**로 끈다.
    - 교훈: **저장소가 두 곳이면 한쪽만 남는 상황**을 생각해야 한다. 검사 내용도 DB로 옮기면 이 문제는 사라진다.
- **이슈 템플릿의 라벨이 안 붙었다** → 저장소에 "작업" 라벨이 없었다. 라벨을 먼저 만들어야 한다.
- **API 명세서에서 상태 코드를 너무 많이 "미정"으로 뒀다.** 근거가 있는 것(401 로그인 필요, 403 본인 검사만, 404 없음, 503 AI 서버 무응답)은 정하고, 정말 재 봐야 아는 값(타임아웃, 기준값)만 미정으로 남긴다.
- **이름 때문에 기능을 오해했다.** "부호 전체 확정"이 "한꺼번에 수락"으로 읽혀서 "부호 검토 완료 (구조적 요약 계산)"로 바꿨다. API 이름은 **실제로 하는 일**이 드러나게 짓는다.
- 코드를 보며 생각해 볼 점
    - 1분 제한 기록(`lastReset`)은 서버 **메모리(ConcurrentHashMap)** 에 있다. 서버를 재시작하면 지워지고, 서버를 여러 대 띄우면 서로 공유되지 않는다. 지금 규모에선 괜찮지만, 나중에 서버를 늘리면 DB나 Redis로 옮겨야 한다.
    - `signup()`의 `synchronized`도 서버 한 대 안에서만 동시 가입을 막는다. 여러 대일 때 같은 이메일 중복 가입은 **DB의 UNIQUE 제약**으로 막는 것이 확실하다.


### 내일 공부할 내용 (Next)
- 실제 메일 발송 시험: 팀이 정한 메일 계정과 SMTP 환경 변수로 확인
- MySQL 스키마에 `users.work`, `users.temp_password` 추가
- 로그인한 임상심리사가 **본인 검사만** 보게 하기 (`user_id` 필터)
- 저장소에 이슈 라벨 만들기, 노션 문서(테이블 정의서, API 명세서, 화면 목록)에 오늘 변경 반영
- 팀 결정: 관리자 가입 방식(환경 변수 관리자 키 vs 첫 관리자만 가입), 분석 작업 정보를 메모리에 둘지 표에 둘지
