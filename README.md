# 마음부적: 오늘의 걱정은 태우고 응원의 말은 간직하는 감정 일기

첫 발표를 앞두고 마음이 불안한 날에는 감정 하나를 고르고 몇 줄만 적어 보세요. 일기에 담긴 마음을 짚어 주는 답장이 도착합니다. 아직 남은 걱정은 화면 속 불꽃으로 태우고 내일 떠올리고 싶은 네 글자는 부적으로 간직할 수 있습니다.

이 저장소는 마음부적의 백엔드입니다. 일기와 소각 기록을 저장하고 AI 분석 결과를 부적과 주간 리포트에 연결합니다.

## 첫 발표를 앞둔 하루

| 1. 감정 선택 | 2. 일기 작성 | 3. 답장 확인 |
|:---:|:---:|:---:|
| <img src="docs/screens/emotion.png" width="240" alt="아홉 가지 표정으로 오늘의 감정을 고르는 화면"> | <img src="docs/screens/write.png" width="240" alt="첫 발표를 앞두고 동료가 건넨 말을 기록한 일기"> | <img src="docs/screens/analysis.png" width="240" alt="저장한 일기 위에 표시된 AI 답장과 한 줄 요약"> |
| 지금 마음에 가장 가까운 표정을 고릅니다. | 있었던 일과 그때의 마음을 적습니다. 사진도 첨부할 수 있습니다. | AI가 보낸 답장과 한 줄 요약을 원문과 함께 읽습니다. |

| 4. 감정 소각 | 5. 부적 저장 | 6. 주간 리포트 |
|:---:|:---:|:---:|
| <img src="docs/screens/burn.png" width="240" alt="여러 번 터치해 불꽃이 커진 감정 소각 화면"> | <img src="docs/screens/talisman.png" width="240" alt="마음평온 네 글자와 날짜가 적힌 부적"> | <img src="docs/screens/report.png" width="240" alt="한 주의 감정 분포와 기록 요약을 담은 리포트"> |
| 일기를 고르거나 걱정을 직접 적고 불꽃을 터치합니다. | 소각한 내용에 맞춰 받은 부적을 이미지로 저장합니다. | 지난 한 주에 자주 느낀 감정과 그날들의 이야기를 돌아봅니다. |

소각은 걱정을 떠나보내는 화면 속 활동입니다. 소각 기록은 나중에 다시 볼 수 있습니다.

> [마음부적 프론트엔드](https://github.com/IT-Cotato/13th-Maeum-Bujeok-FE)를 로컬에서 실행해 캡처했습니다. [홈 화면](docs/screens/home.png)을 포함한 모든 화면에 가상의 사용자와 예시 일기 및 모의 API 응답을 사용했습니다.

## 백엔드가 처리하는 세 가지 문제

### 1. AI를 쓰는 여섯 기능의 오류 처리

일기 답장과 주간 리포트는 응답 형식이 다르지만 같은 외부 API를 사용합니다. 각 기능은 필요한 입력과 응답 스키마를 정하고 공통 `AiGateway`가 OpenAI 호출과 오류 분류를 담당합니다. 요청 한도 초과(429)와 서버 오류(5xx)는 지정한 횟수 안에서 재시도합니다. 인증 오류(401)는 즉시 중단합니다.

| 기능 | AI 분석 또는 갱신을 시작하는 대표 요청 |
|---|---|
| 일기 분석 | `POST /api/diaries` 또는 본문이나 감정을 바꾼 `PATCH /api/diaries/{diaryId}` |
| 소각 분석 | `POST /api/burnings` |
| 사주 분석 | `POST /api/saju/analyses` |
| 홈 요약 | `GET /api/home/summary`에서 당일 요약이 없을 때 |
| 주간 리포트 | `POST /api/reports/weekly/generate` |
| 다음 주 흐름 | `POST /api/reports/next-week-flow` |

[AI 분석 흐름 설계 #7](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/7) / [OpenAI 공통 연동 #15](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/15)

### 2. 일기 저장과 분석 결과의 순서

일기를 저장한 직후 내용을 고치면 이전 버전의 답장이 뒤늦게 도착할 수 있습니다. 일기와 소각 기록은 저장이 확정된 뒤 별도 작업 스레드에서 분석합니다. 일기 본문이나 감정을 수정할 때는 `inputRevision`을 올립니다. 분석 결과를 저장할 때 이 값이 달라졌다면 이전 답장을 반영하지 않습니다.

일기 분석 상태는 `GET /api/diaries/{diaryId}/analysis`로 확인합니다. 당일 기록에 따른 홈 요약 갱신은 별도의 동기 작업입니다.

[일기 수정과 재분석 #21](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/21)

### 3. 부적을 받을 때 다시 기다리는 문제

소각 분석이 끝나면 부적 도안 13종 중 하나를 가리키는 번호와 네 글자 문구를 DB에 저장합니다. `POST /api/burnings/{burningId}/talisman`은 이 값을 읽어 부적을 발급합니다. 발급 단계의 추가 AI 호출은 **0회**입니다. 프론트엔드가 준비된 도안에 문구를 올려 이미지를 완성합니다.

분석이 진행 중이거나 이미 부적을 발급한 소각 기록에는 `409 Conflict`를 반환합니다. 같은 소각에서 부적을 두 번 만들지 않도록 분석 행에 잠금을 건 뒤 발급 여부를 확인합니다.

[소각 분석과 부적 발급 #37](https://github.com/IT-Cotato/13th-Maeum-Bujeok-BE/pull/37)

## 시스템 구성

Java 21과 Spring Boot 4.1.0으로 API를 제공합니다. Spring Data JPA로 MySQL에 기록과 분석 결과를 저장하고 OpenAI API로 응답을 생성합니다.

### 시스템 아키텍처

![마음부적 서비스 구성도. Spring Boot와 RDS MySQL, S3, 외부 서비스 연동 및 GitHub Actions를 통한 EC2 빌드와 실행 흐름](docs/architecture/maeum-runtime.png)

### 데이터베이스 ERD

![마음부적 데이터베이스 테이블 관계도](https://github.com/user-attachments/assets/f47bd7c5-2c43-4946-8497-b4a31d4a96d9)
