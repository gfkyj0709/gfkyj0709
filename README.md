# 권영진 (Kwon Youngjin)

**Java · Spring Backend Engineer** — 실시간 판정, 대용량 이벤트 처리, 데이터 정합성

8년 5개월간 Java/Spring으로 금융·결제 도메인 백엔드를 만들어 왔습니다.
지금은 결제 시점의 이상거래탐지(FDS)와 정산 데이터 정합성 문제를 다루고 있고,
회사 밖에서는 배운 것을 직접 구현해 보는 쪽으로 정리하고 있습니다.

---

## 주요 프로젝트

### 🧩 [fds-system](https://github.com/gfkyj0709/fds-system)
**Java 21 · Spring Boot · Kafka · Redis · PostgreSQL**

DB에 정의한 룰을 메모리에서 평가해 결제 승인/차단을 즉시 판정하는 FDS 룰 엔진.
사람이 읽는 수식(`고액금액체크 >= 1000000`)을 후위 표기식으로 변환해 스택으로 계산하고,
팩트(Payload/SpEL·Redis·SQL)를 전략 패턴으로 라우팅합니다. 판정은 동기로, 적재는 Kafka로 분리.

`룰 엔진` `전략 패턴` `Postfix 변환` `Kafka` `Redis TTL 카운터`

### 🏛 [fds-platform](https://github.com/gfkyj0709/fds-platform)
**Java 21 · Spring Boot · 멀티모듈 아키텍처 문서**

결제 직전 리스크를 700ms 안에 판정하는 리스크 결정 플랫폼 설계.
설계 문서 9종 + ADR 4종과, 그 설계를 검증하는 멀티모듈 스켈레톤(룰/정책 엔진, 결정 API, 타임아웃 폴백)으로 구성됩니다.

`아키텍처 설계` `ADR` `위협 모델링` `Hard Rule + Score Rule` `타임아웃 폴백`

### 📚 [ai-learning-2026](https://github.com/gfkyj0709/ai-learning-2026)
**Spring AI · RAG · Agent · Docker · CI/CD**

2026년 AI 엔지니어링 학습 기록. 로컬 LLM(Ollama) 연동에서 시작해
Spring Cloud MSA, Qdrant 기반 RAG, FDS 도메인 Agent까지 단계별로 구현하고 트러블슈팅을 남겼습니다.

`Spring AI` `RAG` `Qdrant` `LangChain4j` `Blue/Green 배포`

### 💬 [talkcoach](https://github.com/gfkyj0709/talkcoach)
**Kotlin · Jetpack Compose · Room(SQLCipher) · Android Keystore**

카카오톡 대화를 분석해 답장을 제안하는 Android 앱.
외부로 보내기 전에 기기 안에서 개인정보 6종을 마스킹하고, AI 호출은 사용자가 넣은 키(BYOK)로만 나갑니다.
DB는 SQLCipher로 암호화하고 패스프레이즈·API 키는 Android Keystore로 감쌉니다.

`Compose` `개인정보 마스킹` `BYOK` `Android Keystore`

---

## 다루는 것

| 구분 | 내용 |
| --- | --- |
| Language | Java, Kotlin, Python, JavaScript |
| Backend | Spring Boot, Spring Data JPA, Spring Cloud, Kafka, RabbitMQ, Redis |
| Data | PostgreSQL, MySQL, Qdrant |
| Frontend | React, Vue, jQuery/Ajax, WebSquare |
| Infra | Docker, AWS, GitHub Actions, Jenkins |
| Domain | FDS/이상거래탐지, 결제·정산, 원장 정합성 |

---

## 연락

- Email: gfkyj0709@gmail.com
