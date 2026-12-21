# [아이디어] PR 전 로컬 품질 게이트 (Pre-PR Quality Gate) 강화 방안

> **한 줄 요약**: AI 코딩 확산으로 급증한 GitHub PR 리뷰 병목 해소를 위해, 구현(`1. Analyzer → 2. Coding`)과 **3중 상호보완 로컬 검증(`① 기계적 점검: Auto-Checker(2Q)` · `② AI 교차 리뷰: 3. Local Review(외부 AI 위임 2Q)` · `③ 개발자 의도 확인: Review Quiz`)**을 통합한 내장 Craft(`/Craft:coding`, `/Craft:pre-pr`)를 제공하여 **PR 생성 전 로컬에서 객관적 품질과 작성자 의도 검증 근거 확보** *(1Q 기본 흐름 구축 → 2Q 백그라운드 체크·외부 AI 교차 리뷰 확장)*

---

## 1. 추진 배경 (Why Now?)

- **코드 생산량 급증에 따른 PR 리뷰 병목**: AI 코딩 활용 확대로 코드 생산 속도가 리뷰 속도를 크게 상회하며, 개발의 핵심 병목이 *코드 작성*에서 **검증 및 코드 리뷰**로 이동
- **리뷰 병목 해소의 핵심은 “쉽게 검증할 수 있는 환경”**:
  - **2026 Stack Overflow Developer Survey** (https://survey.stackoverflow.co/2026/ai): AI 신뢰 조건 질문에 **개발자의 48%(최다 응답)가 “직접 검증할 수 있을 때만 신뢰(`When I can verify it`)”**한다고 응답 — 테스트 실행·Diff 확인 등 **결과를 쉽게 검증할 수 있는 경우**에만 AI 산출물을 신뢰
  - **Sonar 2027 State of Code Developer Survey** (https://www.sonarsource.com/the-state-of-code/developer-survey-report/):
    - **리뷰 병목 심화**: **53%**가 코드 작성보다 리뷰에 더 많은 시간 소요 *(AI 도입 전 18%)*, **76%**가 검증 속도보다 빠르게 AI 코드 생성
    - **검증 공백 및 해법**: 커밋 전 항상 검증하는 비율은 **39%**에 불과 *(전년 48% 대비 하락)*하나, **77%**가 강력한 검증 도구가 AI 코드 신뢰도를 높인다고 응답
- **코딩 흐름과의 연계 검토**: 현재 `test`·`review` 등 단위 Craft를 개별 제공 중이나, 별도로 호출해야 하는 번거로움이 존재. 개발자가 가장 자주 사용하는 **Coding 흐름**에서 품질·Goal 확인 루프를 함께 묶은 코딩 방식을 선택지로 제공하는 방안 검토

---

## 2. 목표 (Objective)

1. **개발자(코드 작성자) 관점**: 코드 리뷰(PR) 전, 별도 수동 절차 없이 **검증 결과를 직접 확인하며 결과물의 목표 달성도(Goal)와 품질을 사전 점검**함으로써 자신 있게 PR 생성
2. **개발자(코드 리뷰어) 관점**: 사전 점검과 검증 요약이 반영된 PR을 바탕으로 **핵심 비즈니스 로직과 설계 타당성 리뷰에 집중**함으로써 PR 리뷰 병목 해소
3. **Craft 활성화 관점**: 개발자가 가장 자주 수행하는 Coding 흐름에서 선택해 활용할 수 있도록 제공하여, AI와 함께 작성한 코드의 품질·목표 달성도까지 함께 챙겨 책임 있게 PR을 올리는 개발자 장인정신 구현 및 Craft 활용 확대

---

## 3. 제안 방안: Local Quality Gate (Built-in Craft)

<img src="./2_pre_pr_quality_gate_flow.png" alt="PR 전 로컬 품질 게이트 Flow" width="900" />

> **도식 읽는 법 (전체 흐름 · 1Q/2Q 단계 구분 · AS-IS → TO-BE)**
> - **전체 흐름**: `개발자(코드 작성자)`가 로컬(`Client · Coding Agent 영역`)에서 `/Craft:coding`을 실행하면 **Local Quality Gate**(`1. Analyzer → 2. Coding → 3. Local Review → Review Quiz`)를 거쳐 `All Pass` 시 **PR 준비**(`PR Description 생성` · `Commit · Push`)로 결과가 자동 연계되고, 이후 **GitHub PR**을 통해 `개발자(코드 리뷰어)`가 핵심 로직·설계 리뷰에 집중할 수 있도록 구성
> - **단계별 적용 구분**: 도식 내 **실선(네이비/슬레이트)**은 **1Q 기본 흐름**(Goal 명세 기반 구현 · 병렬 `Local Review` · `Review Quiz` · 통합 재수정 루프 · PR 준비 연계), **점선(앰버)**은 **2Q 고도화 확장**(`Auto-Checker` 백그라운드 자동 점검 · `3. Local Review` 외부 AI 위임)을 의미
> - **AS-IS → TO-BE**: 기존(`AS-IS`)에는 `test`·`review` Craft를 개별 수동 실행하고 방대한 Diff를 일괄 확인해야 해 작성자 사전 점검 공백과 PR 리뷰 병목이 심화되었으나, 제안 구조(`TO-BE`)는 **1Q 기본 흐름 구축 → 2Q 백그라운드 체크·외부 AI 교차 리뷰 확장**을 통해 ① 백그라운드 자동 점검(2Q) + ② AI 교차 리뷰(외부 위임 2Q) + ③ 리뷰 점검 퀴즈로 PR 병목을 해소

### 3.1 진입점 (2-Track)
- **`/Craft:coding` (코딩 에이전트 통합형)**: `1. Analyzer`(Goal 명세 확정) → `2. Coding`*(+ 2Q `Auto-Checker` 백그라운드 감시)* → `3. Local Review`(병렬 교차 리뷰) → `Review Quiz`(리뷰 점검 퀴즈) → `PR 준비`를 하나의 수렴 루프로 통합 제공
- **`/Craft:pre-pr` (PR 직전 Diff 점검형)**: 이미 작성한 코드(`code diff`)를 대상으로 `2. Coding`을 생략하고 `1. Analyzer`(Goal 명세 확인) → **`3. Local Review` (`Goal-Verifier` · `Code-Verifier` 병렬 수행)** → `Review Quiz`만 즉시 실행

### 3.2 단계별 역할 및 Step 속성 분리 (Step Pipeline)

각 Step은 **권한(`Read-Only`/`Write`)**과 **실행 에이전트(사내 기본 vs 외부 에이전트 위임)**를 독립 속성으로 정의해 검증 객관성과 실행 안전성을 확보합니다. 별도 Step을 무리하게 늘리지 않고, **보조 검증 에이전트(`Auto-Checker` · `Review Quiz`)**를 파이프라인의 적재적소에 결합해 흐름을 간결하게 유지합니다.

| 단계 | 적용 시점 | 권한 | 실행 에이전트 | 핵심 역할 및 주요 산출물 |
| :--- | :---: | :---: | :---: | :--- |
| **1. Analyzer** | `1Q` | `Read-Only` | 사내 Coding Agent | 작업 맥락 파악·변경 영향 분석, **사용자 질문을 통해** 모호한 요구사항을 구체화하여 **Goal 명세(체크리스트) 확정** *(확정된 Goal 명세를 `2. Coding`과 `Goal-Verifier`에 공통 계약으로 직접 전달)* |
| **2. Coding**<br>*(+ `Auto-Checker` 백그라운드)* | `1Q`<br>*(Auto-Checker `2Q`)* | `Write` | 사내 Coding Agent<br>*(+ 백그라운드 감시)* | 확정된 Goal 명세 기반 기능 코드 구현, **단위 테스트 작성**, 구현 중 임의 가정(Assumption) 메모, `Local Review`·`Review Quiz` 피드백(Finding) 수정 후 `code diff` 산출 *(2Q 확장 시 단일 파일 편집 경량 Lint·구문, 구현 턴 완료/`Stop` Hook 증분 Build·Type·Test를 `Auto-Checker`가 백그라운드 자동 실행)* |
| **3. Local Review**<br>*(② AI 교차 리뷰 · 병렬 2종)* | `1Q`<br>*(외부 AI 위임 `2Q`)* | `Read-Only` | 사내 기본 에이전트<br>*(2Q **외부 AI 위임** 확장, 예: 사내 서빙 Claude 등)* | 구현 대화 이력을 배제한 새 컨텍스트(Fresh Context)에서 `Goal 명세` + `code diff`만 입력받아 **2개 관점(`Goal-Verifier` · `Code-Verifier`) 독립·병렬 검증** |
| **Review Quiz**<br>*(③ 개발자 의도 확인 · 순차)* | `1Q` | `Read-Only` | 사내 대화형 점검 에이전트 | `3. Local Review` 통과(`Pass`) 직후 *"핵심 동작 2~3문항 확인드려도 될까요?"*로 동의 기반 진입(스킵 가능). **실제 구현한 코드의 핵심 동작과 AI 임의 가정이 작성자(개발자)의 의도와 일치하는지 2~3문항 퀴즈로 개발자 직접 확인** |
| **PR 준비**<br>*(게이트 외부 · All Pass 결과 연계)* | `1Q` | `PR · Git` | 사내 Coding Agent | 3중 검증 통과(`All Pass`) 결과를 연계해 **PR Description 자동 생성**(✓ Goal 달성 요약 · ✓ 리뷰·테스트 요약 · ✓ 작성자 의도 확인) 후 **`Commit · Push`** 및 GitHub PR 생성·리뷰 요청 |

### 3.3 3중 상호보완 검증 에이전트 구성 (기계 · AI 교차 · 개발자 의도)

단일 검증에 의존하지 않고, **① 기계적 점검(`Auto-Checker`, 2Q) → ② AI 교차 리뷰(`Goal-Verifier` · `Code-Verifier`, 1Q 기본 / 외부 AI 위임 2Q) → ③ 개발자 의도 확인(`Review Quiz`, 1Q)**의 3중 검증으로 서로의 맹점(Blind Spot)을 상호보완합니다.

| 검증 레이어 | 주체 (에이전트 유형) | 적용 시점 · 실행 성격 | 핵심 역할 및 통과 기준 | 상호보완 포인트 (다른 검증이 못 잡는 것) |
| :--- | :--- | :--- | :--- | :--- |
| **① 기계적 점검** | **`Auto-Checker`**<br>*(백그라운드 자동 체커)* | `2Q 확장` · `2. Coding` 중 2단계 Hook/Watcher 자동 실행<br>*(결정론적 · LLM 0토큰)* | **파일 편집 시** 단일 파일 경량 Lint·구문만 체크하고, **구현 턴 완료(`Stop` Hook) 시** 증분 Build · Typecheck · Unit Test를 백그라운드 자동 실행. **통과 시 침묵**, **실패 시에만 비-LLM 파서로 핵심 에러를 요약해 `2. Coding`에 피드백** *(통과 기준: 오류 0건)* | 다중 파일 수정 중 오탐 에러 주입을 피하면서도 문법·타입·회귀 오류를 자동 차단하고, 장황한 테스트 로그로 인한 메인 컨텍스트 오염 방지 |
| **② AI 교차 리뷰** | **`Goal-Verifier`**<br>*(독립 리뷰 에이전트 · 명세 기준)* | `1Q 기본` *(외부 AI 위임 `2Q`)* · `3. Local Review` 병렬<br>*(객관적 · Fresh Context)* | **“요구한 대로 만들었는가?”** — 확정된 **Goal 명세** + `code diff`를 대조해 조건별 **`합격 / 불합격 / 판정 불가`** 판단 *(통과 기준: 모든 조건 `합격`)* | 개발자와 작성 에이전트가 함께 놓친 **명세 누락·미구현 조건**을 확증 편향 없이 객관적 적발 |
| **② AI 교차 리뷰** | **`Code-Verifier`**<br>*(독립 리뷰 에이전트 · 품질 기준)* | `1Q 기본` *(외부 AI 위임 `2Q`)* · `3. Local Review` 병렬<br>*(객관적 · Fresh Context)* | **“잘 만들었는가?”** — `code diff`와 주변 코드를 검토해 버그, 예외 처리, 보안 취약점(`Critical/High`), 설계·컨벤션 결함 적발 *(통과 기준: `Critical/High` 0건)* | 테스트 통과 이후에도 남아 있는 **보안 취약점·엣지케이스·설계 결함**을 개발자 확인 전에 선제 적발 |
| **③ 개발자 의도 확인** | **`Review Quiz`**<br>*(대화형 점검 에이전트 · 리뷰 점검 퀴즈)* | `1Q 기본` · `3. Local Review` 통과(`Pass`) 후 순차<br>*(주관적 의도·책임 · 스킵 가능)* | **“실제 구현한 코드가 작성자(개발자)의 의도와 일치하는가?”** — AI 리뷰를 통과한 최종 코드 기준으로 구현 중 메모한 AI 임의 가정과 핵심 동작을 *"핵심 동작 2~3문항 확인드려도 될까요?"*로 제안해 객관식/OX로 질문. **동의 기반 진입(스킵 가능)**, 의도 불일치 시 `2. Coding` 수정 루프로 회수 *(통과 기준: 개발자 의도 확인 완료 또는 스킵)* | `Goal 명세`와 AI 리뷰까지 통과한 코드에 남을 수 있는 **명세 밖 암묵적 의도·기대 동작 불일치** 최종 확인 & Diff 정독 부담 없이 PR 전 코드 이해도 동기화 |

### 3.4 단계별 추진 계획 (1Q → 2Q)

도식의 실선(`1Q 기본 흐름`)과 점선(`2Q 고도화 확장`)에 맞춰 핵심 검증 루프를 먼저 안착시킨 뒤 자동 감시와 외부 AI 교차 리뷰로 단계적 확장합니다.

- **1Q 기본 흐름 구축**: `1. Analyzer`(Goal 명세 확정) → `2. Coding`(구현·단위 테스트·가정 메모) → `3. Local Review`(사내 기본 에이전트 기반 `Goal-Verifier`·`Code-Verifier` 병렬 Fresh Context 리뷰) → `Review Quiz`(리뷰 통과 후 2~3문항 개발자 의도·가정 점검) → `PR 준비`(3종 검증 요약 PR Description 생성 · Commit · Push) 및 통합 재수정 루프 구축
- **2Q 고도화 확장**: ① `Auto-Checker` 백그라운드 기계적 자동 점검(Build·Lint·Type·Test 감지 및 실패 시 요약 피드백) 결합, ② `3. Local Review`에 사내 서빙 외부 AI 에이전트(예: Claude 등) 위임을 연동해 동일 에이전트 맹점 해소

> **핵심 설계 포인트**
> 1. **권한 격리 (`Write` 최소화)**: 쓰기 권한을 `2. Coding` 단계에만 엄격히 한정하고 `Analyzer`·`Local Review`·`Review Quiz`는 `Read-Only`로 분리해 실행 안전성 확보
> 2. **관심사 분리 및 토큰 절감 (`Coding` ↔ `Auto-Checker`)**: `Coding` 에이전트가 수시로 테스트·린트를 직접 호출하며 장황한 로그가 메인 컨텍스트에 누적되는 문제를 방지. `Auto-Checker`가 **2단계 비-LLM 결정론적 트리거**(파일 편집 시 단일 파일 경량 Lint·구문, 구현 턴 완료/`Stop` Hook 시 증분 Build·Type·Test)로 다중 파일 편집 도중의 불필요한 중간 컴파일 에러 주입을 막고, **통과 시 침묵 · 실패 시에만 비-LLM 파서로 핵심 에러만 요약 전달**함으로써 메인 컨텍스트 비대화(입력 토큰 증가)와 불필요한 외부 리뷰 재실행을 동시 절감
> 3. **코끼리-금붕어(Elephant-Goldfish) 검증 분리 & 외부 에이전트 위임**: 구현 히스토리를 유지하는 `Analyzer·Coding`과 달리 `3. Local Review`는 Fresh Context + 외부 AI 에이전트(예: **Claude** 등) 위임으로 확증 편향과 동일 에이전트 맹점(Same-Agent Blind Spot)을 동시 차단
> 4. **리뷰 점검 퀴즈 (`Review Quiz`)의 저피로 UX**: 구현 도중 몰입을 깨거나 미완성 코드에 대해 반복 질문하는 대신, **`3. Local Review`까지 통과해 정리된 최종 코드**를 대상으로 **실제 구현한 코드의 핵심 동작과 `Coding` 중 메모한 AI 임의 가정이 작성자(개발자)의 의도와 일치하는지** *"핵심 동작 2~3문항 확인드려도 될까요?"*로 가볍게 제안(스킵 가능)해 PR 직전 개발자 최종 확인 및 책임감 확보
> 5. **Goal 명세 중심 검증 & 3값 판정(`합격·불합격·판정 불가`)**: `1. Analyzer`에서 확정한 **Goal 명세**를 `Coding`과 `Goal-Verifier`의 공통 계약으로 고정하고, 근거가 부족한 조건은 **`판정 불가`**로 분리해 검증 신뢰도 확보

---

## 4. 루프 제어 및 완료 조건 (Exit Criteria)

목표(Goal) 달성을 안정적으로 확인하고 무한 루프 및 과도한 토큰 소모를 방지하기 위해, **3중 검증 → 단일 통합 보완 루프** 구조와 명확한 통과·종료 기준 적용

1. **정상 통과 (Gate Pass / `All Pass` — 검증 레이어 모두 충족 시)**
   - **① `Auto-Checker` (기계적 점검 · `2Q 확장`)**: Build · Lint · Typecheck 및 작성된 단위 테스트 실행 통과 *(1Q 기본 흐름에서는 `2. Coding` 단계 내 빌드·단위 테스트 확인으로 수행)*
   - **② `Goal-Verifier` · `Code-Verifier` (AI 교차 리뷰 · `1Q 기본 / 외부 AI 위임 2Q`)**: 확정된 **Goal 명세의 모든 조건 `합격`** 및 `Critical / High` 등급 이슈 **0건** (`Low/Minor`은 리포트만 기록)
   - **③ `Review Quiz` (개발자 의도 확인 · `1Q 기본`)**: `3. Local Review` 통과(`Pass`) 후 2~3문항 리뷰 점검 퀴즈를 통한 개발자 의도·가정 확인 완료 *(단순 수정·시간 제약 시 스킵 허용)*
2. **단일 통합 보완 루프 및 안전 종료 (Max Retry 도달 시)**
   - `3. Local Review`에서 `불합격`·`판정 불가` 또는 `Critical / High` 이슈가 발견되거나, `Review Quiz`에서 개발자 의도와 불일치하는 동작이 확인되면 Finding을 **통합 피드백**으로 집계해 `2. Coding`으로 전달·수정 *(최대 N회)*
   - `Review Quiz`는 `3. Local Review` 통과 후 최종 코드 기준으로 실행되며, 의도 불일치로 재수정한 회차에서는 이미 확인된 문항을 반복하지 않고 **새로 변경된 핵심 로직이 있을 때만** 재질문해 개발자 피로도 최소화
   - 상한(N회) 초과 시 자동 중단하고, 미해결 Finding과 `불합격 / 판정 불가` Goal 항목·원인을 **실행 결과에 명시**하여 개발자(코드 작성자)에게 최종 판단 위임

---

## 5. GitHub PR 연계 (`PR 준비` → `GitHub PR`)

- **기존 PR Description 생성 기능 연계**: Local Quality Gate `All Pass` 결과를 `PR 준비` 단계로 연계해, PR Description 자동 생성 시 심플한 Markdown 요약으로 반영하고 **`Commit · Push` → GitHub PR 생성·리뷰 요청**으로 이어지도록 구성
- **포함 항목**: ① **Goal 달성 요약** (`Goal-Verifier` 조건별 판정 결과), ② **리뷰 · 테스트 요약** (`Code-Verifier` 주요 조치 내역 및 `Auto-Checker`/단위 테스트 통과 여부), ③ **작성자 의도 확인** (`Review Quiz`를 통해 개발자가 직접 확인한 핵심 동작·결정 사항)

---

## 6. 참고 벤치마크 비교: 제안 방안 vs T3 Code

- **참고 문서**: [T3Code_주요기능_정리.md](./reference/T3Code/T3Code_주요기능_정리.md)

| 구분 | T3 Code | 제안 방안 (Local Quality Gate) | 비고 (설계 참고 포인트) |
| :--- | :--- | :--- | :--- |
| **포지셔닝** | 외부 코딩 에이전트를 실행 엔진으로 연결해 묶어 다루는 **멀티 에이전트 관리·승인 GUI** | 사내 Coding Agent 안에서 품질·Goal 수렴 루프를 수행하는 **내장 실행 파이프라인(Craft)** | **멀티 에이전트 관리·승인 GUI** vs **내장 품질 게이트 파이프라인** *(상호 보완 관점)* |
| **로컬 → PR 흐름**<br>*(공통)* | 턴/브랜치 단위 Diff 리뷰 후 원클릭 Commit·Push·PR 생성 | Local Quality Gate 통과 후 PR 준비(PR Description 생성·Commit·Push) → GitHub PR | PR 전 로컬 완결 지향점은 동일 |
| **검증 주체·방식**<br>*(차별)* | **턴·브랜치 단위 Diff 뷰어 제공** *(실제 리뷰·검증 절차는 개별 에이전트/사용자 운용에 위임)* | **3중 상호보완 검증 에이전트** — ① `Auto-Checker`(상시 Build/Lint/Test) · ② `3. Local Review` 병렬 금붕어 Verifier(`Goal-Verifier` · `Code-Verifier`) · ③ `Review Quiz`(리뷰 통과 후 2~3문항 의도 점검 퀴즈) + **통합 보완 루프** 및 명확한 **종료 조건(Exit Criteria)** 내장 | 범용 Diff 뷰어 vs 기계·교차 AI·개발자가 상호보완하는 표준화 품질 게이트 |
| **외부 에이전트 연계**<br>*(공통·차별)* | ACP/MCP 기반 이종 코딩 에이전트 연동 | Step 속성으로 **외부 에이전트 위임** 지원 *(예: 사내 Coding Agent로 `Coding`, 사내 서빙 외부 AI(Claude 등)에 `Local Review` 위임)* | 교차 에이전트(Cross-Agent) 검증으로 동일 에이전트 맹점 제거 |
| **PR 연계 내용**<br>*(차별)* | 원클릭 Commit·Push·PR 생성 및 **변경분(Diff) 기반 PR 제목·본문 자동 생성** *(스타일 설정 가능)* | 기존 PR Description 생성 기능에 **로컬 게이트 3중 검증 결과(`① Goal 달성 요약 · ② 리뷰/테스트 요약 · ③ 작성자 의도 확인`)** 연계 | **Diff 중심 PR 본문 생성** vs **검증 근거(Goal·리뷰·테스트·의도 확인) 포함 요약** |
| **권한·안전 통제**<br>*(차별)* | **사람 승인 빈도 조절** (`Permission Modes` + 데스크톱/모바일 승인) | **단계별 권한 격리** (`Analyzer·Local Review`는 `Read-Only`, `Coding`만 `Write`, 런타임 차단) | `2. Coding` 내부에 위험 동작(삭제·외부 명령·Push) 승인 모드 조합 검토 가능 |
| **장기 실행 안정성**<br>*(차별·참고)* | 백그라운드 서비스(`t3 service install`)로 상시 실행 유지 | 기존 **세션 산출물(`dashboard.md` 등) 기반 중단 Step 재개(Resume)** + 일시 오류 재시도·사내 기본 에이전트 Fallback | 별도 데몬 대신 기존 3계층 세션 산출물 재활용이 구현·운영 면에서 유리 |
| **작업 공간 격리**<br>*(T3 참고)* | **스레드별 Git Worktree 격리**, 이종 에이전트 병렬 운용 | 사내 단일 Coding Agent 내부 실행 중심 | 자동 수정·회귀 방지를 위해 **`2. Coding`의 Worktree 격리 실행** 참고 가치 있음 |
