# 정연준 - 개발이 재밌어서 현업에 뛰어들었습니다

제조·설비 소프트웨어 5년 7개월. 디스플레이 검사 설비 제어로 시작해 지금은
C#/.NET 기반 제조 시스템에서 설비 데이터 수집(서버) → DB 저장 → 모니터링(클라이언트)까지를 다룹니다.

현장에서 사람이 손으로 하던 일을 LLM을 붙여 줄이는 자동화 프로젝트를 진행하고 있습니다
현재의 개발 생태계에서는 도메인 지식이 핵심 역량이라고 생각하여 현업에서 반복 작업의 생산성 향상을 위한 프로젝트를 진행하고 있습니다.

문제를 마주하면 고치기 전에 먼저 분석합니다. 원인을 로그와 측정으로 좁히고, 바꾼 뒤에는 같은 조건에서
다시 확인합니다. 아래 프로젝트에 적힌 숫자는 전부 직접 측정한 값입니다.

**Python** · **C#** · **.NET** · **Kotlin** · **LLM API 연동** · **WPF / WinForms** · **PostgreSQL / MS SQL**

---

## 개인 프로젝트

### [in-out-manager](https://github.com/duswns261/in-out-manager) · Kotlin · 진행 중
입고·출고·재고를 기록하는 Android 앱.

- Clean Architecture 3계층(Presentation / Domain / Data) 분리. UseCase와 Repository 인터페이스로 의존 방향을 고정
- **유닛 113건 · 계측 50건.** 사진을 저장소에 확정한 뒤 DB 저장이 실패하면 확정한 파일을 지우는 실패 경로까지 검증
- Room 스키마 v1→v2 마이그레이션에서 기존 데이터가 보존되는지 테스트로 확인
- AI 코딩 에이전트와 함께 작업. 규칙과 검증 명령을 `AGENTS.md` 한 곳에 두고 Issue → 브랜치 → PR로 검토 (**머지된 PR 22건 · 커밋 188개**)

`Kotlin` `Jetpack Compose` `Hilt` `Room` `Coroutines` `Clean Architecture`

### [ai-korean-style-guide](https://github.com/duswns261/ai-korean-style-guide) · JavaScript · 2026.12
AI가 쓴 한국어에서 특유의 문체를 걷어내는 문체 규칙과 검사기.

- 업무 문서를 AI로 작성하며 문체가 섞이는 문제를 해결하려고 제작. **외부 의존성 없음**
- 규칙 문서만 두면 세션이 건너뛰는 것을 확인하고, 파일 작성 시 자동 실행되는 hook을 추가
- 쓰지 않는 표현 15개 · 장식 기호 3종 검사

`Node.js` `정적 검사` `Claude Code hook`

### [scan-inspect-3d](https://github.com/duswns261/scan-inspect-3d) · C# · 2026.12
플랜트 배관 시공 정합성 검증 PoC.

- 설계 형상과 3D 스캔 점군의 편차를 계산하고, 설치 오차를 강체 변환으로 추정·보정한 뒤 재판정
- **9mm 설치 오차 적용 시 불합격 63.27% → 보정 후 15.00% 복구**
- 순차·병렬 결과를 비트 단위로 허용오차 없이 비교. **EditMode 112건 · PlayMode 36건 전부 통과**
- 3D 측정 관련 방법론에 대한 학습용 PoC와 더불어 시뮬레이션 UI 구성을 경험

`C#` `Unity 6.3 LTS` `Point Cloud 처리` `강체 변환`

---

## 그 외 저장소

### [software-engineering-case-studies](https://github.com/duswns261/software-engineering-case-studies)
설비 소프트웨어 경력의 문제 해결 과정을 케이스 스터디로 정리했습니다.
회사 코드와 고객사 정보는 넣지 않고 일반화했습니다. Cycle Time 개선, 수율 이슈 원인 분석,
로그·데이터 저장 구조, 현장 이슈 안정화를 문제 정의 → 판단 → 결과 순으로 적었습니다.

### [android-jni-secure-storage-poc](https://github.com/duswns261/android-jni-secure-storage-poc)
Android NDK/CMake JNI 브리지 PoC. Kotlin ↔ 네이티브 ByteArray 마샬링, 예외 전파,
ABI 패키징, 저장 컨텍스트 점검.

### [dieflow-client](https://github.com/duswns261/dieflow-client) · [hilt-practice-with-ai](https://github.com/duswns261/hilt-practice-with-ai)
각각 TypeScript 클라이언트, 그리고 같은 지시로 두 AI 어시스턴트가 만든 Hilt 예제를 비교한 실험.

---

## 일하는 방식

**측정 먼저.** 근거 없이 고치면 효과도 부작용도 확인할 수 없습니다. 구간별 소요와
서버 왕복 수를 남기는 로그부터 넣고 현장에서 측정한 다음 손댑니다.

**결정을 남깁니다.** 주요 설계 결정은 선택 이유와 변경 배경을 ADR로 적습니다.
비슷한 요구사항이 생기면 이전 판단의 근거를 다시 꺼내 지금 조건에도 맞는지 봅니다.

**AI는 규칙과 함께 씁니다.** 아키텍처 규칙·컨벤션·검토 절차를 문서 한 곳에 두고,
생성된 코드는 테스트와 로그, 원본 자료에 대조해 확인한 뒤 반영 여부를 직접 정합니다.
반복되는 문제는 작업 규칙으로 남겨 다음 과제에 재사용합니다.

**LLM을 제품에 붙일 때도 같습니다.** 프롬프트를 고쳤는데 결과가 좋아 보이면 고친 덕인지
모델이 흔들린 것인지 구별할 수 없습니다. 그래서 같은 입력을 여러 번 돌려 흔들림 폭을
먼저 재고, 호출 1회의 비용과 지연을 기록한 다음에 바꿉니다.

---

## 연락

Email: `duswns261@naver.com`
