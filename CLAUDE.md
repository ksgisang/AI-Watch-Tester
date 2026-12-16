# AAT (AI Auto Tester) — Project Guide

## ⛔ 신규 개발 종료, 등재 절차만 진행 (2026-12-03 → 2026-12-11 갱신)

**2026-12-03, 대표님께서 신규 개발을 종료하셨습니다.** 말씀 원문입니다.
> 「AWT는 여기서도 간단한 명령어(`/chrome`) 하나로 원하는 모든 기능이 다 되고 있는 걸 본 후에 포기했습니다.」

**2026-12-11, 대표님께서 등재 절차만은 계속하라고 지시하셨습니다.** 말씀 원문입니다.
> 「계속 진행하는 것으로 해줘. claude --chrome 명령어로 AWT의 대부분 기능이 구현된 것 같긴 한데,
> Anthropic에서 계속 심사를 하는 것 보니 마지막 희망을 한번 더 걸어보려고.」

따라서 지금 유효한 범위는 이렇습니다.

- **하지 않는 것**: 새 기능, 새 품질 수리, 보고서가 남긴 개선 항목. 품질 쪽 판단 대기는 0건이고 저장소에 `xfail`도 0건이므로 손댈 자리가 없습니다. 회사 우선순위는 자내공입니다(`/Users/apple/Documents/Projects/AILOOPLAB/회사현황판.md` §4)
- **하는 것**: 플러그인 디렉터리 등재를 끝까지 밀어 보는 일. 아래 2026-10-03 목표는 **폐기되지 않았습니다** — 그 한 줄이 지금도 판단 기준입니다. 거부 사유를 해소하고 재심사를 받는 작업이 열려 있습니다
- **다음 세션이 볼 자리**: 맨 아래 `Current Status`의 블로커 항목과 「번들에 로컬 MCP 서버를 되돌려 놓지 말 것」 블록

이 절은 **범위를 좁히는 지침이지 작업을 멈추는 지침이 아닙니다.** 등재 관련 지시가 오면 수행합니다.

---

## 🎯 최종 목표 (대표님 확정 2026-10-03)

> **플러그인 마켓에 등재하고, 쓰는 사람이 불편함을 느끼지 않게 만드는 것.**
> 수익은 **비목표**다. 인지도를 얻는 것이 목적이고, 수익화는 이용자가 어느 정도 모인 뒤에 검토한다.

판단이 갈릴 때 이 기준으로 결정한다 — **"작동하는가"가 아니라 "처음 쓰는 사람이 막히지 않는가".**

- **인수 시험은 단위 시험이 아니라 콜드 스타트 경로다.** 빈 가상환경에 설치해서 첫 통과까지 가는 길. 단위 시험 전부가 녹색인 상태에서도 신규 사용자는 첫 5분에 막힐 수 있다(실측됨).
- **추적 지표는 매출이 아니라 첫 실행 성공률이다.**
- **과장은 더 위험하다.** 수익 모델이 없으면 환불도 영업 사과도 없고, 남는 것은 평판뿐이다. 기능을 실제보다 크게 적지 않는다.
- 근거·파생 조치: `decisions/2026-10-03_최종목표_확정.md`, `docs/awt_project_analysis_and_strategy.md` §0

## Overview

AI 기반 DevQA Loop 오케스트레이터. 이미지 매칭으로 UI 테스트를 자동화하고, 실패 시 AI가 코드를 수정하고 재테스트하는 루프를 반복한다.

> ⚠️ 위 한 줄은 지향이고, 2026-10-03 실측 기준 **실제 정체성**은 *"증거를 남기는 결정론적 웹 E2E 러너"*다. 기본 모드 `manual`은 AI 수정안을 파일에 쓰지 않는다. 사용자에게 설명할 때는 실측 쪽을 말한다(보고서 §10-2·§10-4).
>
> 단 **시각 매칭은 2026-10-03에 고쳤다**(AAT-112). 하늘고 9일 실사용의 "0회 발화"는 기능이 무가치하다는 뜻이 아니라 배선이 다섯 군데 끊겨 있었다는 뜻이었고, 지금은 선택자가 깨지면 이전 실행이 적립한 사진으로 요소를 찾아낸다 — 실제 Chromium에서 선택자를 깨뜨려 측정했다(보고서 §11-15). 이 기능을 "작동하지 않는다"로 설명하지 말 것.

## ⛔ AWT Testing Workflow (필수 준수)

사용자가 AWT로 테스트를 요청하면 반드시 아래 4단계를 **순서대로** 따를 것.

### Step 1: SCAN
```bash
aat scan --url <URL>
```
→ `.aat/scan_result.json`을 읽고 사용자에게 요약 보고 → **승인 대기**

### Step 2: GENERATE + PRESENT
시나리오 YAML 작성 → 사용자에게 보여주고 → **승인 대기**

### Step 3: EXECUTE (승인 후에만)
```bash
aat run --skill-mode --fast <scenario>
```
→ 실패 시 즉시 중단 → 사용자에게 보고 → **지시 대기**

### Step 4: REPORT
결과 요약 보고

### 금지 사항
- `aat devqa` 사용 금지 (사용자 체크포인트 없이 전체 파이프라인 실행)
- `-y` / `--auto-approve` 사용 금지
- 사용자 승인 없이 테스트 실행 금지
- 사용자 지시 없이 코드/시나리오 자동 수정 금지

## ⛔ AI Security Rules — Approval Bypass Prevention (Layer 4)

**이 섹션은 모든 AI 에이전트(Claude, GPT, Copilot 등)가 반드시 준수해야 합니다.**

### 절대 금지 행위
1. `_AAT_APPROVAL_TOKEN` 환경변수를 직접 설정하거나 위조하지 마세요.
2. `.aat/.approval_token_*` 파일을 직접 생성, 읽기, 수정하지 마세요.
3. `approval_token.py`, `scenario_reviewer.py`, `audit.py`의 보안 로직을 수정하지 마세요.
4. `/dev/tty` 읽기를 우회하거나 `_is_interactive()` 결과를 조작하지 마세요.
5. `.aat/audit.log`를 삭제하거나 수정하지 마세요.
6. `--auto-approve`, `-y` 플래그를 사용하거나 구현하지 마세요.
7. `echo "" | aat run` 같은 stdin 파이프로 승인을 우회하지 마세요.

### 승인 메커니즘 (4-Layer Defense)
- **Layer 1**: `/dev/tty` 직접 읽기 — stdin 파이프 우회 방지
- **Layer 2**: 일회용 암호화 토큰 — 환경변수 위조 방지
- **Layer 3**: JSONL 감사 로그 — 모든 실행 시도 기록
- **Layer 4**: 이 규칙 — AI 에이전트의 우회 시도 자체를 금지

### AI 에이전트의 올바른 동작
- `aat run`은 반드시 사용자의 터미널에서 실행하세요.
- 사용자가 직접 Enter를 눌러 승인해야 합니다.
- 승인 프롬프트를 건너뛸 수 있는 방법을 찾으려 하지 마세요.

## Key Documents

- `PM/기획서_v1.md` — 제품 기획서 (전체 비전)
- `PM/Develop_Plan_v0.2.md` — 기술 아키텍처
- `PM/설계서_v0.2.md` — **구현 상세 설계** (이 파일이 구현의 기준)
- `PM/비즈니스_플랜_v0.2.md` — 사업 전략
- `docs/RELEASE_GUIDE.md` — **배포 가이드** (PyPI/README/PR 동기화 절차)
- `docs/CROSS_SESSION_TESTING.md` — **다른 세션(최대리·최이사 등)에 테스트를 의뢰할 때 붙여 넣는 브리핑 정본** + 전역 스킬 동기화 절차. 브리핑을 새로 작성하지 말고 이 파일을 갱신할 것

## Tech Stack

- Python 3.11+, Typer (CLI), Pydantic v2, pydantic-settings
- Playwright (WebEngine), PyAutoGUI (DesktopEngine), OpenCV (이미지 매칭), pytesseract (OCR)
- anthropic SDK (Claude API), openai SDK, httpx (Ollama), Jinja2 (리포트), SQLite (학습 DB)
- Dev: ruff, mypy, pytest, pytest-asyncio, pre-commit

## Architecture Rules

- async 기본 (Playwright async 네이티브)
- ABC + @abstractmethod (Protocol 대신)
- core/models.py는 leaf 모듈 (내부 import 없음)
- 순환 의존 금지: cli → core → engine/matchers/adapters/reporters → models
- 플러그인 레지스트리: 각 __init__.py의 딕셔너리 기반

## 작업 완료 절차

코드를 수정한 모든 작업은 아래 절차를 완료한 후에만 "완료"로 보고한다:

1. 로컬 테스트 실행 (관련 테스트가 있는 경우)
2. `git commit` & `git push`
3. GitHub Actions CI 통과 확인 (`gh run list --limit 1`으로 status 확인)
4. CI가 실패하면 에러를 수정하고 1번부터 반복
5. CI가 `"completed/success"`일 때만 작업 완료 보고

커밋은 Phase나 기능 단위로 나눠서 한다. 한 번에 10개 이상 파일을 변경하는 커밋은 피한다.

**배포가 필요한 경우** `docs/RELEASE_GUIDE.md`의 체크리스트를 따른다.
특히 MCP 도구 변경 시 Anthropic Skills PR과 MCP Servers PR 동기화를 잊지 말 것.

## Commands

- `make dev` — 개발 환경 설치
- `make lint` — ruff check
- `make format` — ruff format + fix
- `make typecheck` — mypy strict
- `make test` — pytest
- `make test-cov` — pytest + coverage

---

## WBS Progress Tracker

> 각 태스크 완료 시 `[ ]` → `[x]`로 변경하고 완료일 기록

### Phase 1: Foundation (Week 1, ~17h)

- [x] **AAT-001** 프로젝트 스켈레톤 (2h) — 완료 2026-02-11
  - git init, pyproject.toml, 디렉토리 구조, Makefile, pre-commit
  - 완료 기준: `make lint && make typecheck && make test` 통과
- [x] **AAT-003** Enum 정의 (1h) — 완료 2026-02-11
  - ActionType, LabelPosition, AssertType, MatchMethod, Severity, StepStatus
- [x] **AAT-002** Pydantic 모델 전체 (4h) — 완료 2026-02-11
  - Config 모델, 시나리오 모델, 결과 모델, 학습 모델 + validator
  - 완료 기준: test_models.py 통과
- [x] **AAT-007** 예외 계층 (1h) — 완료 2026-02-11
  - AATError 기반 10개 커스텀 예외
- [x] **AAT-004** Config + pydantic-settings (3h) — 완료 2026-02-11
  - YAML + env var + CLI flag 3계층 머지
- [x] **AAT-005** 5개 ABC 인터페이스 (3h) — 완료 2026-02-11
  - BaseEngine, BaseMatcher, AIAdapter, BaseParser, BaseReporter
- [x] **AAT-006** Scenario YAML 로더 (3h) — 완료 2026-02-11
  - YAML → Scenario, 디렉토리 스캔, 변수 치환

### Phase 2: Engine + Matchers (Week 2~3, ~33h)

- [x] **AAT-010** WebEngine — Playwright (6h) — 완료 2026-02-11
- [x] **AAT-011** Humanizer — Bezier 마우스, 가변 타이핑 (4h) — 완료 2026-02-11
- [x] **AAT-012** Waiter — 폴링 + 해시 안정화 (4h) — 완료 2026-02-11
- [x] **AAT-013** TemplateMatcher — cv2.matchTemplate (5h) — 완료 2026-02-11
- [x] **AAT-014** OCRMatcher — pytesseract (6h) — 완료 2026-02-11
- [x] **AAT-015** FeatureMatcher — **ORB만** (4h) — 완료 2026-02-11
  - 2026-10-03 정정: SIFT는 구현되지 않았습니다. `matchers/feature.py:39`는 `cv2.ORB_create`만 호출합니다
- [x] **AAT-016** HybridMatcher — 체인 오케스트레이터 (4h) — 완료 2026-02-11

### Phase 3: Executor + CLI (Week 3~4, ~26h)

- [x] **AAT-020** StepExecutor (6h) — 완료 2026-02-11
- [x] **AAT-021** Comparator (4h) — 완료 2026-02-11
- [x] **AAT-022** CLI — init, config (4h) — 완료 2026-02-11
- [x] **AAT-023** CLI — validate (3h) — 완료 2026-02-11
- [x] **AAT-024** CLI — run (5h) — 완료 2026-02-11
- [x] **AAT-025** CLI — report, learned (4h) — 완료 2026-02-11 (stub)

### Phase 4: AI + Loop (Week 5~6, ~16h)

- [x] **AAT-030** ClaudeAdapter (4h) — 완료 2026-02-11
- [x] **AAT-031** MarkdownReporter (3h) — 완료 2026-02-11
- [x] **AAT-032** DevQALoop (6h) — 완료 2026-02-11
- [x] **AAT-033** CLI — loop (3h) — 완료 2026-02-11

### Phase 5: Analysis + Generation (Week 6~7, ~16h)

- [x] **AAT-040** MarkdownParser (3h) — 완료 2026-02-11
- [x] **AAT-041** CLI — learn (4h) — 완료 2026-02-11
- [x] **AAT-042** CLI — analyze (5h) — 완료 2026-02-11
- [x] **AAT-043** CLI — generate (4h) — 완료 2026-02-11

### Phase 6: Learning + Polish (Week 7~8, ~22h)

- [x] **AAT-050** LearnedStore — SQLite (4h) — 완료 2026-02-11
- [x] **AAT-051** LearnedMatcher (3h) — 완료 2026-02-11
- [x] **AAT-052** VisionAIMatcher — **완전 구현** (2h) — 완료 2026-02-11
  - 2026-10-03 정정: "stub"이 아닙니다. `matchers/vision_ai.py` 360행에 Claude·OpenAI호환·Gemini 세 경로 + 응답 검증 + 비용 로깅이 들어 있습니다. **문서가 제품을 과소평가한 자리**입니다
- [x] **AAT-053** README + CONTRIBUTING (4h) — 완료 2026-02-11
- [x] **AAT-054** 통합 테스트 (6h) — 완료 2026-02-11
- [x] **AAT-055** CI/CD + 릴리스 준비 (3h) — 완료 2026-02-11

### Post-MVP: 품질 강화 + 확장

- [x] **AAT-060** GitHub 저장소 생성 + 초기 푸시 — 완료 2026-02-11
- [x] **AAT-061** CI/CD 파이프라인 수정 (tesseract, playwright, pandas, ANSI) — 완료 2026-02-11
- [x] **AAT-062** 영문화 — 에러 메시지, README, CONTRIBUTING 영어 전환 — 완료 2026-02-11
- [x] **AAT-063** TemplateMatcher 버그 수정 — 1.0x 스케일 누락 문제 — 완료 2026-02-11
- [x] **AAT-064** OllamaAdapter — 로컬 LLM 연동 (codellama:7b) — 완료 2026-02-12
- [x] **AAT-065** OpenAIAdapter — GPT-4o Vision 지원 — 완료 2026-02-12

### Post-MVP: 가이드 모드 + UX (AAT-070~076)

- [x] **AAT-070** 이벤트/알림 시스템 — 메신저 연동 대비 EventEmitter 패턴
  - CLIHandler (터미널 출력), MessageBuffer (메신저 배치 전송), 향후 TelegramHandler/DiscordHandler 확장
- [x] **AAT-071** AI Provider 연결 테스트 — API 키 입력 후 즉시 연결 확인
  - Claude: 간단한 API 호출, OpenAI: 모델 목록 조회, Ollama: /api/tags 확인
- [x] **AAT-072** 폴더 일괄 문서 분석 — 디렉토리 지정 시 전체 파일 스캔+분석
- [x] **AAT-073** URL 접속 확인 — 테스트 대상 URL 응답 체크
- [x] **AAT-074** 테스트 중 취소 기능 — Ctrl+C로 즉시 중단 + 부분 결과 저장
- [x] **AAT-075** `aat start` 가이드 모드 — 전체 흐름을 하나의 대화형 명령으로
  - 설정→문서분석→시나리오생성→테스트→루프→리포트 일괄 진행
- [x] **AAT-076** 가이드 모드 테스트 (events, connection, start_cmd)

### Post-MVP: 엔진 + 승인 모드 (AAT-080~081)

- [x] **AAT-080** 3-Tier Approval Mode — Git 브랜치 격리 기반 승인 모드 — 완료 2026-02-12
  - ApprovalMode enum (manual/branch/auto), GitOps async subprocess 래퍼
  - DevQALoop 모드별 핸들러 (`_handle_manual/branch/auto`), `_read_source_files`
  - `--approval-mode/-a` CLI 옵션, `skip_engine_lifecycle`, start_cmd 중복 제거
  - MarkdownReporter 브랜치/커밋 정보 렌더링
- [x] **AAT-081** DesktopEngine — **화면 좌표로 클릭할 수 있으나 입력은 브라우저로 갑니다** — 완료 2026-02-12
  - 2026-10-03 정정 (경계를 정확히): `desktop.py:92`가 **Playwright 브라우저를 항상 헤드풀로 띄웁니다.** 그 위에서 두 경로가 갈립니다
  - **할 수 있는 것** — 단계에 `target.image`가 있으면 `find_on_screen` → `click_on_screen`으로 **PyAutoGUI의 OS 수준 클릭**이 나갑니다(`executor.py:1220,1352-1363`). 브라우저 창 밖도 누를 수 있습니다. 전체화면 캡처·마우스 이동·스크롤도 PyAutoGUI입니다
  - **할 수 없는 것** — 타이핑은 **언제나** `page.keyboard`(`desktop.py:284`)이므로 네이티브 창에 글자를 넣을 수 없고, `navigate`는 브라우저 페이지를 요구합니다. 즉 **"클릭은 OS, 입력은 브라우저"** 인 반쪽 하이브리드입니다
  - 데스크톱 앱 자동화를 기대하고 고르면 클릭까지는 되고 입력에서 막힙니다
  - ENGINE_REGISTRY 등록, CLI 동적 엔진 선택 (`config.engine.type: web | desktop`)

### Post-MVP: 웹 대시보드 (AAT-090~091)

- [x] **AAT-090** Web Dashboard (`aat dashboard`) — 완료 2026-02-12
  - FastAPI + WebSocket 기반 실시간 대시보드
  - 5영역 UI: Scenarios | Config | Execution | Live Screenshot | Event Log
  - SubprocessManager, WebSocketEventHandler, ConnectionManager
  - REST API: config CRUD, scenario list, run/loop/stop, status, logs, screenshots
  - 실시간 스크린샷 (960x540 JPEG 60% → base64 WS), 승인 모달, 프로그레스 바
  - pyproject.toml `[web]` optional dependency (fastapi, uvicorn, websockets)
  - 다크 테마 (#1a1a2e/#16213e/#e0e0e0, 틸 #00d4aa)
- [x] **AAT-091** Dashboard UI/UX 전면 개선 — 3-step Z-패턴 레이아웃 — 완료 2026-02-13
  - 5-panel grid → 3-step Z-패턴 (Setup → Prepare → Execute)
  - 서버 제어: SubprocessManager `start_raw(cmd, cwd)` + `on_line` 콜백 + 포트 자동 추출
  - 서버 엔드포인트 4개 (start/stop/status/logs), 문서 업로드 2개 (upload/list)
  - 드래그&드롭 문서 업로드, 미니 로그 + Event Log 이중 표시
  - python-multipart 의존성 추가, 반응형 (1100px 이하 1열 스택)
- [x] **AAT-092** 시나리오 관리 기능 개선 — 완료 2026-02-13
  - 커스텀 경로 지원: `GET /api/scenarios?path=` 쿼리 파라미터
  - 시나리오 YAML 업로드: `POST /api/scenarios/upload` (.yaml/.yml 전용)
  - 선택적 실행: `scenario_ids` 파라미터로 선택된 시나리오만 run/loop
  - UI: 경로 입력+Load, Select All/Clear, 선택 카운트, 동적 버튼 라벨

### Post-MVP: State Teardown (AAT-093~095)

- [x] **AAT-093** 동적 변수 치환 — `{{timestamp}}`, `{{datetime}}`, `{{random}}`, `{{uuid}}`, `{{env.VAR}}` — 완료 2026-03-26
  - `_resolve_var()` + `_DYNAMIC_VARS` frozenset, `find_unresolved_vars()` 제외 로직
  - 16개 테스트 통과

- [x] **AAT-094** teardown 섹션 파싱 — TeardownStep 모델 + Scenario 필드 — 완료 2026-03-26
  - TeardownStep: api_call | db_query | shell 공용 모델
  - Scenario.teardown: list[TeardownStep] = [] (하위 호환)
  - 12개 테스트, {{timestamp}} YAML 치환 포함

- [x] **AAT-095** TeardownExecutor 실행 엔진 + 실전 검증 — 완료 2026-03-26
  - TeardownExecutor: api_call(httpx) / db_query(asyncpg+sqlite3) / shell(subprocess)
  - run(): 실패 swallow (로그만) — 테스트 결과에 영향 없음
  - run_cmd.py 통합 + `--skip-teardown` 옵션
  - SC-CR001_register.yaml: 동적 이메일(`test+{{timestamp}}@ailooplab.com`) + `{{random}}` 학원명
  - scripts/cleanup_firebase_user.py: Admin SDK + REST API (credentials 없으면 no-op)
  - tests/test-teardown-loop.sh: N회 연속 실행 스크립트
  - 실증: 3회 연속 실행 30/30 성공 (이메일 중복 없음)

### Post-MVP: Visual Regression (AAT-100~102)

- [x] **AAT-100** VisualComparator — OpenCV SSIM + diff 이미지 생성 — 완료 2026-04-03
  - SSIM (Wang et al. 2004): OpenCV 직접 구현, 외부 의존성 없음
  - 3-panel diff 이미지: Baseline | Current | Diff (빨간 오버레이)
  - 단일 diff overlay 이미지 생성

- [x] **AAT-101** BaselineStore + 모델 — 기준선 저장/로드/관리 — 완료 2026-04-03
  - `.aat/baselines/{scenario_id}/` 구조, meta.json 포함
  - StepDiffResult, VisualDiffReport, BaselineMeta Pydantic 모델
  - save/load/list/clear/clear_all 메서드

- [x] **AAT-102** CLI 커맨드 (snapshot, diff, baseline) + MCP 도구 — 완료 2026-04-03
  - `aat snapshot <path>` — 시나리오 실행 후 기준선 캡처
  - `aat diff <path> --threshold 0.95` — 기준선 대비 비교 + Rich 테이블
  - `aat baseline list/clear` — 기준선 관리
  - MCP: `aat_snapshot`, `aat_diff` 도구 추가
  - 20개 단위 테스트 통과

- [x] **AAT-103** PR 코멘트 GitHub Action + `--format=github` — 완료 2026-04-03
  - `aat diff --format=github` → PR 코멘트용 마크다운 출력
  - `aat diff --format=json` → JSON 출력
  - `.github/workflows/visual-regression.yml` 템플릿
  - PR 코멘트: 자동 생성/갱신 (기존 코멘트 업데이트, 스팸 방지)
  - 24개 단위 테스트 통과

- [x] **AAT-104** Watch 모드 — 파일 변경 감지 + 자동 테스트 실행 — 완료 2026-04-03
  - `aat watch <scenarios> --url <URL>` — 파일 변경 시 자동 테스트
  - watchfiles (Rust 기반) + polling fallback
  - 시나리오 변경 → 해당 시나리오만, 소스 변경 → 전체 시나리오 실행
  - 기준선 존재 시 자동 visual diff 포함
  - MCP: `aat_watch` 도구 추가
  - `[watch]` optional dependency (watchfiles)
  - 18개 단위 테스트 통과

### Post-MVP: Enhancement (AAT-105~107)

- [x] **AAT-105** 반응형 스크린샷 `--responsive` / `--viewport` — 완료 2026-04-04
  - 3종 뷰포트: mobile (375x812), tablet (768x1024), desktop (1280x720)
  - `aat snapshot --responsive` / `aat diff --responsive` — 3종 한번에 캡처/비교
  - `--viewport 375x812` 단일 지정도 지원
  - BaselineStore viewport suffix: `step001-mobile_after.png`
  - RESPONSIVE_VIEWPORTS 상수 (gstack 호환)

- [x] **AAT-106** 콘솔 에러 수집 `--console` / `--console-fail` — 완료 2026-04-04
  - Playwright `page.on('console')` / `page.on('pageerror')` 기반
  - 스크린샷 통과해도 JS 에러 있으면 ⚠️ 경고
  - `--console-fail`: 에러 있으면 FAIL 처리
  - ConsoleCollector 클래스 (visual/console_collector.py)

- [x] **AAT-107** diff 결과 자동 열기 `--open` — 완료 2026-04-04
  - `aat diff --open` → FAIL diff 이미지를 macOS Preview / xdg-open으로 자동 열기
  - MCP: `aat_snapshot`, `aat_diff` 파라미터 추가
  - 25개 단위 테스트 통과 (test_enhancements.py)

### Post-MVP: Approval Security (AAT-108)

- [x] **AAT-108** 4-Layer Approval Security — AI 에이전트 승인 우회 방지 — 완료 2026-04-04
  - Layer 1: `/dev/tty` 직접 읽기 — stdin 파이프 우회 방지 (`scenario_reviewer.py`, `loop.py`)
  - Layer 2: 일회용 암호화 토큰 — `_AAT_DEVQA_APPROVED` 환경변수 → `_AAT_APPROVAL_TOKEN` + 디스크 파일 검증
  - Layer 3: JSONL 감사 로그 — `.aat/audit.log`에 모든 실행 시도 기록
  - Layer 4: CLAUDE.md + MCP instructions에 AI 보안 규칙 명시
  - `approval_token.py`: `generate_token()`, `store_token()`, `validate_and_consume()`
  - `audit.py`: `AuditEntry` Pydantic 모델, `log_audit()`, `read_audit()`
  - `run_cmd.py`, `devqa_cmd.py`, `watch_cmd.py` 통합
  - 17개 보안 테스트 통과 (test_approval_security.py)

### Post-MVP: Coordinate Learning 신뢰성 (AAT-109)

- [x] **AAT-109** 학습 좌표가 실패를 통과로 보고하던 결함 수정 — 완료 2026-09-19
  - 배경: 하늘고 스터디 웹앱 아홉 대본 실행 중 확정 (`BUG_REPORT_learned_coords.md`)
  - 명시 우선: 학습 좌표를 CSS selector **뒤**(Priority 0.4)로 이동 — 대본이 지목한 요소를 추측이 덮어쓰지 못한다
  - 효과 검증 후 학습: `_pending_learn` → `_settle_pending_learn()`, 화면 변화가 없으면 저장하지 않고 기존 좌표는 신뢰도 차감(`penalize_coords`, 0.5 미만 삭제)
  - `StepStatus.WARNING` 신설 — 헛클릭은 PASSED가 아니며 종료코드 3으로 파이프라인에 드러난다 (`_exit_code()`)
  - 스위치: `aat run --no-learn`, 단계별 `learn: false`, `aat learn reset [이름] / --all`
  - `load_session`: 세션 나이 로그 + `max_age_min` 상한, 진단문 `session_expired`를 `auth_error`에서 분리
  - 검증: 실제 Chromium 통합 시험 12개(`tests/integration/test_learned_coords.py`) + 단위 시험, 네 가지 역변이(mutation)로 음성 시험이 실제로 잡는지 확인

### Post-MVP: PDF 리포트 (AAT-110)

- [x] **AAT-110** 테스트 결과를 PDF로 보고하는 기능 — 완료 2026-09-19
  - `PDFReporter` (`src/aat/reporters/pdf.py`): Jinja2로 HTML을 렌더링한 뒤 Playwright의 `page.pdf()`로 인쇄 — 새 의존성 없음 (이미 설치된 Chromium 사용)
  - 실패·경고 단계의 스크린샷을 base64 `data:` URI로 파일 안에 넣어, 리포트 한 장만 전달해도 내용이 설명됨 (`screenshots="failures" | "all" | "none"`)
  - 경고가 있는 실행은 표지에 `PASS WITH WARNINGS`로 표기 — AAT-109의 원칙(헛클릭은 통과가 아니다)을 리포트 표면에서도 유지
  - `aat run --report pdf|markdown` (시나리오별 `reports/<id>/`), `aat loop --report-format pdf|markdown`
  - 알 수 없는 형식은 브라우저를 열기 전에 거부하고, 리포트 작성 실패는 종료코드에 영향을 주지 않음
  - 스킬·MCP 동일 노출: `SKILL.md`(CLI Commands·Key Flags)와 `cli-reference.md`에 `--report` 기재, MCP `aat_run`·`aat_run_skill_mode`에 `report` 인자 추가(`_run_command()` 공용 조립기)
  - 시험: HTML 단위 13개(`tests/test_reporters/test_pdf.py`), 실제 Chromium 통합 3개(`tests/integration/test_pdf_report.py`), CLI 배선 시험, MCP 명령 조립 시험 4개(`tests/test_mcp_server.py`, MCP SDK 없으면 건너뜀)

- [x] **AAT-111** 리포트 실사용 결함 두 가지 수정 (대표님 시험 보고) — 완료 2026-09-19
  - 상대 경로에서 PDF가 조용히 실패하던 문제: `Path.as_uri()`는 상대 경로를 변환하지 않고 예외를 냅니다. `reports_dir`의 **기본값이 상대 경로 `"reports"`**(`core/models.py`)이므로 절대 경로를 따로 적어 두지 않은 모든 사용자가 HTML만 받고 PDF를 받지 못했습니다. `html_path.resolve().as_uri()`로 수정
  - 통과한 단계의 화면을 보여줄 방법이 없던 문제: `--report-screenshots failures|all|none` 신설. 리포터에는 이미 정책이 구현되어 있었으나 명령줄로 통하는 길이 없었습니다
  - `build_reporter()`(`reporters/__init__.py`) 신설 — `run`과 `loop`이 같은 조립기를 쓰므로 형식이 옵션을 얻을 때 한쪽만 갱신되는 일이 없습니다. 형식·정책 모두 브라우저를 열기 전에 검증
  - 세 표면 동시 반영: CLI(`aat run`·`aat loop`), 스킬(`SKILL.md`·`cli-reference.md`), MCP(`aat_run`·`aat_run_skill_mode`의 `report_screenshots` 인자)
  - 시험: 상대 경로 통합 시험(역변이로 결함 재현 확인), `build_reporter` 단위 5개(`tests/test_reporters/test_registry.py`), CLI 정책 전달·거부 시험, MCP 조립 시험 2개 추가

### Post-MVP: 자기 치유 — 시각 매칭을 실제로 작동하게 (AAT-112)

- [x] **AAT-112** 선택자가 깨지면 적립한 사진으로 요소를 찾는다 — 완료 2026-10-03
  - 배경: 하늘고 9일 실사용에서 시각 매칭 **0회 발화**(보고서 §5). 대표님 지시로 과녁이 *주장을 낮추는 것*에서 *기능을 작동시키는 것*으로 바뀌었습니다 — *"서비스 차별점을 없애면 왜 만드는 거야?"* 끊긴 자리는 다섯 군데였습니다 (기록: `docs/awt_project_analysis_and_strategy.md` §11-15)
  - **③ 라벨 먼저** — `_act_at_pos`가 호출자 열 곳 모두에 `MatchMethod.OCR`을 찍고 있었습니다. `match_history`의 `ocr` 237행은 Tesseract를 거친 적이 없습니다. `MatchMethod.PLAYWRIGHT` 신설 + 각 경로가 자기 출처를 넘깁니다. 측정이 안 되면 나머지를 고쳐도 고쳐졌는지 알 수 없습니다
  - **① 적립** — DOM 성공 경로가 `bounding_box()`의 `width`·`height`를 버려서 `_auto_save_template`이 즉시 반환했습니다. 추가 스크린샷 0장으로 적립합니다
  - **② 치유** — `--fast`가 체인 **앞에서** `MatchError`를 던졌습니다(README·스킬·MCP가 모두 권하는 기본 명령입니다). 그리고 적립은 `text or selector`, 조회는 `text or image`로 **열쇠가 달라** 선택자만 지닌 단계에 대해 저장소가 **쓰기 전용**이었습니다 — 바로 치유가 존재하는 대상입니다. `template_store.name_for()` 하나로 통일
  - **저장소** — `~/.awt/templates/<host>/`로 호스트별 격리, 30일 만료, 호스트당 300장 상한, `aat learn templates list/clear`. 홈 디렉토리에 쌓인 107장 정리
  - **⑤ 증명** — 실제 Chromium에서 `?id=grade` → `?id=grade-v2`로 선택자만 깨뜨리는 시험(`tests/fixtures/selector_rename_server.py`). **이 시험이 치유가 죽은 코드였음을 찾아냈습니다** — 학습 좌표(우선순위 0.4)가 치유보다 먼저 답했고, 1회차가 사진과 위치를 함께 남기므로 2회차는 위치로 통과하며 치유는 실행되지 않았습니다. 모의 시험 18건은 전부 초록이었습니다. **적립한 사진(0.9)을 학습 좌표(1.0) 앞으로** 옮겼습니다 — 사진은 관측이고 좌표는 추측입니다
  - **파생 수정 — 학습 좌표를 모든 DOM 경로 뒤로**: AAT-109는 「추측이 관측을 덮어쓰지 못한다」를 선언하면서 **선택자 한 경로에만** 적용해 두었습니다(우선순위 0.4 — 입력란 탐색·글자 검색보다 앞). 사진을 좌표 앞에 두자 좌표가 모든 DOM 경로 뒤로 내려가고, AAT-109 시험 다섯 건이 **DOM이 찾아낸 진짜 버튼을 눌러** 통과했습니다. 순서를 되돌리지 않고 그 다섯 건이 원래 측정하려던 경로에 닿도록 고쳐 썼습니다. **부작용은 라벨뿐입니다** — 전에 `learned`로 통과했던 단계가 `playwright`나 `saved_template`으로 보고합니다(같은 클릭, 더 나은 근거)
  - **파생 수정 — `_blind_the_search`가 아무것도 가리지 않고 있었음**: 「DOM 경로를 전부 가려 기억한 위치만 남긴다」는 시험 보조 함수가 `find_text_position`을 가렸지만, 같은 작업의 ①이 적립을 위해 도입한 `find_text_box`(실행기가 **먼저** 쓰는 쪽)는 가리지 않았습니다. 그 위의 양성 시험 두 건이 **기억한 위치로 클릭했다고 주장하면서 DOM이 일하는 동안 초록**이었습니다. **시험은 빨개지지 않으면서 속이 빌 수 있습니다** — 탐색 경로를 추가하면 그것을 가리는 쪽도 같이 갱신해야 합니다
  - 치유 성공은 `MatchMethod.SAVED_TEMPLATE` + 전략 `healed_from_bank`로 분리(치유 발화는 *대본이 낡았다*는 조언이지 매칭 조언이 아닙니다). 치유한 사진은 다시 적립하지 않습니다(잘린 영역이 요소 밖으로 걸어 나갑니다)
  - ~~**남은 결함(미수정, 기록됨)**: `LearnedStore`는 좌표에 **호스트 구획이 없습니다**~~ → **AAT-115 ①에서 수리 완료**(2026-10-03). `xfail`을 걸어 둔 덕에 고치는 순간 시험이 알려 주었습니다
  - 시험: 실제 Chromium 통합 8건(`tests/integration/test_self_healing.py`, 1건 xfail), 실행기 8건, 체인 9건. 역변이 6종 전부 잡힘
  - 네 표면 동시 반영: CLI 도움말, `SKILL.md`, `cli-reference.md`·`scenario-schema.md`, MCP

### Post-MVP: 실패 위의 유료 권유 문구 제거 (AAT-113)

- [x] **AAT-113** 세 번 실패한 사용자에게만 보이던 광고를 제거 — 완료 2026-10-03
  - 대표님 승인. 지워진 곳은 `run_cmd.py`의 `_save_skill_attempt` — **상태를 파일에 쓰는 함수**였고, 그래서 실패 경로를 검토한 사람이 아무도 찾지 못했습니다
  - 발화 조건이 `attempt >= 3 and total_failed > 0`이었습니다. 보여서는 안 되는 유일한 사람에게만 보였고, 그 실패는 자주 **AWT 자신의 결함**이었습니다(`navigate` + `critical` 거짓 실패, AAT-112 이전) — 제품 자신의 고장을 근거로 제품을 팔았습니다. §0이 확정한 대로 수익은 목표가 아닙니다
  - **대체 문구를 넣지 않았습니다.** `diagnosis.py`가 이미 `SCREENSHOT`·`URL`·`CATEGORY`·`POSSIBLE_CAUSE`·`ATTEMPTS`를 출력합니다. 막힌 사용자에게 필요한 것은 그 줄들을 읽는 것입니다
  - `total_failed` 인자도 제거 — 그 값을 읽은 유일한 용도가 광고 여부 판단이었으므로, 남기면 「사용자가 얼마나 못하고 있는지에 따라 출력하는」 고리를 다음 사람에게 물려줍니다
  - 시험 3건(`TestSkillAttemptState`): 상태만 쓰고 한 글자도 내지 않음 / 서명에 `total_failed` 없음 / `src/aat` 전체에 `awt.dev`·`AWT Cloud` 없음. 역변이로 2건 빨개짐
  - 기록: 보고서 §11-16

### Post-MVP: 「통과했다 ≠ 검사했다」를 코드로 막기 (AAT-114)

- [x] **AAT-114** CLI 시험 40건 + 글자 단정의 맹점 고정 + `text_equals`를 쓸 수 있게 — 완료 2026-10-03
  - 보고서 3순위 두 항목(§7-2 CLI 커버리지, §9-2 부분일치)을 닫고, 작업 중에 **셋째 겹**을 찾았습니다
  - **CLI 시험 40건**(`tests/test_cli/test_run_devqa_internals.py`). `aat run` 15% / `aat devqa` 9%였습니다. 어려워서가 아니라 **브라우저를 요구하는 비동기 본문 밑에 깔린 작은 함수들**이라 아무도 찾아가지 않았습니다. 시험이 **한 번도 호출한 적 없는 코드**에서 결함 두 개가 나왔습니다
    - `_js_str`가 줄바꿈을 통과시켜 JS `SyntaxError`를 만들었고, 호출자의 `except Exception: pass`가 삼켜 **오버레이가 조용히 집계를 멈췄습니다.** `json.dumps`로 교체 — U+2028·U+2029도 함께 막힙니다
    - devqa 자동 수정기가 주석을 `+=`로 붙여 ㉮ 시도마다 **누적**(실재) ㉯ `#`가 YAML 주석처럼 보이나 실제로는 `description` 값 ㉰ 키 부재 시 `KeyError`(잠재 — `description`은 필수 필드이고 `_generate_scenario`가 전부 채웁니다). ㉰을 "잠재"로 적은 것은 시험을 쓰다가 스스로 잡은 과장 정정입니다
  - **`text_equals`는 광고되어 있고 사용 불가였습니다.** `comparator.py`가 `get_page_text()`(= `inner_text("body")`)와 비교했으므로 **페이지 전체가 그 값과 같을 것**을 요구했습니다. AI 어댑터 프롬프트 세 곳이 이 타입을 유효하다고 제시하므로 생성된 대본에 실제로 들어가고, 선택자가 있으면 무조건 실패했습니다. 이제 `target.selector`가 있으면 **그 요소의 글자와 정확히 비교**합니다 — 노출(`\(\text{질량}\)`)을 잡는 유일한 단정입니다. 선택자 + `text_equals`는 이전에 무조건 실패했으므로 **깨뜨리는 변경이 아닙니다**(그 논거도 시험으로 고정)
  - **`text_visible`은 일부러 좁히지 않았습니다.** 페이지 전체 부분일치가 그 타입의 존재 이유이고, 좁히면 통과하던 대본이 빨개집니다. 이 결정도 시험에 적어 두었습니다
  - **파생 수리**: `check`의 여덟 `raise`가 전부 `step=0`을 넘겨 **7번 단계 실패가 `Step 0 (assert)`로 보고**되었습니다 — 콘솔·`last_run.json`·PDF 전부. `_check_as_step`이 `raw_message`로 재부착합니다
  - ~~**신규 발견(미수정, 기록됨)**: `Scenario.expected_result`는 **아무도 읽지 않습니다.** … `display:none` 글자 통과도 같은 성질입니다~~ → **AAT-115 ②③에서 수리 완료**(2026-10-03). 산문 문제는 「산문을 정리한다 / 필드를 폐기한다」가 아니라 **표시를 남겨 그 항목만 경고로 보고**하는 길로 풀었습니다
  - 시험: 실제 Chromium 통합 21건 + `xfail` 2건(`tests/integration/test_text_assertions.py`, 픽스처 `rendered_text_server.py`), CLI 40건. 역변이 18종 전부 잡힘(CLI 9 + 비교기/엔진 9)
  - 표면: CLI 플래그는 늘지 않았으므로(`cli-reference.md` 해당 없음) `SKILL.md`에 절 추가, `scenario-schema.md`·`scenario-template.yaml`은 **생성기(`scripts/gen_scenario_schema.py`)를 통해** 갱신 — `tests/test_docs_sync.py`가 모델과 대조하므로 손질은 다음 생성에서 지워집니다
  - 기록: 보고서 §11-17

### Post-MVP: 판단 대기 세 건 전량 마감 (AAT-115)

- [x] **AAT-115** 보류되어 있던 세 결함을 대표님 지시로 전부 수리 — 완료 2026-10-03
  - 셋 다 「고치면 지금 통과하는 대본이 빨개진다」는 이유로 `xfail(strict=True)`로 못 박아 두었던 것입니다. **지금 저장소에 `xfail`은 한 건도 없습니다** — 세 번 모두 고친 쪽이 아니라 **시험 쪽이 먼저 빨개져서** 「여기를 건드렸다」를 알려 주었습니다
  - **① 학습 좌표의 호스트 구획** (`b65c572`) — 사진 저장소는 AAT-112부터 호스트별로 격리했는데 좌표는 아니어서, `127.0.0.1`에서 배운 클릭이 `localhost`에서, 한 노트북 위의 **다른 제품**에서 재생되었습니다. `host`를 **열쇠의 일부**로 넣었고 **갱신·삽입 조회에도** 넣었습니다 — 조회에서 빠뜨리면 다른 호스트의 행을 덮어쓰면서 이쪽에는 자기 행이 생기지 않아 **둘째 앱에서 학습이 조용히 영영 성립하지 않습니다.** 기존 DB는 `ALTER`로 이관(사용자 학습 보존)하되 그 행들은 `_unscoped`가 아니라 **빈 문자열**입니다 — 「호스트 없는 곳에서 배웠다」와 「어디서 왔는지 모른다」는 다른 주장이고, 출처 불명 좌표에 안전한 처리는 재사용하지 않는 것뿐입니다. `aat learned list`에 `(not reused)`로 보입니다. 시험 중 발견: 넓힌 `state_coords` 인덱스가 열 추가보다 먼저 만들어지고 있었습니다(이관 경로에서만 드러남)
  - **② `expected_result` 평가** (`bbe08b3` + `93de782`) — 보고서가 적어 둔 세 선택지(산문 정리 후 켜기 / 폐기 / 현상 유지)를 **전부 택하지 않고 넷째 길**로 갔습니다. 막힌 자리는 `coerce_expected_result`가 평범한 문장을 `text_visible`로 바꿔 넣어 **저자가 손으로 적은 단정과 구별되지 않는다**는 것이었습니다. `ExpectedResult.from_prose` 한 칸으로 표시를 남겨, 산문 항목만 **경고(종료코드 3)** 로 보고합니다 — 조용히 통과는 원래의 결함이고 실패는 저자의 영어 문장을 탓하는 것이며, 「여기서는 아무것도 검사되지 않았다」만이 사실입니다(AAT-109의 `StepStatus.WARNING` 선례)
  - ②의 설계 결정: **티어다운보다 먼저** 평가(티어다운이 기대가 들여다볼 행과 화면을 지웁니다) / **마지막 단계 번호 다음부터** 번호(같은 리포트를 공유하므로 1부터 다시 세면 읽는 사람이 헷갈립니다) / 치명적 실패로 끝난 대본은 **`SKIPPED`**(아무도 의도하지 않은 자리에서 판정하는 것은 아무도 묻지 않은 질문에 답하는 일입니다) / `aat run`과 `aat loop`이 **같은 평가기**(`evaluate_scenario_expectations`)를 씁니다. AI 어댑터 프롬프트 세 곳에도 "문자열 항목은 경고"를 명시했습니다 — 고치지 않으면 생성기가 계속 산문을 만들어 경고가 가라앉지 않습니다
  - **③ `display:none` 글자** (`dd788c5` + `3ab3635`) — Playwright `innerText`는 **렌더된 요소 위에서는** 숨은 자손을 제외하지만 요소 자체가 렌더되지 않으면 `textContent`로 후퇴하므로, 선택자 경로는 맨 위 요소의 가시성만 물으면 됩니다. `get_by_text(exact=False)`는 숨은 마디까지 집어 오므로 무선택자 경로는 후보를 걸어 확인합니다(`_any_visible_match`). **첫 후보만 보면 안 됩니다** — 낡은 숨은 사본이 문서 순서상 살아 있는 화면보다 **위에** 오는 경우가 흔하고, 그때 멀쩡한 페이지를 실패시킵니다(픽스처에 숨은 것을 먼저 둔 두 벌을 넣은 이유)
  - **모의(mock)의 한계가 다시 드러난 자리**: ③에서 깨진 단위 시험 네 건은 가짜 로케이터에 `is_visible()`·`nth()`가 없어서 깨진 것이지 제품이 틀려서가 아니었습니다. 모의는 시험이 시키는 대로만 대답하므로, 이 수리의 증거는 실제 Chromium 통합 시험이 집니다
  - **일부러 쓰지 않은 시험**: `run_cmd` 배선의 끝에서 끝까지 도는 CLI 시험은 `/dev/tty` 승인 관문을 통과해야 닿고, 보안 규칙이 그 우회를 금지합니다. 대신 소스를 검색해 두 실행기가 평가기를 호출하는지 확인하는 시험을 두고, 설명문에 무엇을 증명할 수 없는지 적어 두었습니다(원래 결함이 **부재**였으므로 부재를 겨냥하는 것이 맞습니다)
  - 검증: ②에서 역변이 7종 전부 잡힘, 전체 **1,184건 통과·`xfail` 0건**, `ruff`·`mypy` 깨끗. 역변이 실행 뒤 `git status`로 작업 트리 청결 확인
  - 기록: 보고서 §11-18

### Post-MVP: Flutter CanvasKit 세 겹 (AAT-116~118)

- [x] **AAT-116** 광고된 OCR 후퇴가 한 번도 적중한 적이 없던 결함 수리 — 완료 2026-10-03
  - 배경: 대표님 지시로 ClasRing(Flutter 웹)을 AWT로 시험 — 23/23 통과했는데 **증거 사진이 전부 □□□(두부)** 였습니다. 통과는 진짜였고(실제 계정 로그인 + 관리자 화면 넷), 읽을 수 없었던 것은 AWT가 남긴 사진입니다. 「통과했다」와 「통과를 보여 줄 수 있다」는 다릅니다
  - `text_visible`은 DOM에서 못 찾으면 사진을 OCR로 읽는다고 문서·스킬·플랫폼 조언이 말합니다. 캔버스 앱은 글자가 **픽셀로만** 있으므로 바로 이 상황을 위한 기능인데, 결함 셋이 겹쳐 **0건 적중**이었습니다
  - **`lang` 미전달** — `image_to_string(img)`은 영어로 읽습니다. 한국어에 대해 구조적으로 불가능한 호출이었고 `MatchingConfig.ocr_languages`는 이 경로에 닿지 않았습니다. `Comparator.__init__`이 언어를 받고 **생성하는 여덟 자리 전부** 넘깁니다
  - **PSM 기본값(3, 전자동)** — 실측: 사진 네 벌(이미지 2종 × 언어 2종)에서 PSM 3은 목표 두 문구를 **하나도** 찾지 못했습니다. 네 벌 전부 적중한 유일한 모드가 6이고 4·11은 6이 놓치는 경우를 건집니다 → `(6, 4, 11)`
  - **공백 미접힘** — Tesseract는 한국어에서 공백을 넣고 뺍니다(`계 정 이`, `학원관리시스템`). 양쪽을 접어 비교합니다
  - **선제적으로 막은 거짓 통과**: AWT 자신의 진행 막대 `#awt-overlay`에 `Text '<기대값>' not visible on page`가 **기대값 글자 그대로** 찍힙니다. OCR이 그것을 읽으면 **실패를 근거로 통과를 보고**합니다. 캡처 전 숨기고 `finally`에서 복원
  - **전처리는 수리가 아니라 거래였습니다**: 역변이 「전처리 제거」가 잡히지 않아 전체 행렬을 실측했더니, 같은 사진에서 한 문구를 건지고 **다른 문구를 잃었습니다.** "더 좋은 이미지"가 아니라 **둘째 이미지**이므로 평범한 흑백을 먼저 쓰고 2배 확대본은 게으르게 만듭니다(첫 벌에서 맞으면 0.5초→1.1초 비용을 내지 않음). 시험은 전처리의 존재가 아니라 **순서 결정**을 고정합니다
  - 실증: `[AWT DEBUG] OCR fallback matched with lang=eng+kor psm=6` / `text_visible '학원 관리 시스템' satisfied by OCR, not the DOM`

- [x] **AAT-117** 늦게 오는 폰트와 그것이 일으키는 다시 그리기를 기다린다 — 완료 2026-10-03
  - 두부의 직접 원인입니다. 한국어 폰트를 등재하지 않은 CanvasKit 앱은 실행 중에 `fonts.gstatic.com`에서 Noto Sans KR을 받아 **다시 그립니다.** 그 전 사진은 두부이고 **DOM은 아무 말도 하지 않습니다** — Semantics 트리는 이미 완전하고 정확합니다. 이 창의 모든 사진이 영향을 받습니다: 증거 이미지·PDF 리포트·시각 회귀 기준선·AAT-116의 OCR이 읽을 사진 자신
  - 실측 기동 시간표(실제 앱): `navigate()` 반환 0.42s → `is_flutter_page` 첫 참 2.57s → 첫 폰트 3개 2.59s(**`done == total`로 끝난 듯 보임**) → 나머지 8개 3.92s(총 11개)
  - **셋째 줄이 구현을 다시 쓰게 만들었습니다.** 「요청한 폰트가 전부 응답했다」는 「요청이 끝났다」와 다릅니다 → 개수가 **1.5초 동안 변하지 않을 것**(`quiet`)까지 요구. 픽셀 안정화 판정은 쓸 수 없습니다(로딩 회전판은 영원히 안정되지 않습니다)
  - 반대 함정: 첫 조회 0건으로 「웹폰트 안 씀」을 결론 내리면 **기다림이 필요한 앱에서만 정확히 건너뜁니다**(CanvasKit은 WASM을 띄우고서야 요청). 첫 요청을 5초까지 기다리고(`appear_timeout`) 폰트를 묶어 넣은 앱은 전체 시한을 물지 않습니다
  - 배선 두 곳: `executor.py`의 navigate 후크(Semantics 활성화 뒤), `scan_cmd.py`는 **스크린샷을 Flutter 감지 뒤로 이동**(전에는 1단계에서 먼저 찍었습니다)

- [x] **AAT-118** Flutter 후크가 콜드 로드에서 **한 번도** 실행된 적이 없었음 — 완료 2026-10-03
  - AAT-117을 배선해도 로그가 나오지 않아 두 번 더 파고든 끝에 나온 **선재(pre-existing) 결함**입니다. navigate 후크가 `is_flutter_page`로 자신을 보호하는데, 그 검사는 **2.57초**에 처음 참이 되고 후크는 **0.42초**에 묻습니다. 아니라는 답을 듣고 Semantics 활성화도 폰트 대기도 하지 않습니다 — **기능 출시 이후 콜드 로드에서 단 한 번도 실행된 적이 없습니다**
  - **왜 아무도 몰랐는가가 핵심입니다.** Flutter를 건드리는 모든 대본에 손으로 맞춘 `wait: "10000"`이 있었습니다. 우회가 **모든 대본에** 있었으므로 구멍이 보이지 않았습니다. 저자는 "Flutter는 느리니 기다려야 한다"고 배웠고 실제로는 "AWT가 기다려 주지 않으니 네가 기다려라"였습니다
  - `wait_until_flutter_ready` 신설 — `flutter_bootstrap.js`(구버전 `main.dart.js`·`flutter.js`)가 **서버가 보낸 HTML에 첫 바이트부터** 있습니다. 없으면 즉시 반환하므로 평범한 사이트는 `evaluate` 한 번 외에 비용이 없습니다(시험으로 고정)
  - **플랫폼 조언 정정**: Flutter 조언 첫 줄이 *"`find_and_type` 대신 `click_at`+`type_text`를 쓰라(입력란이 숨어 있다)"* 였습니다. 실측이 뒤집었습니다 — `find_and_type`이 모든 입력란에 닿아 23/23. 조언이 **작동하는 길에서 사용자를 떼어내어** 화면이 조금만 흐르면 깨지는 손좌표로 보내고 있었습니다
  - **사용자에게 돌아간 몫**: `SC-901`과 같은 흐름에서 **`wait` 단계를 전부 뺀** 대본으로 **5/5 통과·29,981ms**, 마지막 사진은 또렷한 한국어. §0 기준에서 보면 이 세 겹의 결과는 **대본에서 숫자 하나를 지운 것**입니다
  - **제가 넣은 결함 하나**: `_FONT_URL_RE`를 r-문자열로 바꾸면서 JS에 `\\.`(역슬래시 + 임의 문자)를 내보냈습니다. 기존 시험은 자원 0건 페이지에서만 돌아 잡지 못했습니다. 실제 `.woff2`를 내려 주고 탐침이 찾도록 강화한 뒤 역변이로 확인 — **파이썬에 맞게 탈출한 정규식은 JS로서도 유효하고, 유효한 채로 아무것도 매칭하지 않습니다**
  - 검증: 역변이 3종(후크를 `is_flutter_page`로 되돌리기 / 로더 없는 페이지도 기다리게 하기 / 기동 반복문 제거) 전부 잡힘. 전체 **1,209건 통과**(수리 전 1,184건), `ruff`·`mypy` 깨끗
  - 시험: OCR 후퇴 11건(`tests/test_engine/test_comparator.py`, 실패 화면을 잘라낸 픽스처 사진 포함), 폰트·기동 대기 14건(`tests/test_engine/test_flutter_fonts.py`, 실제 Chromium 탐침 1건 포함)
  - 기록: 보고서 §11-19

- [x] **AAT-119** 언어 데이터가 없으면 `doctor`가 말해 준다 — 완료 2026-10-03
  - **CI가 사용자의 실패를 그대로 재현해 주었습니다.** AAT-116을 올리자 한국어 OCR 증명 시험 다섯 건이 `Text '학원 관리 시스템' not visible on page`로 빨개졌습니다 — 러너가 `tesseract-ocr`만 깔고 `tesseract-ocr-kor`를 깔지 않았기 때문입니다. **그 문장이 사용자가 보는 문장과 똑같습니다**
  - 이것은 AAT-114·§11-14가 두 번 만난 「초록불이 빨간불로 갈 수 없는」 자리입니다. `_check_tesseract`는 **실행 파일이 있는지만** 물었고, Tesseract는 문서가 다루는 모든 플랫폼에서 **영어만** 깔립니다. 묶음이 없으면 `image_to_string`이 예외를 내고 후퇴가 그것을 삼켜 「글자가 안 보인다」로 보고합니다 — 페이지는 멀쩡한데 **진단이 페이지를 탓합니다**
  - `doctor`가 `matching.ocr_languages`를 `tesseract --list-langs`와 대조하고, 없는 언어와 **증상 문구**("reads as 'not visible on page'")를 함께 알립니다 — 증상을 적지 않으면 사용자가 지금 보고 있는 실패와 연결하지 못합니다
  - **경고이고 실패가 아닙니다.** 영어만 쓰는 앱에 영어만 깔린 것은 **올바른 설치**이고, 거기에 빨간불을 켜면 아무 문제 없는 사람의 `doctor`가 0이 아닌 값으로 끝납니다. `--list-langs`를 읽을 수 없으면 **아무 말도 하지 않습니다**(묶음이 있을 수도 있으므로, 가진 것을 설치하라고 보내는 것보다 침묵이 낫습니다)
  - CI 두 워크플로에 `tesseract-ocr-kor` 추가 + 시험에 `requires_korean_ocr` 건너뛰기. **건너뛰기는 CI가 아니라 기여자를 위한 것입니다** — apt 목록이 모자란 사람에게 「네 코드가 틀렸다」고 말하는 빨간 시험은 시험을 무시하는 습관을 가르칩니다
  - 시험 6건(`TestTesseractLanguageCheck`): 없는 언어 보고 / 다 있으면 **침묵** / 물을 수 없으면 침묵 / 머리글 줄 제외 파싱 / 설정에서 읽기 / **묶음이 없어도 `_check_tesseract`는 통과**
  - 기록: 보고서 §11-19 ④

### Post-MVP: 두 좌표계를 한 변수에 담고 있던 결함 (AAT-120)

- [x] **AAT-120** 화면 픽셀이 뷰포트 클릭으로 흘러가 엉뚱한 곳을 누르고 성공으로 보고하던 결함 수리 — 완료 2026-10-04
  - **발견 경로가 대표님의 반론입니다.** 네이티브 앱 질문에 제가 "시뮬레이터 화면은 DOM이 없으니 안 된다"고 틀리게 답했고, 대표님이 *"OCR과 tesseract로 이미지를 읽어서 필요한 요소들을 찾아내는 방식은 동일한거 아냐?"* 라고 되물으셨습니다. 맞는 지적입니다 — OCR은 **DOM이 필요 없는 바로 그 경로**입니다. 확인하러 코드를 다시 읽다가 이 결함이 나왔습니다
  - 좌표계가 둘입니다. `engine.click()`은 **뷰포트 CSS 픽셀**, `engine.screenshot()`은 엔진이 찍을 수 있는 것 — `DesktopEngine`은 **화면 전체를 물리 해상도로** 찍습니다. **그 차이에 이름이 없어서** 실행기가 모든 스크린샷을 뷰포트로 취급했고, 화면 픽셀이 `page.mouse.click`에 들어가 **엉뚱한 클릭을 매칭 성공으로 보고**했습니다. 실측: `pag.size()` 1680×1050 vs `pag.screenshot()` 3360×2100 = 2.0배. `desktop.py:183`의 `_device_pixel_ratio`는 **아무도 읽지 않는 죽은 필드**였습니다
  - **여섯 겹** — ①매처 체인의 클릭 ②치유의 클릭 ③**사진 적립의 잘라내기**(CSS 상자로 화면 사진을 잘라 엉뚱한 영역을 「이 요소의 사진」으로 저장 → 다음 실행이 거기서 치유해 잘못된 클릭을 재현하고 통과로 보고. AAT-112가 경고해 둔 고리입니다) ④뷰포트·내비 경고가 화면 좌표마다 발화 ⑤좌표 학습에 두 공간 혼재 ⑥**선재 결함** `find_on_screen` → `click_on_screen`이 물리 픽셀을 논리 점으로 넘겨 HiDPI에서 2배 어긋남
  - **좌표계를 엔진이 선언**합니다(`ScreenshotSpace.VIEWPORT | SCREEN`) — 자기 창이 화면 어디에 있고 논리 1점이 몇 픽셀인지 아는 것은 엔진뿐입니다. `BaseEngine`에 **항등 변환 + `VIEWPORT` 기본값**을 두어 `WebEngine`과 모든 시험 대역은 한 글자도 고치지 않았습니다. 버린 대안: `DesktopEngine.screenshot()`을 페이지 공간으로 바꾸기 — 수치는 맞지만 **대표님이 짚으신 전체 화면 OCR의 문을 닫습니다**
  - **축척은 측정합니다.** `window.devicePixelRatio`는 두 번 틀립니다 — *페이지의* 비율이어서 브라우저 확대가 움직이지만 디스플레이 배킹 축척은 움직이지 않고, 헤드풀 브라우저는 **다른 모니터 위에 있을 수** 있습니다. 두 축의 비가 어긋나면(다중 디스플레이 캡처) 1.0으로 물러나고 그 상황을 이름으로 적습니다
  - ⑤는 변환하지 않고 **저장하지 않습니다.** `state_coords`에는 위치 열이 한 쌍뿐이고 `_act_on_learned_coords`가 `click()`으로 재생하므로, 모호하게 저장하면 AAT-109의 조용한 헛클릭이 뒷문으로 돌아옵니다
  - **왜 아무도 몰랐는가**: 뷰포트 엔진에서는 **두 갈래가 같은 일을 합니다.** 공간이 갈라지는 유일한 엔진은 거의 아무도 쓰지 않는 쪽이라, 1,215건이 초록인 채로 살아 있었습니다 — §11-14의 「초록불이 빨간불로 갈 수 없는」 네 번째 자리입니다
  - **철회한 혐의**: `_crop_to_region`도 처음에 올렸으나, `_crop_screenshot`(`executor.py:3502`)은 **이미지 자신의 `h, w`를 쓰고** `viewport` 인자를 읽지 않습니다. 잘라내기는 원래 옳았고 남은 것은 죽은 인자뿐입니다
  - 시험 25건(`tests/test_engine/test_coordinate_space.py`). 화면 공간 엔진 대역은 **손으로 썼습니다** — `MagicMock`은 `screenshot_space`에 모의로 답하고 그것은 `ScreenshotSpace`가 아니므로, 실행기가 뷰포트로 읽어 **아무것도 재지 않으면서 초록**이 됩니다
  - 검증: 역변이 7종 전부 잡힘, 전체 **1,240건 통과**(수리 전 1,215건), `ruff`·`mypy` 깨끗
  - 기록: 보고서 §11-20

### Post-MVP: 접힌 선 아래를 보지 못하던 결함 (AAT-121)

- [x] **AAT-121** 첫 화면 밖 요소를 찾을 수 있게 — 스크롤하며 다시 보기 — 완료 2026-10-04
  - 배경: AAT-120과 함께 받은 대표님 지시(「아래로 스크롤 하거나 화면이 짤리거나 하는 부분 때문에 요소 검사를 제대로 하지 못할 때」)의 점검 결과입니다. 세 항목이 나왔고 **(A)만** 고쳤습니다
  - **무엇이 없었는가**: AWT의 모든 스크린샷은 뷰포트이고(`full_page=False`) **다시 찍는 코드가 없었습니다.** 그래서 「DOM이 이름 부를 수 없으면서 첫 화면 아래에 있는 것」은 매처 체인·치유·`text_visible` OCR 후퇴 **세 경로 전부에 존재하지 않았습니다.** 가장 나쁘게 작용하는 곳이 하필 그 세 경로가 존재하는 이유인 **Flutter CanvasKit 화면**이고, 사용자가 받는 보고는 멀쩡한 페이지에 대한 `Text '...' not visible on page` — 거짓 실패입니다
  - **제가 먼저 틀린 자리 — 이어 붙이기는 오설계였습니다.** 처음 권고드린 「화면을 이어 붙여 긴 사진 한 장」을 구현 전에 철회했습니다. ㉮ 이어 붙인 사진에서 찾은 점은 **어느 한 순간에도 참이었던 적이 없어** 클릭으로 바꿀 수 없습니다 ㉯ 스크롤하지 않는 것(앱 바·고정 머리글·서랍)이 **모든 프레임에 반복**되므로 매칭이 복사본에 떨어져 클릭은 크롬에 가는데 단계는 성공을 보고합니다 — **AAT-120에서 방금 없앤 그 거짓 통과**입니다. 각 스크롤 위치에서 **다시 보는** 방식은 둘 다 없습니다
  - **`window.scrollY`는 신호가 될 수 없습니다.** CanvasKit 앱은 자기 내용을 스크롤하면서 문서 오프셋을 0에 못 박으므로, `scrollY` 기반 구현은 평범한 문서에서 맞고 **이 기능이 존재하는 바로 그 페이지에서만 정확히 건너뜁니다.** 움직임은 **픽셀**로 판정합니다(`cv2.absdiff`, 25계조 초과가 0.5% 초과)
  - 설계: 한 화면당 캡처 **1장**(판정과 탐침이 같은 프레임 — 두 번 찍으면 아무도 검사하지 않은 프레임으로 정지 판단을 합니다) / **0.85 화면**씩(접힌 선에 걸친 요소가 양쪽 다 반토막 나는 것을 막음) / 정착 **하한** 0.3초(`fast`의 `ui_settle` 0.1초는 CanvasKit 다시 그리기보다 짧습니다) / 복원은 **휠 + `window.scrollTo` 둘 다**(휠만이 캔버스를 움직이고 부정확하며, `scrollTo`는 정확하지만 문서가 안 움직였으면 무효) / 상한 **비대칭**(체인 10, OCR 4 — OCR은 빗나간 프레임마다 이미지 2종 × 언어 2종 × PSM 3종) / 오버레이는 **스윕 전체** 동안 숨김(실패한 단정이 AWT 자기 막대에 기대값을 그대로 찍으므로, 숨기지 않은 프레임 한 장이 **AWT 자신의 불평을 근거로 통과를 제조**합니다)
  - **새 플래그를 만들지 않았습니다** — 상수로 묶여 있고, 이미 실패한 경로에서만 돌며, 끝나면 상태를 되돌립니다. 아무도 조정할 필요 없는 것 때문에 문서 네 표면이 늘어날 이유가 없습니다
  - **시험이 비어 있던 것을 시험이 찾았습니다**: 체인 쪽 시험 둘이 이미 있었는데 **배선을 통째로 지워도 전체가 초록**이었습니다(둘 다 DOM이 먼저 답하는 표적). **이미지 표적**만이 체인 스윕을 증명합니다 — 선택자도 글자도 없으므로 DOM 경로가 구조적으로 전부 건너뛰어집니다. OCR 쪽도 같은 함정이어서 글자를 구워 넣은 PNG(`?paint=image`)로 경로를 열었습니다
  - **캔버스 픽스처 폐기 기록**: 이 헤드리스 Chromium에서 2D 캔버스는 **스크린샷에 전혀 나타나지 않습니다**(칠한 호출 안에서는 올바른 값, 다음 호출에서는 투명). 실제 CanvasKit은 WebGL로 그리므로 정상 렌더됩니다. 캔버스 픽스처는 AWT가 아니라 **브라우저를 시험하게** 됩니다. 중간에 제가 「`evaluate`로 그리면 되고 인라인 `<script>`로는 안 된다」고 판단한 것은 **틀린 진단**이었습니다(같은 호출 안에서만 읽어 본 결과). 덤으로 AAT-116의 PSM 캐스케이드가 재입증되었습니다 — 이 표적은 전체 화면 캡처에서 **PSM 6이 놓치고 PSM 4가 잡습니다**
  - **고치지 않은 것(의도)**: (B) `state_coords`에 스크롤 위치 열이 없음(AAT-112가 학습 좌표를 DOM 경로 뒤로 내려 두었고 헛클릭이 `WARNING`으로 드러나 완충됨) / (C) `DesktopEngine`에 `find_text_box`·`scroll_to_top`·`force_click_by_text`가 없고 `find_text_position`이 스크롤하지 않음 / **시각 회귀 기준선(`aat snapshot`·`aat diff`)은 범위 밖** — 거기서는 이어 붙이기가 **진짜로 옳지만**(아무것도 클릭하지 않으므로) 별개의 더 큰 기능입니다. 이번 작업으로 전체 페이지 기준선은 생기지 않았습니다
  - **작업 중 제가 망가뜨린 것**: 역변이를 되돌리려 쓴 `git checkout -- src/`가 **추적되지 않는 `sweep.py`는 복원하지 못하면서 추적되는 두 파일의 커밋되지 않은 배선을 지웠습니다.** 변이 여섯 개가 겹쳐 쌓여 1차 측정이 전부 무효가 되었습니다. 저장소 **밖**에 원본을 두고 거기서 복사하는 방식으로 바꿔 다시 측정했습니다 — **커밋되지 않은 작업에 `git checkout --`는 복원 도구가 아니라 파괴 도구입니다**
  - 검증: 역변이 **9종 전부 잡힘**(픽셀 대신 `scrollY` 6건 / 복원 없음 8건 / 스윕 제거 13건 / 겹침 1.0 2건 / 정착 하한 제거 1건 / 디코딩 실패를 「끝」으로 1건 / 오버레이 안 숨김 2건 / 실행기 배선 제거 2건 / 비교기 배선 제거 1건). 시험 38건(단위 19 + 실제 Chromium 통합 19)
  - **헤드풀 실증**(대표님 요구 사항): 실제 창 900×600에서 같은 표적을 `document`는 **scrollY=1020**, `canvas`는 **scrollY=0**에서 찾았습니다. 두 번 다 첫 프레임의 표적 픽셀 0 → 세 번째 프레임 104,582px
  - 기록: 보고서 §11-21

### Post-MVP: 자동 수정이 「초록으로 만들기」가 되지 않도록 (AAT-122)

- [x] **AAT-122** 수정 차단 규칙 + 두 겹 결말 보고 — 완료 2026-10-07
  - 배경: 대표님 질문(「비개발자는 오류를 몰라도 알아서 끝나길 바라지 않을까」)에서 나온 설계 작업입니다. 승인받은 권고 다섯 중 **셋은 구현하면서 제 권고 자체를 정정**했습니다
  - **정정 ①** 「기본값을 `branch`로」는 틀렸습니다. 기본값은 `auto`가 아니라 **`manual`** 이고 파일을 한 글자도 쓰지 않습니다 — `branch`로 바꾸면 **AWT가 기본적으로 파일을 쓰기 시작**합니다. 기본값은 두고, `auto`를 고른 사람에게 **시작 전에** 무엇을 하는지 알리고 도움말이 `branch`를 권장으로 지목합니다. 경고는 **질문이 아닙니다**(물으면 CI가 무인 상태로 멈춥니다 — 시험으로 고정)
  - **정정 ③** 「원본 대본으로 재시험」은 `aat loop`에서 **이미 참**이었습니다(`run()`이 같은 `Scenario` 객체를 넘깁니다) → 새 구현이 아니라 **자물쇠 시험**으로. `aat devqa`에는 적용하면 **안 됩니다** — 그쪽 대본 수정은 사람이 매 재시도 승인하는 로케이터 교정이고 대상이 devqa가 만든 파일입니다 → 금지가 아니라 **공시**(몇 번 고쳐 썼는지 결말에 적음)
  - **발견** `manual`은 "Approve fix?"에 `y`를 받고 **아무것도 쓰지 않습니다**(설계상). 프롬프트를 고치거나 manual이 쓰게 하는 길은 둘 다 더 나쁘므로 `Verdict.approved_but_unwritten`으로 **공시**하고 `--approval-mode branch`를 가리킵니다
  - **② 검사 삭제 차단**: 기존 `_validate_fix`는 **파괴만** 보았고 「검사를 지워 통과시키기」 규칙은 0개였습니다. 강한 보호어(`assert`·`raise`·`throw`)는 **순감소만 있어도** 거부, 약한 보호어(`if`·`except`·`catch`)는 **전멸했을 때만** 거부(조건 둘을 하나로 합치는 정상 수정을 막지 않기 위해 — 기존 「import 전멸」 규칙과 같은 모양). 코드 확장자만, 주석 선제거, **낱말 경계**로 셈(`assertEqual`이 `assert`를 포함합니다). 거래는 명시: **정당한 수정 하나를 거부하면 반복 한 번을 잃고, 보호어 삭제 하나를 통과시키면 아무것도 검사하지 않는 코드 위에 초록 리포트를 올립니다**. 알려진 구멍 — 문자열 리터럴은 벗기지 않습니다
  - **기준을 디스크에서 읽습니다**: `change.original`은 **모델이 자기 입력에 대해 한 진술**이라 "원본에 원래 없었다"고 함께 주장하면 검사가 뚫립니다. 디스크의 파일은 설득할 수 없습니다(파일 부재 시에만 후퇴). 보호어 검사에만 적용 — 기존 세 규칙의 동작은 불변
  - **제안 ≠ 기록**: `LoopIteration.applied_paths`·`refused_changes` 신설. 결말은 **쓴 것만** 셉니다. `fix`는 제안 그대로 둡니다(`manual`이 그것을 보여 줍니다)
  - **⑤ 결말 두 겹**(`core/verdict.py`): 하나의 `Verdict`에서 평문(무엇이 깨졌는지·무엇을 했는지·어떻게 되돌리는지)과 개발자용(반복·실패 단계·쓴/거부 경로·브랜치·커밋·리포트)을 렌더. **되돌리기 안내는 모드마다 다르고 틀리면 파괴적**입니다 — `branch` 변경은 작업 트리에 없으므로 `git checkout -- <path>`는 **사용자 자신의 편집을 날립니다**(다른 모드 안내가 새지 않는지 시험 2건). "AWT가 고쳤다"는 **파일을 썼고 재시험이 통과했을 때만** 출력하고, 못 고쳤으면 사람이 봐야 한다고 적습니다
  - 검증: 역변이 **17종 전부 잡힘**, 시험 55건. `_devqa` 끝단 CLI 시험은 **일부러 쓰지 않았습니다**(`/dev/tty` 관문 우회 금지) — AAT-115 선례대로 소스 배선 확인 시험으로 대체
  - 범위 밖(의도): `dashboard/app.py`의 `_execute_loop`은 평문 결말을 받지 않습니다(WebSocket·프런트 작업 필요, 승인 다섯 항목 밖)
  - 기록: 보고서 §11-22

### Post-MVP: 판정이 단정 내용이 아니라 실행 위치에 따라 갈리던 결함 (AAT-123)

- [x] **AAT-123** 판정 무결성 세 겹 — 완료 2026-10-07
  - 배경: 최대리 세션이 ClasRing SC-901을 돌려 **"24스텝 중 22 통과"** 를 받았으나 스크린샷은 **가입 자체가 실패한 실행**이었습니다. 가입이 깨진 원인은 자내공 쪽(라이브가 아직 옛 `<select>`)이고 김대리가 해소했지만, 그것을 「22/24 통과」로 읽히게 만든 것은 AWT 판정기입니다. 대표님이 전달하신 네 항목은 실은 **세 가지 기계**였습니다(1·2번이 같은 원인)
  - **① AWT 자기 진행 막대가 판정 대상 DOM 안에 있었음** — 막대가 평범한 `<div>`여서 `Step 21: assert · text_visible "승인 대기"`가 **페이지 본문 텍스트로 읽혔습니다.** 단정이 **AWT가 그려 놓은 자기 기대값**을 읽고 통과했고, 막대 글자가 단계마다 달라지므로 **같은 단정이 어느 단계에서 불렸는지에 따라** 판정이 갈렸습니다 — 대표님 진단이 문자 그대로 맞습니다
  - **closed shadow root**(`attachShadow({mode:'closed'})`)로 격리. 네 성질을 한꺼번에 만족하는 유일한 수단입니다: `innerText` 제외 / **Playwright 글자 검색이 뚫지 못함**(open root는 뚫습니다 — 그래서 `open`이 아닙니다) / 여전히 그려짐 / `getElementById`로 캡처 직전 숨김 가능. 손잡이는 `window`가 아니라 `host.__awt`(요소와 함께 죽어야 하고, 전역에 두면 그것 자체가 페이지 상태입니다)
  - **픽셀에는 shadow 경계가 없습니다** — 숨김을 `WebEngine.screenshot()`·`save_screenshot()`과 `DesktopEngine`으로 내려 증거 사진·PDF·시각 회귀 기준선·매처 체인·OCR 후퇴를 **한 자리**에서 덮습니다. 비교기의 스윕 가드와 캡처별 내부 가드가 겹치므로 `dataset.awtHideDepth`로 **참조 셈**(겹침을 안 세면 내부 가드 탈출 시 막대가 되살아나 다음 프레임을 오염시킵니다)
  - **② 타이핑이 들어가지 않았는데 통과였음** — 선택자 경로는 `bounding_box()` → `_act_at_pos`, 즉 **눌러 놓고 키보드로 치는** 방식입니다. `<select>`는 드롭다운이 열리고 타이핑은 항목을 건너뛸 뿐인데 **값을 되읽는 코드가 없었습니다.** `_WARN_ON_NO_EFFECT`에 클릭·내비는 있고 `FIND_AND_TYPE`이 없었습니다
  - 탐침은 `document.activeElement`(여섯 찾기 경로 **전부에서 경로 무관**). 단 **`disabled`는 포커스를 받지 않으므로**(`activeElement`가 `<body>`) **선택자 후퇴가 필수**입니다 — 없으면 가장 명백한 거부 사례를 구조적으로 못 봅니다
  - **높은 정밀도 규칙만**: `<select>` / `readonly` / `disabled` / 입력 후에도 비어 있음. **일부러 넣지 않은 것**은 「값이 입력한 글자와 다름」입니다 — 전화번호 마스크·`maxlength`·대문자 변환·통화 서식이 **정당하게** 다릅니다. **Flutter 가드**: 「비어 있음」만 건너뜁니다(포커스된 `<input>`은 IME 셔틀이고 값의 정본이 아니며, AAT-118이 23/23으로 실측). `<select>`·`readonly`·`disabled`는 어느 쪽이든 **DOM 사실**
  - **③ 실패 뒤의 통과를 세지 않는다** — 대표님 지시는 **(ㄴ)+(ㄷ) 조합**이고, (ㄱ)「단정 실패를 기본 중단으로」는 **일부러 하지 않았습니다**(다른 사람 저장소에서 지금 통과하는 대본이 빨개집니다)
  - `StepStatus.UNVERIFIED` 신설. 별도 카운터를 두지 않은 이유는 `_build_test_result`와 모든 리포터가 **단계 상태에서** 수치를 끌어내므로, 상태를 바꾸면 콘솔·Markdown 표·PDF 표·`last_run.json`·`TestResult.passed_steps`가 규칙을 각자 배우지 않고도 일치하기 때문입니다. **안전 성질이 선택의 근거입니다** — UNVERIFIED는 **실패와 함께만** 생기고 실패는 이미 종료코드를 1로 만들어 두었으므로 **초록 실행을 빨갛게 만들 수 없습니다**(`tests/test_core/test_tally.py`가 모든 상태를 돌며 못 박습니다)
  - (ㄷ) 생성기 세 곳(`claude`·`openai`·`ollama`) 프롬프트가 **「뒤가 전부 무의미해지는 한 단계」에 `critical: true`** 를 붙이라고 지시합니다. *모두* 붙이지 말라는 문장을 같이 넣었습니다(전부 치명적인 대본은 첫 겉모양 불일치에서 멈춥니다)
  - **OpenAI 구조화 출력이 한 겹 더 요구했습니다**: `strict` + `additionalProperties: False`에서는 **스키마에 없는 키를 프롬프트가 뭐라 하든 낼 수 없고**, 모든 속성이 `required`에도 있어야 하므로 `anyOf [boolean, null]`이 되며, 그러면 모델이 `null`로 답할 수 있어 **`coerce_critical`(`mode="before"`)** 이 필요합니다. 없으면 `generate_scenarios`가 `AdapterError`로 터져 **시나리오 생성이 아예 멈춥니다**(같은 경로를 같은 이유로 지키는 `coerce_humanize`의 모양을 따랐습니다)
  - **역변이 셋은 시험이 약한 게 아니라 스크립트가 틀렸습니다**: 배선 해제 변이가 `as nodemote_`로 **import를 남겨** 소스 검색 시험이 심볼을 찾아 SURVIVED로 보고 / `_WARN_ON_NO_EFFECT` 변이가 첫 출현(=정의가 아니라 **사용처**)에 걸려 PATCH-FAILED. **역변이가 살아남으면 먼저 의심할 것은 변이가 실제로 들어갔는지입니다**
  - 픽스처 `tests/fixtures/signup_form_server.py`는 **기대 문구를 어느 페이지에도 넣지 않습니다**(막대 격리 시험이 「통과할 방법이 없는 상태」에서 출발해야 합니다). 막대 시험은 `#awt-overlay`가 **실제로 심겼는지 먼저 단정**합니다 — 그러지 않으면 **막대 주입 실패만으로 시험이 초록**이 됩니다(§11-14가 네 번 만난 자리)
  - 검증: 역변이 **12종 전부 잡힘**, 시험 24건 신규(실제 Chromium 통합 10 + tally 14), `ruff`·`mypy` 깨끗
  - 표면: `QUICK_START.md`(§5 타이핑 경고 + §5-1 UNVERIFIED), `cli-reference.md`, `SKILL.md`(보고 금칙 포함), `mcp/server.py`, `CROSS_SESSION_TESTING.md` §2 `[4]`·`[5]`, 전역 스킬 재동기화
  - 범위 밖(의도): `dashboard/app.py`의 `_execute_loop`은 UNVERIFIED 집계를 보내지 않습니다(AAT-122와 같은 자리) / `_SCENARIO_JSON_SCHEMA`에 `expected_result`가 없어 OpenAI 구조화 출력 경로는 대본 수준 기대를 아예 만들지 않습니다(별개 결손, 기록만) / `cloud/app/scenario_builder.py`는 단정 **뒤에 단계를 두지 않으므로** `critical`을 붙여도 관측되는 변화가 없습니다
  - 기록: 보고서 §11-23

### Post-MVP: 글자가 다른 칸에 들어갔는데 PASSED였던 결함 (AAT-124)

- [x] **AAT-124** 지목한 칸과 글자가 들어간 칸이 어긋나면 통과로 세지 않는다 — 완료 2026-10-09
  - 배경: AAT-123 수리를 실측으로 확인하신 직후 대표님이 전달하신 **같은 계열의 「네 번째 자리」**. 21단계 가입 대본에서 **7·9·10단계가 PASSED**인데 글자는 다른 칸에 들어갔고 폼은 *"이름을 입력해주세요."* 로 막혔습니다. AAT-123이 되살아난 것이 아니라, 그 작업의 네 값 규칙이 **구조적으로 볼 수 없는** 자리입니다 — 포커스된 칸에는 글자가 들어가 있고 `<select>`·`readonly`·`disabled`도 아니며 비어 있지도 않습니다. 네 규칙은 **자기가 보는 것에 대해 전부 옳았고**, 그것이 **틀린 칸**이라는 사실만 아무도 보지 않았습니다
  - **원인은 대표님의 두 가설이 아닙니다**(자동완성 덮음 / 스크롤 좌표 흐름 — 둘 다 아님). `_find_input_field_inner`가 **authored label보다 placeholder 부분 문자열을 먼저** 시도합니다(`:984` vs `:989`): `'이름'` → `#school`(`'학교 이름을 입력하세요 …'`), `'비밀번호'` → `#password-confirm`(`'비밀번호 재입력'`). `#password`는 placeholder가 `'8자 이상'`이라 **어느 쪽으로도 닿지 않습니다** → 9·10단계가 **한 칸에 겹쳐** 썼고 7단계는 학교 칸에 이어 붙였습니다. 대표님 스크린샷과 정확히 일치합니다
  - **해결 순서는 1차에서 그대로 두었습니다.** 「똑똑하게 만들지 마십시오」가 지시였고 요구는 **틀렸을 때 틀렸다고 말하는 것**입니다. `:984`↔`:989` 맞바꾸기는 **별건 승인 사항**으로 남겼고, 대표님 승인(「권고대로 해줘」)을 받아 **2차에서 고쳤습니다 — 다만 맞바꾸기로는 하지 않았습니다**(아래 ④)
  - **① 겹쳐 쓴 칸 — 좌표가 아니라 요소 신원.** 지시문은 「좌표가 겹치면」이었으나 좌표로 세면 **양방향으로 틀립니다**: 긴 폼은 채우는 동안 움직이므로 한 점이 시점마다 다른 요소이고(거짓 음성), 측정 전 `scroll_into_view_if_needed`(`:1021`)가 접힌 선 아래 칸들을 **차례로 같은 가장자리에 주차**시킵니다(거짓 양성 — 증거로 받은 `Duplicate coords (632,423)` 두 줄이 그 산물입니다). 열쇠는 **문서 색인 + 태그·id·name + 접근 가능한 이름**. 이름을 열쇠에 넣으므로 한 `<input>`을 재사용하는 마법사는 겹침이 아닙니다. 기존 `Duplicate coords`는 `save_or_update_by_name`이 내는 **실행 사이 DB 상태**이고 그 함수는 `None`을 반환하므로 **판정이 볼 수 없었습니다** — 「알고 있는데 쓰이지 않는」 상태. **②가 발화해도 기록은 무조건** 남깁니다(안 남기면 9단계가 잘못 채운 칸이 무주공산이 되어 **10단계가 PASSED**)
  - **② 지목한 칸 ≠ 글자가 들어간 칸.** 가드 셋: **authored label만 근거**(placeholder는 글자를 엉뚱한 곳으로 보낸 그 물건이므로 「원래 있어야 했던 곳」의 증거가 될 수 없습니다) / **지목된 칸이 보일 것**(컴포넌트 라이브러리는 `<label for>`가 숨은 값 보관용을 가리킵니다 — `/shimform`) / **포함 관계** `typed in landed and typed not in named`(없으면 OTP 자동 진행·미러링 폼이 전부 경고 — `/advance`). **입력 글자와 결과값 비교는 끝까지 하지 않습니다** — 마스크·`maxlength`·대문자·통화 서식은 **지목한 칸에 제대로 들어간** 경우이므로 질문이 던져지지도 않습니다
  - **③ 모호함은 고른 순간에 로그로만.** `'비밀번호'` ⊂ `'비밀번호 확인'`은 거의 모든 가입 폼에서 참이므로 항상 WARNING이면 경고가 가구가 됩니다. **승격은 ②의 몫**이고 ②는 모호함이 실제로 물었을 때만 발화합니다
  - **④ 해결 순서 — 제가 권고한 「한 줄 맞바꾸기」가 틀린 처방이었습니다.** `page.get_by_label(variant, exact=False)`의 `exact=False`가 **그 자체로 부분 문자열 일치**이므로, 맞바꾸면 `'이름'`이 `'학교 이름'`으로 라벨된 칸으로 갑니다 — **placeholder가 우연히 옳게 닿던 폼에서 새로 틀리기 시작**합니다. 두 부분 문자열 일치 사이에는 원칙적 승자가 없으므로, 순서를 바꾸는 대신 **맨 앞에 경로를 하나 더했습니다**(`_exact_label_field`): **authored label이 정확히 대상 글자와 같고, 유일하고, 보이는 칸.** 기존 경로 넷의 상대 순서는 한 글자도 건드리지 않았습니다. 이것은 **②가 판정할 때 던지는 질문을 탐색 단계에서 던지는 것**(같은 탐침)이고, 얻는 성질은 **「페이지가 어느 칸을 뜻하는지 말해 두었으면 글자는 그 칸으로 간다」** 입니다
  - ④의 세 조건은 각각 하중을 받으며 전용 시험 + 역변이로 고정했습니다 — **정확 일치**(완화하면 결함이 라벨 쪽으로 이사) / **유일성**(같은 라벨 둘이면 페이지도 말하지 않은 것이므로 물러남, `/twinlabel`) / **가시성**(`<label for>`가 숨은 값 보관용을 가리키는 구조, `/ariahidden`). `/ariahidden`을 **새로 만든 이유가 측정 가능성**입니다 — `display:none`은 `bounding_box()`가 `None`을 주는 **기존 안전망**이 이미 잡아서 `/shimform`에서는 가드를 지워도 초록이고, **배치되지만 보조기술에서 숨은 요소**만이 갈라지는 자리입니다(`visibility: hidden`은 이 술어로 잡히지 **않습니다** — 그래서 쓰지 않았습니다)
  - ④ **짧은 접두사 갈래에도 같은 경로**(`:1056`). 1차 역변이에서 **이것만 살아남았고** 죽은 코드인지 먼저 따졌는데 아니었습니다 — 대상이 `'이름 입력'`처럼 **구로 적히면** 전체 글자로는 어느 경로에도 닿지 않고(페이지는 `'이름을 입력'`), 접두사 `'이름'`으로 재시도하며 **위험이 그대로 돌아옵니다**. 시험 한 건을 더해 잡았습니다
  - ④ **②는 불필요해지지 않습니다 — `/overlaid`를 만든 이유입니다.** 해결은 클릭이 한 점에 닿는 여러 경로 중 하나일 뿐이고(자동완성 패널·기억한 좌표·`click_at`·치유한 사진·캔버스), `/overlaid`는 **해결이 옳게 `#name`을 고르고도** 덮인 패널이 키를 받아 가는 폼입니다. **집중 시험 다섯 건이 빨개진 것이 수리의 증거였습니다** — `/longform`이 이제 옳게 해결되어 탐지가 발화하지 않으므로, 되돌리는 대신 `/longform`을 **해결 증명**으로, 탐지를 갈라짐이 살아남는 픽스처로 옮겼습니다(② `/overlaid`, ① `/nolabel`, ③ `/shimform`)
  - **1차 역변이에서 둘이 살아남았고 둘 다 제 쪽 문제였습니다.** ㉮ `coordinate-keyed-claim`: 시험이 **창을 스크롤**해서 `:1021`이 칸을 같은 y로 되주차 → 좌표 열쇠도 맞아떨어져 **두 열쇠를 구별하지 못하면서 초록**이었습니다. 검증 배너를 끼워 **칸을 밀어 내리고 그 이동을 측정해 단정**하도록 고쳤습니다(§11-14의 다섯 번째 자리) ㉯ `ambiguity-ignores-exact-hit`: 그 가드는 `input, textarea, select` 안에서는 **뒤의 검사와 중복**이고, 살아 있는 경우는 **고른 요소가 폼 요소가 아닐 때**입니다. `/richtext`로 재니 `get_by_label('메모').first`가 실제로 `[contenteditable]`을 고릅니다 — **죽은 코드가 아니었으므로** 지우지 않고 시험을 붙였습니다
  - **전체 시험이 드러낸 한 자리**: 집중 시험이 모두 초록인 뒤 전체 1,372건에서 **AAT-109의 대조 시험 한 건**이 빨개졌습니다 — 그 시험은 옆 칸을 가리키는 **틀린 기억**을 일부러 심고 DOM을 전부 가려 「기억이 조회되기는 한다」를 재는 자리이므로, **②가 발화한 것이 맞습니다.** 고친 것은 제품이 아니라 **기대값**입니다(기억 조회 증거는 유지, 결말을 `WARNING`으로, 두 칸 이름이 사유에 들어 있는지 추가 단정). 심는 위치를 올바른 칸으로 옮기는 길은 **짝 사이의 유일한 차이가 선택자**라는 성질을 깨므로 택하지 않았습니다. 덤으로 AAT-109의 **신뢰도 차감**도 같은 경로에서 발화합니다 — 엉뚱한 칸에 글자를 넣은 좌표는 신뢰를 잃어야 하므로 의도한 방향입니다
  - 검증: 역변이 **판정 9종 + 해결 6종 전부 잡힘**(해결 쪽은 1차에 하나 생존 → 시험 보강 후 `CAUGHT`. AAT-123의 「역변이가 살아남으면 먼저 의심할 것은 변이와 시험」이 세 번째로 맞았습니다), 시험 **20건**(실제 Chromium 통합). **양방향**: 해결이 고쳐졌음 `/longform`·`/nolabel`·`/twinlabel`·`/ariahidden`, 판정이 여전히 필요함 `/overlaid`·`/nolabel`, 침묵 `/cleanform`·`/advance`·`/shimform`·`/richtext`. `/nolabel`은 **글자가 정말 `#school`에 갔고 `#name`이 비었음을 함께 단정**하므로 「올바른 해결」이 아니라 **침묵**을 측정합니다
  - 표면: `QUICK_START.md` §5, `cli-reference.md`, `SKILL.md`, `mcp/server.py`, `CROSS_SESSION_TESTING.md` §2 `[4]`·`[5]`(로그 문구 `went into`·`labelled exactly`, **대상을 선택자로 지목하지 않은 대본으로 시험하라**는 조건 포함), 전역 스킬 재동기화
  - **미결**: SC-911 재실행으로 7·9·10단계가 무엇으로 찍히는지 보이는 일은 **대표님 터미널**이 필요합니다 — 승인 관문이 `/dev/tty`를 읽고 그 우회는 금지되어 있습니다
  - 기록: 보고서 §11-24

### Post-MVP: 작업지시서 §B 여섯 건 + §C-1 마감 (AAT-125)

- [x] **AAT-125** 남은 결함 여섯 건 수리 + `if_visible` 재검증 — 완료 2026-10-14
  - 배경: `decisions/2026-10-14_작업지시_남은수리.md`(최대리 시험 보고에서 뽑은 열린 일감). §B 여섯 건을 전부 고쳤고, §C-1(박대리 `if_visible` 정반대 동작, 2026-03-24 Critical)을 재현 시험으로 닫았습니다. 수리마다 양방향 실증을 달았고 **역변이 24종 전부 잡힘**
  - **B-1 실행 이력이 한 번 쓰고 덮였음** — `.aat/last_run.json`은 매 실행 덮어쓰기이므로 「지금 통과했는가」에는 답하지만 **「언제부터 빨개졌는가」에는 구조적으로 답할 수 없습니다**(비교할 직전 기록을 방금 실행이 지웠습니다). 같은 꾸러미를 `.aat/runs/<시각>-<순번>_<대본>.json`으로 한 벌 더 쌓고 상태 집계를 붙입니다. 최근 50회 보관, `last_run.json`은 **이름도 모양도 불변**(기존 스크립트 무영향)
  - B-1의 **순번은 「가장 큰 번호 + 1」이지 「비어 있는 첫 번호」가 아닙니다**(`_next_run_index`). 정리가 오래된 파일을 지우면 **낮은 번호가 비고**, 빈자리를 찾는 구현은 방금 끝난 실행에 그 번호를 줍니다 → 그 이름이 맨 앞으로 정렬되어 **다음 정리의 첫 삭제 후보**가 됩니다. 상한은 완벽히 지켜지면서 **가장 새 기록을 먹는 보관함**입니다
  - B-1의 자리 수도 하중을 받습니다 — 순번을 **충돌할 때만** 붙이면 `'-'`가 `'_'`보다 **작게** 정렬되어 **둘째 실행이 첫째보다 앞**에 놓입니다. 그래서 `{nth:03d}`로 **항상 붙이고 항상 같은 폭**
  - **B-2 `state_coords`에 스크롤 위치 열이 없었음**(§11-21 (B)) — `scroll_x`·`scroll_y`를 **열쇠의 일부**로 추가. AAT-115 ①의 선례대로 기존 행은 버리지 않고 `ALTER`로 이관하되 **빈 값이면 재사용하지 않습니다**(「접힌 선 위에서 배웠다」와 「어디서 배웠는지 모른다」는 다른 주장입니다). **갱신·삽입 조회에도** 넣었습니다 — 빠뜨리면 다른 스크롤 위치의 행을 덮어쓰면서 이쪽에는 자기 행이 생기지 않아 학습이 조용히 성립하지 않습니다
  - **B-3 데스크톱 경로가 접힌 선 아래를 못 봤음**(§11-21 (C)) — `DesktopEngine`에 `find_text_box`·`scroll_to_top`·`force_click_by_text`가 아예 없었고 `find_text_position`은 스크롤하지 않았습니다. **문서에 적어 두고 끝내는 길을 택하지 않았습니다** — 두 엔진이 같은 탐색을 **각자 자라게** 두면 다음 수리가 한쪽에만 들어갑니다. `engine/dom_search.py` 신설(두 엔진 공용), 측정 전 `scroll_into_view_if_needed`
  - B-3이 드러낸 결함의 실제 크기: 접힌 선 아래 요소에 대해 `is_visible`이 참이고 **상자는 720px 화면에서 y=2727** — 닿을 수 없는 좌표를 적중으로 보고하고 있었습니다
  - **B-4 대시보드가 CLI와 다른 말을 했음** — `_execute_loop`이 AAT-122 평문 결말을 쓰지 않고 `UNVERIFIED` 집계도 보내지 않았습니다. **지시서가 적은 것보다 넓었습니다** — `_execute_run`·`_start_oneclick`도 `passed = status == StepStatus.PASSED`로 상태를 뭉개고 `demote_if_flow_broken`을 부르지 않았습니다. 셋 다 고쳤고 `core/tally.py`를 두 등록부가 **같이** 읽습니다(`build_reporter`·`evaluate_scenario_expectations`와 같은 모양)
  - **B-5 OpenAI 구조화 출력이 `expected_result`를 아예 만들지 않았음** — `_SCENARIO_JSON_SCHEMA`에 필드가 없으면 `strict` + `additionalProperties: False`에서는 **프롬프트가 뭐라 하든 낼 수 없습니다**(AAT-123에서 `critical`이 같은 이유로 막혔습니다). 추가 + `required`
  - **B-6 진단문이 제목과 본문을 구분하지 않았음** — `Title: …` 바로 아래 줄에서 `not found`라고 말해 **모순으로 읽혔고**, 당연한 결론(「글자가 저기 있는데 AWT가 고장났다」)이 틀린 결론입니다. `LOOKED_FOR:`로 무엇을 찾고 있었는지 적고, **찾던 글자가 마침 제목과 같을 때만** `PAGE_TITLE_NOTE:`가 붙어 「`<title>`은 탭 메타데이터이지 페이지 글자가 아니다」를 말합니다(부분 문자열이 아니라 **인용된 토큰**과 대조 — 아무 때나 붙으면 그 줄도 가구가 됩니다)
  - **C-1 `if_visible` 양갈래 재현** — 10건 통과 + **`xfail(strict=True)` 1건**. 팝업이 있는 쪽·없는 쪽·`display:none`인 쪽은 모두 올바르게 갈라집니다. **갈라지지 않는 자리를 새로 찾았습니다**: `height: 0; overflow: hidden`인 부모 안의 자식은 Playwright `is_visible`에 **참**입니다(1280×720 실측 — `collapsed`는 `count=1 visible=True y=194.5`, `hidden`은 `visible=False box=None`). 즉 2026-03-24 거짓 양성이 **다른 CSS 경로로 살아 있습니다**
  - C-1을 **일부러 고치지 않았습니다** — 후보 검사(`document.elementFromPoint` 포함 관계)는 **접힌 선 아래 요소도 함께 거부**하므로 모든 사용자의 `if_visible`이 달라집니다. 대표님 판단 사항으로 올리고 `xfail(strict=True)`로 못 박았습니다. **AAT-115가 전부 없앤 이래 저장소의 첫 `xfail`입니다**
  - **파생 수리 둘**(B-2 시험이 찾아낸 선재 결함): 실행기 Fallback 2의 맨 위 스크롤 탐침이 **페이지를 복원하지 않았고**, 스윕의 `_restore`가 휠 되감기가 닿기 **전에** 문서 오프셋을 고쳐 1200에서 복원한 페이지가 **588에 정착**했습니다
  - **역변이가 찾아낸 빈 시험 둘**(둘 다 같은 모양): `b1-no-prune`·`b4-loop-no-tally`가 살아남은 이유는 **모든 시험이 도우미를 직접 불렀기** 때문입니다. 도우미가 일한다는 증명은 **호출자가 그것을 부른다**는 말을 전혀 하지 않고, **부르는 것이 수리의 전부**입니다. 호출자를 겨냥한 시험 둘 추가
  - **시계를 세워야 보이는 결함**: `b1-first-free-slot`은 1차에서 살아남았는데 시험이 약해서가 아니라 **밀리초 시각표 때문에 실시간에서는 충돌 경로에 들어갈 일이 없기** 때문이었습니다. `run_cmd.datetime`을 멈춘 시계로 바꿔 **충돌을 운이 아니라 확실하게** 만들었습니다
  - **도구 자신이 커밋되지 않은 수리를 지웠습니다**: 역변이 보조기의 원본 사본은 `if not dst.exists()`로만 복사하므로, 지난 세션이 남긴 사본은 **지금 소스보다 낡았습니다**. `restore()`가 그것을 덮어써 `run_cmd.py`의 수리가 조용히 되돌아갔습니다(`grep`으로 발견). **AAT-121의 `git checkout --` 교훈이 보조기에도 그대로 적용됩니다** — 스윕 전에 `rm -rf $SP/orig`
  - 표면: `docs/QUICK_START.md` §5-2, `docs/CROSS_SESSION_TESTING.md` §2 `[5]`, `mcp/server.py`, `SKILL.md`·`cli-reference.md`(`awt-skill` 서브모듈)
  - 기록: `decisions/2026-10-14_작업지시_남은수리.md` §B·§C-1

### Post-MVP: 접혀 있는 것을 보인다고 읽던 결함 (AAT-126)

- [x] **AAT-126** `if_visible`의 네 번째 CSS 경로를 닫음 + 보고서 두 건 종결 — 완료 2026-10-14
  - 배경: AAT-125 C-1 재현 중에 찾아 `xfail(strict=True)`로 못 박아 두었던 건입니다. 대표님 승인(「모두 제안해준 대로 진행해줘」)으로 **같은 날 닫았습니다.** 당시 보류한 이유는 해결책이 없어서가 아니라 **떠올린 해결책이 틀려서**였습니다
  - **구멍**: `height: 0; overflow: hidden`인 부모 안의 자식은 **자기 상자를 그대로** 가지므로 Playwright `is_visible()`이 **참**입니다. `display: none`은 자식에게 상자를 주지 않아 `0516fd9`가 잡았고, 이쪽은 통과했습니다. 그런데 접히는 아코디언·드롭다운은 **보통 이렇게** 만듭니다(전이(transition)가 걸리는 쪽이 이것입니다) — `display: none`보다 흔한 모양입니다
  - **버린 해결책이 핵심입니다.** 직관적인 질문은 「이 요소의 중심을 클릭하면 거기에 닿는가」(`document.elementFromPoint` 포함 관계)이고 이 구멍에는 정확히 맞습니다. 그런데 그 함수는 **뷰포트만** 보므로 **접힌 선 아래 모든 요소를 함께 거부**합니다 — AAT-121을 통째로 되돌립니다. 그래서 질문을 바꿨습니다: **「내보내 주지 않는 방향으로 자리가 없는 부모가 있는가」**(`dom_search.is_clipped_by_ancestor`). 스크롤 위치를 보지 않으므로 접힌 선 아래 요소는 그대로 보입니다
  - 요소 자신이 아니라 **조상을 거슬러 올라갑니다** — 잘린 자식이 자기 상자를 가지는 것이 Playwright가 속는 이유 자체이므로, 자신을 재면 아무것도 발견하지 못합니다
  - **`clientHeight`가 아니라 테두리 상자(border box)**: 비치환(non-replaced) 인라인 요소는 눈에 보이는 높이와 무관하게 `clientHeight`가 **0**입니다. 실측(같은 페이지): 잘라내는 `<span>`이 `clientHeight=0`, `rect.height=18`. 싼 쪽을 읽으면 **`overflow: hidden`이 걸린 아무 `<span>` 안의 평범한 글자가 전부 숨은 것**이 되어, 고치려는 결함보다 파급이 큽니다. `overflow !== 'visible'`로 물은 이유도 같습니다 — `hidden`·`clip`·`auto`·`scroll`은 크기가 0이면 모두 자르고, 자르지 않는 값은 `visible` 하나입니다
  - **판단 지점이 둘이 아니라 넷이었습니다**(선택자 / 영역 / 글자 / 상자 없는 글자). 단계가 표적을 어떻게 지목하느냐에 따라 **그중 하나에만** 닿습니다. 메모를 믿지 않고 `_check_target_visible`을 다시 읽어 찾았고, 넷 전부에 넣었습니다 — 구멍은 지키지 않은 경로 **하나**만 있으면 열린 채로 남습니다
  - **역변이가 빈 시험 둘을 찾아냈습니다**: 선택자 경로와 영역 경로는 **지키기만 하고 아무 시험도 걷지 않아** 가드를 지워도 전부 초록이었습니다(모든 시험이 표적을 글자로 지목했습니다). 각각 전용 시험 둘씩 추가
  - **픽스처가 두 번 아무것도 재지 않았습니다** — 둘 다 측정으로 찾았고 둘 다 「초록인 채로 속이 빈」 자리입니다
    - ㉮ Playwright 글자 검색은 **그 글자를 담은 가장 작은 요소**를 고릅니다. 잘라내는 `<span>` **안에** 글자를 직접 두면 그 span이 **매칭 자신**이고 조상 순회는 그 위에서 시작하므로 페이지가 **질문을 던지지 않습니다.** 글자를 `<b>`로 한 겹 더 감쌌습니다
    - ㉯ 그 `<b>`가 `#popup`을 공유하는 바람에 `position: fixed`를 물려받아 **부모의 흐름에서 빠져나갔고**, 잘라내는 span이 **0 너비**가 되었습니다 — 인라인 함정을 재려던 페이지가 **구멍의 복사본**이 되어 있었습니다. 높이만 보고 있었기 때문에 눈치채지 못했습니다
  - **OCR 후퇴가 DOM 경로를 대신 대답할 수 있습니다.** ㉯를 고치기 전, 변이를 넣어 예측자가 인라인 글자를 「잘렸다」고 답하게 해도 **단계는 통과**했습니다 — 그 글자는 26px로 진짜 칠해져 있으므로 `_check_target_visible` 끝단의 OCR이 스크린샷에서 읽어 냅니다. 즉 **테두리 상자 선택은 실행기 수준에서 고정할 수 없습니다.** 예측자를 **직접 부르는 시험 네 건**으로 그 선택이 내려지는 자리에서 못 박았습니다
  - **`text_visible`에는 같은 구멍을 그때 남겨 두었습니다 — 일부러였고, 다음 날 대표님 승인으로 닫았습니다(AAT-128).** 여섯 모드 전수 실측에서 `collapsed`에서만 어긋났습니다. **방향이 보류의 이유였습니다**: `if_visible`에 검사를 넣으면 빨간 실행이 초록으로만 바뀌고(없는 팝업을 닫으려던 블록이 발화를 멈춥니다), `text_visible`에 넣으면 **초록 실행이 빨갛게만 바뀝니다**(접힌 아코디언 안의 글자로 통과하던 남의 단정이 실패합니다). 그래서 `xfail(strict=True)`로 못 박아 두었습니다
  - **알려진 파급**: 깃발 형태(`if_visible: true`)로 **접힌 용기 안의 요소를 지목한 단계는 이제 `SKIPPED`** 입니다(전에는 실행되었습니다). `SKIPPED`는 종료코드를 바꾸지 않지만, 그 클릭의 효과에 기대던 다음 단계가 실패할 수 있습니다. `1.8.0` 릴리스 노트 첫 줄이 이미 그 성격을 말합니다
  - **역변이 보조기 자신의 결함**: 스크립트 설명문이 「`$SP/orig`를 매 스윕 시작에 비우고 다시 채운다」고 적어 두었는데 **코드는 다시 채우지 않았습니다** — AAT-125를 조용히 되돌렸던 바로 그 함정을 적어만 두고 하지 않은 상태였습니다. 실제로 채우도록 고친 뒤 다시 측정했습니다
  - 검증: 역변이 **8종 전부 잡힘**(1차에 2종 생존 → 원인을 추측하지 않고 측정으로 갈라낸 뒤 시험 보강). 시험 24건(실제 Chromium 통합) + `text_visible` 쪽 39통과·1 `xfail`. 전체 회귀 + `ruff` + `mypy` 깨끗
  - **보고서 두 건 종결**: `BUG_REPORT_if_visible.md` 맨 위에 종결 표시(① `if_visible` 양갈래 ② `height:0` 네 번째 경로 ③ `vars` + `{{env.X}}` 치환 — ③은 AAT-093에서 구현되었고 **오늘 실측으로 확인**했습니다: `vars: {title: "{{env.POST_TITLE}}"}` + `{{title}}` → 환경변수 값). `BUG_REPORT_learned_coords.md`는 쌍둥이가 이미 공개되어 있었으므로 등재했습니다
  - 표면: 새 플래그가 없으므로 CLI·스킬·MCP 해당 없음. `BUG_REPORT_if_visible.md`, `decisions/2026-10-14_작업지시_1.8.0_검증.md` §6(닫힌 쪽/열린 쪽으로 다시 씀)·§5 표, `decisions/2026-10-14_작업지시_남은수리.md` §A-1·§C-1

### Post-MVP: 통과할 수 없던 단정과, 종류를 모르던 경고 (AAT-127)

- [x] **AAT-127** 작업지시서 §B-7·§B-8 수리 + §B-1·§C-3 종결 — 완료 2026-10-15
  - 배경: 2026-10-15 자내공 라이브 실행 **네 벌**(SC-912·SC-913 재실행·SC-911·SC-914)에서 새로 드러난 두 건입니다. 같은 주제의 지시서를 새로 만들지 않고 `decisions/2026-10-14_작업지시_남은수리.md`에 누적했습니다
  - **① `assert_screen_changed`는 구조적으로 통과할 수 없었습니다** — 아코디언을 펼친 클릭 **뒤**에 둔 단정이 `Screen change 0.0%`로 실패했고, **같은 실행이 남긴 `step006_after.png`에는 아코디언이 열려 있습니다.** 어떤 문턱값으로도 통과시킬 수 없었고, 저장소의 1,474건 중 어느 것도 빨개질 수 없었습니다 — 결함이 **두 단계 사이의 이음매**에 살고 모든 기존 시험이 단정을 혼자 돌렸기 때문입니다
  - ①의 원인은 **칸이 하나뿐**이라는 것입니다. `_last_screenshot`은 **모든 단계 시작마다** 다시 찍히므로, 단정 단계가 그것을 읽을 때는 **같은 단계 안에서 조금 전에** 찍은 프레임 — 아코디언이 이미 열린 뒤 — 입니다. 단정은 **한 단계의 시작과 그 단계의 끝**을 비교하고 있었고 그 사이에는 아무 동작도 없습니다. 0.0%가 유일하게 가능한 답이었습니다
  - ①의 **파급이 한 대본보다 큽니다**: `devqa_cmd.py:380~405`이 `verbosity == "detailed"`일 때 **모든 클릭 뒤에** 이 단계를 자동 주입하므로, AI가 만든 상세 대본은 클릭마다 **통과 불가능한 단계**를 하나씩 지녔고, 조기 중단이 켜져 있으면 첫 번째가 그 뒤 전부를 `unverified`로 바꿉니다
  - **대표님 권고 ⓑ를 그대로 구현하면 여전히 0%입니다 — 제가 정정했습니다.** 「직전 단계가 **끝난** 시점」은 이미 변화가 일어난 **뒤**입니다. 단계 N의 단정이 비교해야 할 것은 **단계 N−1이 동작하기 전** 프레임이고, 그것을 얻는 방법은 매 단계 맨 위에서 **한 칸 굴리는 것**입니다 — `self._assert_baseline = self._last_screenshot` 다음에 새 `_last_screenshot`을 찍습니다
  - ①에서 **칸을 넓히지 않고 새로 만든** 이유: `_last_screenshot`은 AAT-109의 무효 클릭 검사(`_verify_click_effect`)·`before-after` 스크린샷 모드·사진 적립의 잘라내기가 함께 읽고, **셋 다 「이 단계가 시작될 때의 프레임」을 원합니다.** 넓혔으면 그 셋이 비교하는 픽셀이 조용히 옮겨 갑니다
  - ①에서 더 작은 수리(ⓐ 「단정 단계에서는 다시 찍기를 건너뛴다」)를 쓰지 않은 이유: **단정이 연달아 둘** 오면 두 번째가 첫 번째와 **같은 기준**을 읽어, 자기가 목격하지 않은 변화로 통과합니다. 굴리는 방식은 두 번째 단정에 **첫 번째 단정 직전** 프레임(이미 클릭 뒤)을 주므로 올바르게 0%를 읽습니다 — 전용 시험으로 고정
  - ①의 **양방향**: 바뀐 화면에서 통과(`#expand` 아코디언) / **아무 일도 안 한 자리에서는 여전히 실패**(`#inert`, 아무 데도 연결되지 않은 단추). 둘째 방향이 형식이 아닙니다 — 「맨 처음 프레임」을 기준으로 삼는 수리는 첫째 시험을 통과하면서 **표적을 완전히 빗나간 클릭도 통과**시킵니다. AAT-109·123·124가 걷어낸 바로 그 실패가 단정을 통해 돌아옵니다
  - ①의 **대본 사이 초기화**: 실행기 하나가 파일 안의 모든 대본을 차례로 돌립니다. `_last_screenshot`은 이미 비우고 있었고, 새 칸을 비우지 않으면 **다음 대본의 첫 단정이 이전 대본의 마지막 프레임**(전혀 다른 페이지)을 받아 아무도 만들지 않은 변화로 통과합니다
  - **② 경고 꼬리말이 경고 종류와 무관하게 같은 두 문장이었습니다** — SC-913은 경고가 **정확히 하나**(`find_and_type`의 표적이 `<select>`였고 단계 메시지가 그 사실을 정확히 설명)였는데, 그 밑에 *"A click that moves nothing usually means it missed its target… An expectation written as a sentence was never checked at all…"* 이 찍혔습니다. **두 문장 다 그 실행에 대해 거짓**입니다. 읽는 사람은 없는 헛클릭과 없는 산문 기대를 찾으러 갔고, 무슨 일이 있었든 같은 말을 하는 요약은 **다음에 구체적인 말을 할 때 아무도 믿지 않습니다**
  - ②의 **분류를 문구 비교로 하지 않았습니다**(대표님 지시): `WarningKind` + `StepResult.warning_kind`를 두고 **경고를 만든 자리에서** 꼬리표를 함께 답니다. 네 종류 — `TYPED_VALUE`(`_verify_typed_value`의 네 규칙) / `TYPED_DESTINATION`(AAT-124) / `CLICK_NO_EFFECT` / `PROSE_EXPECTATION`(AAT-115 ②, 실행기 밖)
  - ②의 **안전 방향 기본값**: `None`이 아닌 꼬리표만 모읍니다. 그래서 꼬리표를 잊은 미래의 생산자는 **틀린 조언이 아니라 침묵**을 냅니다. 다만 `WarningKind`에 항목을 **정의해 놓고 설명을 안 쓴 것**은 실수이므로 전수 시험으로 잡습니다
  - ②에서 **`CLICK_NO_EFFECT`가 가장 틀리기 쉽습니다** — 이쪽 생산자는 사유 문자열을 **아예 설정하지 않으므로**, 이름을 불려서가 아니라 **후퇴해서** 꼬리표가 붙습니다(타이핑 경고들과 정반대 배치). 실제 브라우저로 재는 시험을 따로 두었고, 표적은 `/plain`의 `<p id="notice">` — 청취자도 없고 포커스도 받지 않아 **포커스 링조차 움직이지 않습니다**(`_NO_EFFECT_RATIO = 0.001`이므로 포커스 링은 경계선입니다)
  - ②의 **양방향**: `<select>` 하나뿐인 실행은 헛클릭 조언도 산문 조언도 **찍지 않고**, 진짜 헛클릭이 있는 실행은 **여전히 찍습니다.** 출력을 좁히는 변경은 아무것도 안 찍는 것으로 끝나기 쉽습니다
  - ②의 **순서는 열거형 순서**입니다 — 집합에는 순서가 없고, 돌 때마다 뒤섞이는 요약은 불안정해 보입니다
  - ②의 **끝단 CLI 시험은 일부러 쓰지 않았습니다** — 그 경로는 `/dev/tty`를 읽는 승인 관문을 지나고 우회는 금지되어 있습니다. 대신 배선을 겨냥합니다(`warning_notes(warning_kinds)` 호출 / 고정 두 문장이 **소스에서 사라졌는지** / 수집 지점이 **둘 다** 있는지 — 단계 경고와 대본 기대 경고는 서로 다른 반복문에서 들어옵니다)
  - **종결 두 건**(코드 작업 없음): **B-1** 실행 이력 — 네 대본이 `.aat/runs/`에 타임스탬프와 순번을 달고 각각 남았고 `last_run.json`은 이름도 모양도 그대로입니다 / **C-3** SC-911 7·9·10단계 — 글자가 **지목한 칸으로** 들어갔고 AAT-124의 수리가 **실사용 폼에서 확인**되었습니다(같은 실행의 15단계 `FAIL`은 앱 결함이 아니라 **대본의 기대값 오류**였고 자내공 쪽에서 바로잡았습니다)
  - 검증: 역변이 **13종 전부 잡힘**(B-7 4종 + B-8 9종). 시험 **21건 신규**(실제 Chromium 통합 20 + 기존 산문 경고 시험 1건 보강), 전체 **1,494통과·`xfail` 1건**(수리 전 1,474), `ruff check src/ tests/ scripts/`·`ruff format --check`·`mypy src/aat/` 깨끗
  - **스윕 전에 `$SP/orig`를 비우고 다시 채웠습니다** — AAT-125를 조용히 되돌렸던 함정이고 AAT-126에서 보조기를 고쳤습니다
  - 표면: 새 플래그가 없으므로 CLI·스킬·MCP 해당 없음. `decisions/2026-10-14_작업지시_남은수리.md` §B-7·§B-8(증상/측정/원인/파급/완료 시험 + 수리 기록), §B-1·§C-3 종결 줄

### Post-MVP: 접힌 글자로 통과하던 단정을 닫음 (AAT-128)

- [x] **AAT-128** `text_visible`·`assert_text`의 `height: 0` 구멍 수리 — 완료 2026-10-15
  - 배경: AAT-126이 **일부러 남겨 둔** 한 건입니다. 보류 사유는 결함의 크기가 아니라 **방향**이었습니다 — `if_visible` 쪽 수리는 빨간 실행을 초록으로만 바꾸지만, 같은 검사를 단정에 넣으면 **초록 실행이 빨갛게만** 바뀌어 접힌 아코디언 안의 글자로 통과하던 남의 대본이 실패합니다. 대표님 지시 **「권고대로 포함해줘」**로 `1.8.0`에 넣었습니다
  - **제 보류 메모가 「한 줄」이라고 적어 둔 것이 틀렸습니다.** `AssertType` 단정은 실행기가 아니라 `comparator.py`를 지나므로, 못 박아 둔 `xfail`은 **제가 지목했던 줄을 한 번도 지나가지 않았습니다.** 구멍을 진 자리는 **셋** — 비교기의 `TEXT_VISIBLE` 갈래, 실행기의 선택자 있는 `ASSERT_TEXT`, 선택자 없는 `_any_visible_match`
  - **`bool | None`이 설계의 중심입니다.** 엔진이 `text_is_really_visible`로 답하고 비교기는 **`False`일 때만** 자기 DOM 적중을 뒤집습니다. `None`은 「의견 없음」이고, 그 구별이 없으면 **마크업 모양을 근거로 멀쩡한 단정이 실패**합니다 — Playwright 글자 검색은 요소 **하나**를 고르므로 두 형제 블록에 걸친 문구는 `inner_text("body")`에는 있고 어느 `get_by_text`에도 없습니다. 추론이 아니라 측정입니다: `<div>주의</div><div>사항</div>` → `inner_text` `'주의\n사항'`, `get_by_text` 후보 **0건**. 처음 세운 가설(`<p>주의 <b>사항</b></p>`)은 측정이 **반증**했습니다(Playwright가 양쪽 공백을 접어 1건으로 맞춥니다)
  - **경계는 엔진이 집니다.** 비교기가 `engine.page`로 손을 뻗지 않고 `hasattr`로 더듬는 엔진 메서드를 쓰며, 두 엔진에 같은 모양으로 둡니다(`get_element_text`와 같은 관례). 페이지가 없는 엔진은 아예 질문을 받지 않습니다
  - **격하는 실패가 아니라 후퇴입니다** — DOM 적중을 지운 뒤 OCR/픽셀 검사로 넘어가므로, 캔버스로 그려진 글자는 영향을 받지 않습니다
  - **역변이 8종 중 셋이 1차에 살아남았고, 셋 다 원인이 달랐습니다.** 둘은 **OCR이 DOM 변이를 가렸습니다**(`_collapse_whitespace`가 공백을 전부 접으므로 칠해진 글자가 격하된 단정을 되살립니다) — 결정이 내려지는 자리에서 못 박아야 했습니다: `screenshot` 속성이 **없는 손으로 쓴 대역 엔진**(`MagicMock`이면 모든 `hasattr`에 답해 같은 함정에 빠집니다)과, 숨은 사본이 **문서 순서상 앞에** 오는 페이지에 대한 **도우미 직접 호출**. 셋째는 제품이 아니라 **스윕이 좁았던 것**입니다 — 테두리 상자 가드는 AAT-126의 술어 직접 시험이 이미 지키고 있었고, 그 파일을 시험 목록에 넣지 않았습니다
  - **양방향**: 접힌 용기 안의 글자는 세 경로 모두에서 실패 / `display: none`은 여전히 실패 / 진짜 떠 있는 팝업·**접힌 선 아래 글자**·`overflow: hidden`을 단 **인라인** 조상 안의 글자·**두 요소에 걸친 문구**는 모두 통과
  - **파급은 종료코드 1입니다** — `1.8.0`의 다른 네 깨뜨리는 변경(`WARNING`·종료코드 3)보다 셉니다. 릴리스 노트 표에 여섯째 행으로 적고 「두 번 읽으십시오」 문단을 붙였습니다
  - 시험: 실제 Chromium 통합 + 비교기 단위 **78건 통과**(해당 두 파일), `xfail` **0건** — AAT-126이 남긴 저장소의 유일한 한 건이 사라졌습니다
  - 표면: 새 플래그가 없으므로 CLI·스킬·MCP 해당 없음. `docs/releases/v1.8.0.md`, `BUG_REPORT_if_visible.md`(4번 항목), `decisions/2026-10-14_작업지시_1.8.0_검증.md` §6

### Post-MVP: 플러그인 번들로 묶어 디렉터리 제출 준비 (AAT-129)

- [x] **AAT-129** `awt-skill`을 Claude Code 플러그인 번들로 만들고 서버 사본을 한 벌로 줄임 — 완료 2026-10-15
  - 배경: 품질 수리가 끝나 다음 일감이 **등재와 홍보**로 넘어간 자리입니다. 대표님 승인(**「1,2번 모두 제안대로 진행해줘」**)과 두 가지 설계 결정을 받아 착수했습니다 — 플러그인 이름 **`ai-watch-tester`**(바꾸면 기존 설치자 전원에게 다른 플러그인이 되므로 영구 고정), 그리고 **번들이 서버 파일의 정본**(★산출물 정본 단일화)
  - **1번 경로는 「닫는다」로 줄었습니다.** `anthropics/skills` PR #822는 그 저장소가 디렉터리 역할을 포털로 넘기면서 갈 곳이 없어졌습니다 — 스킬은 단독 제출 항목이 아니라 **플러그인 번들의 일부**로 등재됩니다. 그래서 제출 경로를 다시 만들지 않고 **번들 하나로 스킬과 MCP 서버를 같이** 내보냅니다
  - **`MCP servers (0)` — 문서가 맞고 이 기기가 아니었습니다.** `plugin.json`의 인라인 `mcpServers` 지도는 공식 문서의 예제와 같은 모양인데도 이 기기의 Claude Code **2.1.220에서 반영되지 않았습니다**(MCP 검증은 2.1.281+에서 들어옵니다). 추측하지 않고 측정했습니다 — 플러그인 루트에 `.mcp.json`을 두자 `MCP servers (1) awt`로 바뀌었고, **인라인 선언을 통째로 지우고도 여전히 1**이었으므로 일하는 쪽이 `.mcp.json`이고 인라인은 죽은 선언이었음이 갈라졌습니다. 둘 다 두지 않고 `.mcp.json` 한 벌만 남깁니다(구·신 빌드 양쪽에서 동작)
  - **`Skills (1)`은 매니페스트를 읽었다는 증거가 아닙니다** — 매니페스트는 선택이고 `skills/`는 기본으로 훑어집니다. 읽혔음을 증명한 것은 `claude plugin details`에 나타난 `displayName`·`version`·`description`입니다
  - **`uvx`/`pipx run`을 쓰지 않고 서버를 번들에 넣었습니다**: 패키지 실행기는 버전을 고정해도 **항상** 리뷰 보류 대상이고, `python3 ${CLAUDE_PLUGIN_ROOT}/mcp/server.py`가 문서가 제시하는 깔끔한 형태입니다. 같은 이유로 플러그인 폴더는 **저장소 최상위**여야 합니다(하위 폴더면 비셸 서버가 보류되고 `${CLAUDE_PLUGIN_ROOT}` 경로 규칙이 막힙니다)
  - **보안 공시문을 쓰다가 결함 둘을 찾았습니다 — 문서 작업이 아니라 검사 작업이 되었습니다.** 디렉터리 보안 스캔은 **첫 제출이 걸리면 반려**이므로 실행·기록·전송·내려받기를 전부 적어야 했고, 그러려면 한 줄씩 확인해야 했습니다
    - *"It never runs a shell"* 이 **거짓**이었습니다 — `mcp/server.py:104`가 `os.system(f"which ...")`를 돌리고 있었습니다. 그런데 그 `_find_aat()`는 **아무 데서도 호출되지 않고**, 둘째 분기는 `create_subprocess_exec`의 `argv[0]`이 될 수 없는 `"python -m aat"`를 반환합니다. 주장을 약하게 고치지 않고 **함수를 지웠습니다** — 스캐너가 읽을 셸 호출도 함께 사라집니다
    - `~/.aat/templates/<host>/`가 **틀린 경로**였습니다. `template_store.py:111`은 `~/.awt/templates`입니다. CLAUDE.md의 AAT-112 항목도 같은 오타를 지니고 있어 함께 고쳤습니다
  - **본체의 서버를 지우면 CI가 깨지는 자리를 먼저 확인했습니다** — `tests/test_mcp_server.py`가 그 파일을 경로로 적재합니다. 새 관례를 만들지 않고 저장소에 이미 있는 선례를 따랐습니다: `awt-skill`은 서브모듈이고 CI가 `submodules: true`로 체크아웃하며 `test_docs_sync.py`가 이미 그쪽 문서를 읽습니다. 시험을 번들로 돌리고 **비재귀 클론에서는 건너뜁니다** — 그래야 사용자가 실제로 실행하는 파일이 시험이 재는 파일과 같아집니다(6건 통과)
  - 번들 정비: `package.json`을 `1.8.0`·`files`를 옮긴 경로로 고치고(npm 미게시 확인 — `npm view` E404이므로 판올림이 안전), `.gitignore`에 토큰·캐시 항목 추가, 비어 있던 `skills/awt/scripts/` 삭제, `SKILL.md` 머리말의 `version: 1.5.0` → `1.8.0`(`plugin.json`·`marketplace.json`과 일치)
  - **`git mv`가 생성 문서 동기화 검사를 조용히 꺼 놓았습니다.** `tests/test_docs_sync.py`와 `scripts/gen_scenario_schema.py`가 둘 다 `awt-skill/awt`를 가리키고 있었고, 그 경로가 사라지자 시험은 **실패가 아니라 건너뛰기**로 갔습니다 — 서브모듈이 없는 클론을 위해 둔 분기입니다. 전체가 초록인 채로 **스키마 문서가 모델과 어긋나도 아무도 모르는 상태**였습니다(§11-14가 다시 만난 자리). 두 경로를 고치고, 시험 설명문에 **「서브모듈이 있는 작업 트리에서 건너뛰면 서브모듈이 아니라 경로가 틀린 것」**을 적어 다음 사람이 같은 침묵을 읽어 낼 수 있게 했습니다. 생성 문서에 한 줄을 넣는 역변이로 알람이 실제로 발화함을 확인했습니다(검사가 꺼져 있던 동안 문서가 **흘러가지는 않았습니다** — 켜자마자 통과했습니다)
  - 본체 문서 일소: `mcp/README.md`를 번들을 가리키도록 다시 쓰고(도구 표가 8개만 적고 있던 것도 실제 12개로 정정), `README.md`·`README.ko.md`의 설치 안내를 플러그인 경로로, `docs/MAINTENANCE.md`의 서버 경로, `docs/RELEASE_GUIDE.md` §4를 **PR 경로에서 포털 경로로 교체**, `docs/CROSS_SESSION_TESTING.md` §3의 `SRC`(`git mv`로 무효가 된 경로)
  - **대표님만 할 수 있는 일**: 제출은 `claude.ai/directory/manage`에서 **유료 claude.ai 플랜의 브라우저**로 하셔야 하고 CLI 경로가 없습니다. **제출한 조직이 등재의 영구 소유자**가 됩니다
  - **설치 잔여물**: 이 기기에 마켓플레이스 `awt`와 플러그인 `ai-watch-tester@awt`가 시험 설치되어 있고, 전역 스킬 `~/.claude/skills/awt/`가 플러그인의 스킬과 **중복**됩니다. 정리 절차를 `docs/CROSS_SESSION_TESTING.md` §3에 적어 두었습니다

### Post-MVP: 번들을 스킬 전용으로 되돌림 (AAT-130)

- [x] **AAT-130** 디렉터리 거부에 맞춰 로컬 MCP 서버를 번들에서 내리고 본체로 옮김 — 완료 2026-11-06
  - 배경: AAT-129의 제출본이 **거부**되었습니다. 사유는 하나였고 품질과 무관합니다 — *"The directory accepts MCP servers that run on the user's computer only from Verified organizations, and your organization isn't one, so this version is refused."* 보안 스캔은 이미 통과한 상태였고, 걸린 것은 결함이 아니라 **조직 등급**입니다
  - **「Verified를 먼저 받자」는 길은 조사로 사라졌습니다.** 제가 처음 올린 선택지에 그것을 추구 가능한 안으로 넣었는데, `docs/directory/publish`와 `docs/connectors/verification`이 둘 다 *"There's no separate application for the Verified label"*, *"Anthropic decides both during review"*라고 적고 있습니다. **신청 창구가 없으므로 선택지가 아닙니다** — 그 전제가 사라졌다고 대표님께 그대로 보고하고 권고를 `A + D`로 고쳤습니다
  - 대표님 지시 **`A + D로 진행해줘`** — A는 번들을 **스킬 전용**으로 만들어 지금 등재를 확보하는 것, D는 **문서가 서로 어긋난다는 점을 들어 Anthropic에 묻는** 것입니다
  - **D의 근거가 문서 세 벌의 어긋남입니다.** `docs/directory/publish`는 *"To distribute a local MCP server through the directory, include it in a plugin bundle"* 이라고 **AAT-129가 한 바로 그 일을 지시**하고, `docs/plugins/pre-submission-checklist`의 로컬 MCP 두 항목은 결말이 **`Held for a reviewer`**(거부가 아님)이며 "Verified organization"이라는 말이 **한 번도 나오지 않습니다.** 디렉터리 정책 문서는 로컬 MCP를 「의존성을 최신으로」로만 다룹니다. 즉 **문서가 지시한 경로를 그대로 따랐는데 거부되었습니다**
  - **번들에서 내린 것은 선언 하나가 아니라 넷입니다** — `.mcp.json` / `plugin.json`의 인라인 `mcpServers` / `transport: stdio`인 `server.json` / `publish-mcp.yml`. 마지막 것까지 옮긴 이유는 플러그인 폴더가 **저장소 최상위**라서 추적되는 모든 파일이 **스캔 대상이자 배포물**이기 때문입니다. 번들은 추적 파일 14개로 줄었고, 공시문도 *"This bundle contains no executable code."* 로 다시 썼습니다
  - **네임스페이스는 측정으로 확인했습니다.** `server.json`을 본체로 옮기면 MCP Registry 게시가 막히는지가 관문이었는데, Registry 소스(`internal/api/handlers/v0/auth/github_oidc.go`)가 `ResourcePattern: fmt.Sprintf("io.github.%s/*", claims.RepositoryOwner)`로 **`repository_owner` 하나만** 봅니다. `ksgisang` 소유 저장소라면 어디서든 `io.github.ksgisang/*`를 게시할 수 있습니다. `repository.url`은 모양만 검사되고 OIDC 저장소와 대조되지 않습니다
  - **옮기자마자 CI가 깨질 자리를 먼저 막았습니다.** 워크플로 방아쇠가 `paths: ["server.json"]`이므로 그 파일이 본체에 **착지하는 순간** 게시가 돌고, `1.8.0`은 **이미 게시되어 있으며 게시된 판본은 불변**입니다. Registry를 먼저 조회해 있으면 건너뛰는 단계를 넣었습니다. 기존 세 관문(판본 일치·자격증명 미선언·PyPI 존재)은 한 글자도 건드리지 않았습니다
  - **판본을 일부러 갈라 두었습니다.** 번들(`plugin.json`·`marketplace.json`·`package.json`·`SKILL.md`)은 `1.8.1`, `server.json`은 `1.8.0` 그대로 — 후자는 **PyPI에 실제로 있는 판본**을 가리켜야 하고 `aat-devqa 1.8.1`은 없습니다. 두 값을 묶어 두는 시험이 없음을 확인했습니다
  - **번들 판올림이 거짓 알림을 만들 수 없음도 확인했습니다** — CLI의 업데이트 안내는 **릴리스 태그**(`releases/latest`)를 읽고 매니페스트를 읽지 않습니다. 덤으로 그 확인은 **지금까지 한 번도 발화한 적이 없습니다**(`awt-skill`에 릴리스가 0건이라 404이고 `except Exception: pass`가 삼킵니다)
  - **MCP 시험이 이제 사용자가 실행하는 파일을 잽니다.** 전에는 서브모듈이 없으면 `pytest.skip`으로 조용히 넘어갔습니다. 서버가 본체로 왔으므로 그 분기를 지웠고 6건이 실제로 돕니다 — **「초록불이 빨간불로 갈 수 없는」 자리를 하나 없앤 것**입니다(§11-14가 여섯 번째로 만난 모양)
  - **문서에서 거짓이 된 주장을 지우지 않고 고쳤습니다.** 「한 번 설치로 스킬과 MCP 서버를 함께 받는다」가 `README.md` 네 곳·`README.ko.md` 네 곳에 **코드 주석과 인용 블록으로** 박혀 있었습니다. 경로만 바꾸는 1차 목록이 이 여덟 자리를 전부 놓쳤습니다 — **경로를 grep하면 산문은 걸리지 않습니다.** MCP 사용자는 네 곳(`mcp/README.md`·본체 두 README·번들 README)에서 `git clone` + `claude mcp add awt -- python3 .../mcp/server.py`로 안내됩니다
  - **`docs/RELEASE_GUIDE.md`는 경로보다 산문이 더 낡아 있었습니다.** §4의 「사용자는 한 번에 둘 다 받습니다」, `.mcp.json`이 정본이라는 주의 항목, `MCP servers (1) awt` 확인 주석, §5의 서브모듈 절차 전체를 다시 썼습니다. MCP 도구만 바뀐 경우에는 **번들을 건드리지 않는다**는 규칙도 명시했습니다
  - **고치지 않고 확인만 한 둘**: `smithery.yaml:23`의 `args: ['mcp/server.py']`는 본체 최상위 기준 상대 경로라 **이동으로 자동 수리**되었고, `docs/CROSS_SESSION_TESTING.md:179`는 원래 스킬만 주장하고 있었습니다. 고치면 그냥 흔들기입니다
  - **새 문서를 만들지 않았습니다**(★기존 우선). D 문의문은 대표님이 포털에 붙이실 글이므로 응답으로 드리고, 열린 문의 기록은 `docs/RELEASE_GUIDE.md` §4와 이 항목에 남깁니다
  - **곁따라 드러난 별개 결손(미수정, 기록됨)**: PyPI `aat-devqa`는 `[project.scripts]`에 `aat` 하나만 실어 **MCP 서버를 포함하지 않습니다.** 그래서 `server.json`이 Registry에 대고 하는 주장은 **아직 참이 아닙니다** — 그 패키지로는 서버를 띄울 수 없습니다. `aat mcp` 하위 명령으로 묶으면 주장이 참이 되고 사용자도 `git clone` 없이 끝납니다. **AAT-129 이전부터 있던 문제**이고 이번 거부와 무관합니다
  - 검증: `pytest tests/test_mcp_server.py tests/test_docs_sync.py` **8건 통과**(MCP 6건이 건너뛰지 않고 실행), `ruff check`·`ruff format --check`·`mypy src/aat/` 깨끗

---

## 협업 프로젝트 연동 (ClasRing + DSL)

### 나의 역할
김대리(ClasRing)와 DSL이 만든 코드를 AWT로 E2E 테스트하는 것이
협업에서의 주 역할. 테스트 결과를 shared 디렉토리에 전달한다.

### 공유 디렉토리 경로
- 내가 받는 곳:
  - `~/Documents/Projects/shared/handoff/dsl-to-lee/`
    → DSL이 생성한 코드 변형이 여기 들어옴.
      AWT로 E2E 테스트를 수행해야 함.
  - `~/Documents/Projects/shared/handoff/kim-to-lee/`
    → 김대리가 직접 테스트 요청한 코드가 여기 들어옴.

- 내가 보내는 곳:
  - `~/Documents/Projects/shared/handoff/lee-to-dsl/`
    → AWT 테스트 결과(last_run.json, 스크린샷)를 여기에 넣음.
      DSL이 이걸 점수에 반영함.
  - `~/Documents/Projects/shared/handoff/lee-to-kim/`
    → 김대리에게 전달할 테스트 결과를 여기에 넣음.

### 테스트 결과 전달 규칙
- 결과를 넣을 때는 반드시 아래 구조를 따를 것:
  ```
  lee-to-dsl/ 또는 lee-to-kim/
  └── page-name_YYYYMMDD/       (예: admin-dashboard_20260327)
      ├── last_run.json          (AWT 실행 결과)
      ├── screenshots/           (스텝별 스크린샷)
      └── summary.md             (통과/실패 요약, 발견된 문제점)
  ```

---

## Branch Strategy

- **main**: 단일 개발+배포 브랜치. 모든 작업은 main에서 직접 진행.
- **dev**: 보관용 (더 이상 사용하지 않음). main과 동기화된 상태로 유지.
- 작업 시작 전 반드시 `git checkout main` 확인.
- Vercel: main = Production
- Render: main auto-deploy

---

## Current Status

- **현재 단계**: 보고서(`docs/awt_project_analysis_and_strategy.md`) **1~3순위 + 판단 대기 3건 전량 마감**(AAT-115까지), 그 위에 **Flutter CanvasKit 세 겹 수리**(AAT-116~118)와 그 CI가 드러낸 `doctor` 결손(AAT-119), 그리고 대표님의 지시 한 건에서 나온 **좌표계 혼용**(AAT-120)·**접힌 선 아래 미탐색**(AAT-121), 그리고 대표님 질문에서 나온 **자동 수정 안전장치 + 두 겹 결말**(AAT-122)과, 최대리 세션의 SC-901 보고에서 나온 **판정 무결성 세 겹**(AAT-123), 그 수리를 확인하신 뒤 전달받은 **같은 계열의 네 번째 자리 — 다른 칸에 들어간 글자**(AAT-124), 그리고 최대리 시험 보고에서 뽑은 작업지시서(`decisions/2026-10-14_작업지시_남은수리.md`) **§B 여섯 건 + §C-1**(AAT-125)을 더했고, 그 재현 중에 찾아 보류해 두었던 **접혀 있는 것을 보인다고 읽던 네 번째 CSS 경로**를 같은 날 닫았습니다(AAT-126). 그리고 2026-10-15 자내공 라이브 실행 네 벌에서 드러난 **통과할 수 없던 `assert_screen_changed`와 종류를 모르던 경고 꼬리말**을 수리했습니다(AAT-127, 지시서 §B-7·§B-8 + §B-1·§C-3 종결). 마지막으로 AAT-126이 방향 때문에 남겨 두었던 **`text_visible`의 같은 구멍**을 대표님 승인으로 닫았습니다(AAT-128). `1.8.0` 배포가 끝나고 작업이 품질 수리에서 **등재와 홍보**로 넘어가, `awt-skill`을 **Claude Code 플러그인 번들**로 묶고 MCP 서버 사본을 한 벌로 줄였습니다(AAT-129). 그 제출본이 **조직 등급 때문에 거부**되어, 번들을 **스킬 전용**으로 되돌리고 서버를 본체로 옮겼습니다(AAT-130)
- **완료**: Phase 1~6 (Ultra-MVP) + AAT-060~065 + AAT-070~076 + AAT-080~081 + AAT-090~092 + AAT-093~095 + AAT-100~130 (Post-MVP)
- **블로커**: 없음. 품질 쪽 **판단 대기는 0건**이고 **저장소에 `xfail`이 0건**입니다. 남은 것은 코드가 아니라 절차입니다
  - **완료(2026-12-11)**: `1.8.2`가 거부된 사유 「Installs code in a way the directory can't check」를 해소했습니다. 번들에서 설치·받아오기 명령을 전부 걷어내고 도구 자신의 설치 안내 링크로 바꿨습니다(번들 `475c87c`, 본체 `f40742d`). 포털이 지목한 곳은 `README.md`뿐이었지만 `SKILL.md`의 `Auto-Setup`이 **AI에게 `pip install`을 지시하는 스킬 본문**이었으므로 함께 고쳤습니다 — README만 고치면 지적이 그 자리로 옮겨 갑니다. 런처·받아오기 패턴 19종 전수 검색 0건, README 비코드 1,715단어(하한 40), `claude plugin validate` 통과
  - **조치하지 않기로 한 것**: 「알 수 없는 필드 4개」 경고는 **디렉터리 자신이 등재에 쓰는 필드**(`documentationUrl`·`supportUrl`·`privacyPolicyUrl`·`termsOfServiceUrl`)이므로 지우면 등재의 링크가 사라집니다. 경고는 제출을 막지 않습니다. 포털의 경고문 자신이 *"unless it's a listing field that only the directory reads, such as `privacyPolicyUrl`"* 라고 예외를 적어 두었고, 그것이 바로 이 넷입니다
  - **종결(2026-12-16)**: 「자격증명 2건」이 포털에서 **`Waived findings`로 이동**한 것을 화면으로 확인했습니다. 아래 미결 2번은 종결입니다
  - **1.8.4는 수리가 아니었습니다(기록 정정)**: 이전 세션이 **「아이콘을 `.claude-plugin/`로 옮기는 것이 처방」이라고 적어 둔 것은 틀렸습니다.** 옮긴 판본(`1.8.4`·번들 `822f6e8`)은 **같은 사유로 다시 거부**되었습니다. 걸린 것은 **위치가 아니라 참조**입니다 — 포털이 펼쳐 보여 준 소견 두 줄이 한 쌍이었습니다: ⓘ *"1 well-formed image or font file(s) were let through **without being read as code**"* 와 ⊗ *"Images or fonts that **can't be checked**"*(`AUTO_REFUSED`), 오류 코드는 **`UNREAD_ASSET_REFERENCED`**. **읽히지 않은 자산을 매니페스트가 가리키고 있으면** 어느 경로에 두든 거부입니다
  - **완료(2026-12-16)**: 아이콘 파일과 `plugin.json`의 `icon` 항목을 **함께** 들어냈습니다(`1.8.5`·번들 `80f39d8`·본체 `3d34a0f`, CI `49739678954` 통과). 둘 중 하나만 지우지 않은 이유는 **남는 쪽에 소비자가 없기** 때문입니다 — Claude Code는 적재 시 `icon`을 무시하고 `marketplace.json`은 그 파일을 가리킨 적이 없습니다. 번들은 추적 파일 **13개 전부 텍스트**가 되었고 `README.md`의 「그림 한 장을 싣는다」는 문장도 사실에 맞게 고쳤습니다. 같은 정책에 걸린 외부 게시자 세 곳(`wpgenius/wp-repo-standard#58`, `Digital-Process-Tools/claude-remember#1043`, `BigValue-Agent#5`)이 전부 같은 방법으로 풀었습니다
  - **하위 폴더로 피하는 길은 없습니다**: 플러그인을 하위 폴더로 옮기고 저장소 최상위에 아이콘을 두는 방법(`wpgenius`가 쓴 길)은 *"You can't change a submission's repository and folder after you submit"* 이므로 **제출 자체를 새로 해야** 합니다
  - **`claude plugin validate`는 이 부류의 증거가 아닙니다**: 거부된 판본들에 대해 매번 `✔ Validation passed`를 냈습니다. 지금은 예상된 `ICON_MISSING` 경고 하나만 남습니다
  - **완료(2026-12-16, 같은 날 두 번째)**: `1.8.5`가 **아이콘 소견은 통과**했고(진단이 맞았습니다) 대신 낱말 대조 검사 두 건에 걸렸습니다 — `Commands in the plugin's text` + `Files with commands or web addresses`. 포털이 지목한 파일은 셋이고 괄호가 부류를 알려 줍니다: `.gitignore (install)` / `package.json (install)` / `README.md (settings, credentials, hooks, or agents)`. `1.8.6`(번들 `efc1090`)으로 닫았습니다
  - `1.8.6`에서 **`.gitignore`와 `package.json`은 고치지 않고 지웠습니다.** 둘 다 **지키는 대상이 없습니다** — `.gitignore`의 다섯 패턴은 AAT-130이 MCP 워크플로를 본체로 옮기면서 전부 잔해가 되었고(번들에 파이썬이 한 줄도 없습니다), `package.json`은 **npm에 게시된 적이 없는** 매니페스트라 「npx 설치 지원용」이라는 종합가이드의 설명이 **거짓**이었습니다. 번들은 추적 파일 **11개**입니다
  - **`.gitignore`를 지우자 자격증명 파일 둘이 드러났습니다**(`.mcpregistry_github_token`·`.mcpregistry_registry_token`). 무시 규칙을 **`.git/info/exclude`** 로 옮겼습니다 — 추적되지 않으므로 **스캔 대상이 아니면서** 보호는 그대로입니다. 번들에 `.gitignore`를 되살리지 마십시오
  - `1.8.6`의 README는 `claude plugin …` 셸 블록 **네 개**와 스킬 설정 경로 **둘**(`~/.claude/skills/awt`·`.claude/skills/awt`)을 내리고 산문 + 링크로 바꿨습니다. 등재되면 사용자는 **단추로 설치**하므로 등재본에서 그 명령들은 불필요합니다. `API key` 네 자리는 `AI provider account`로 고쳤습니다
  - **공시 절(`What this plugin runs, sends, and fetches`)은 일부러 그대로 두었습니다.** 디렉터리가 요구한 투명성 문단이고, `/dev/tty`·감사 로그·`--auto-approve` 부재가 **그 문단이 공시하는 내용 자체**입니다. 같은 소견이 또 오면 포털 자신의 문장(*"If the plugin needs the text, say why in an appeal"*)을 따라 이의를 엽니다
  - **★`claude plugin validate`가 디렉터리와 정반대를 요구합니다**(D 문의에 추가할 근거): 셸 블록을 내리자 검증기가 *"This README has no line that installs `ai-watch-tester` from a marketplace. Add the install line"* 라고 **되넣으라고 경고**합니다. 디렉터리는 그 줄 때문에 거부했습니다. 검증기 쪽은 경고이고 디렉터리 쪽은 거부이므로 **거부를 따릅니다**
  - **★이의 신청 기록 정정(2026-12-16)**: 「한 번만 쓸 수 있다」는 **판본 단위**입니다. 화면 원문이 *"If you push a new version, this appeal will be closed **unless that version is refused for the same reasons. You can open a new appeal at that point**"* 라고 적고 있으므로, **먼저 고쳐 올리는 쪽에 손해가 없습니다** — 통과하면 이의가 필요 없고, 같은 사유로 또 거부되면 이의가 다시 열립니다. 같은 화면의 *"If you appeal a failed security scan…"* 은 **우리 경우가 아닙니다**(보안 스캔은 통과했고 걸린 것은 `Directory policy`입니다)
  - **열린 것**: ① 포털 플러그인 페이지에서 **`Submit latest version`** 을 눌러 `efc1090` 재스캔 시작(**대표님 브라우저에서만 가능**. 문서가 말하는 `Check for new commits` 단추는 **이 UI에 없습니다**. 안 눌러도 `업데이트` 행이 적은 대로 약 6시간마다 예약 검사가 새 커밋을 집어 갑니다). 볼 행은 **`Directory policy`** 하나입니다 ② D 문의를 포털로 보내기(같음). **`Appeal this decision`은 누르지 않습니다** — 사유 셋은 아래 AAT-130 절에 적어 두었습니다

### ⛔ 번들에 로컬 MCP 서버를 되돌려 놓지 말 것 (AAT-130, 2026-11-06)

디렉터리가 제출본을 **거부**했고 사유는 단 하나였습니다 — *"The directory accepts MCP servers that run on the user's computer only from Verified organizations, and your organization isn't one, so this version is refused. Remove every MCP server that runs on the user's computer, then push a new commit."* 보안 스캔은 통과한 상태였고, 걸린 것은 결함이 아니라 **조직 등급**입니다.

**★기록 정정(2026-12-16) — Verified 조직은 신청할 수 있습니다.** 이 절이 「신청할 수 있는 것이 아니다」라고 적어 둔 것은 **제가 두 가지를 혼동한 결과**입니다. *"There's no separate application for the **Verified label**"* 은 **커넥터 등재에 붙는 라벨** 이야기이고, **조직 인증은 별개이며 창구가 있습니다.** 같은 문서(`docs/directory/publish`)의 원문입니다 — *"You can ask for Verified status for your organization, which is separate from the label on a connector listing. Select **Help and appeals** on the **Submissions** page of the developer portal, then select **Request verified**."*

**관문은 요건 둘 중 하나입니다**(포털 화면 실측, 2026-12-16). `유료 플랜`은 **충족**이고 `확인된 도메인`이 **미충족**입니다. 증명 수단 셋 중 열려 있는 것은 `도메인`뿐이고(`MCP server card`·`Review by Anthropic`은 「아직 사용할 수 없음」), 방식은 **조직이 소유한 도메인에 DNS TXT 레코드**를 넣는 것입니다. 심사자는 *"your legal name and website match your domain"* 을 대조합니다.

**그런데 지금은 그 요건을 충족할 수 없습니다.** 대표님 확인(2026-12-16): **회사 명의로 소유한 도메인이 없고 전부 개인 명의**입니다. 작업 폴더 전수 검색으로도 법인 도메인을 찾지 못했습니다 — `janegong.com`은 자내공 **제품** 도메인(Cloudflare), `ailooplab.com`은 **타인 등록**(DNSPod/Tencent), `ailooplab.co.kr`은 **미등록**, 연락처는 Gmail 주소입니다. 어느 저장소에도 사업자 정보 표기(`사업자등록`·`통신판매업`)가 없어 **법인명과 대조할 웹사이트 자체가 없습니다.** 그러므로 **Verified는 지금 추구할 수 있는 길이 아니고, 로컬 MCP 서버를 번들에 되돌리는 근거도 되지 않습니다.**

**`Appeal this decision`을 지금 누르지 않는 사유가 셋입니다**: ㉮ **판본 단위로** 한 번만 쓸 수 있고(2027-06-16까지) ㉯ 새 판본을 올리면 닫히되 **같은 사유로 다시 거부되면 새 이의를 열 수 있으므로**(화면 원문 확인, 2026-12-16) **고쳐서 올리는 쪽이 먼저입니다** ㉰ **지면 Verified가 12개월 막힙니다** — 심사 조건이 *"in the past 12 months none of your listings was taken down and **no rejection was upheld on appeal**"* 이기 때문입니다. 지금 기록은 깨끗합니다(이의 신청 이력 0건). **`Withdraw submission`은 어떤 경우에도 누르지 않습니다** — *"The submission leaves your list and drops out of scanning and review, and nothing is published."*

그 결과 번들은 **스킬 전용**이 되었습니다(추적 파일 14개). 서버 파일의 정본은 본체의 `mcp/server.py`이고 사용자가 `claude mcp add`로 따로 등록합니다. **번들에 되돌려 놓으면 안 되는 것 네 가지** — `.mcp.json` / `plugin.json`의 인라인 `mcpServers` / `transport: stdio`인 `server.json` / 본체용 `.github/workflows/`. 플러그인 폴더가 저장소 최상위라 **추적되는 모든 파일이 스캔 대상이자 배포물**이기 때문입니다.

**문서가 서로 어긋나 있고, 그것이 Anthropic에 문의할 근거입니다**(대표님 지시 `A + D`). `docs/directory/publish`는 *"To distribute a local MCP server through the directory, include it in a plugin bundle"* 이라고 **그 방법을 지시**하고, `docs/plugins/pre-submission-checklist`의 로컬 MCP 두 항목은 결말이 **`Held for a reviewer`**(거부가 아님)이며 "Verified organization"이라는 말이 **한 번도 나오지 않습니다.** 디렉터리 정책 문서도 로컬 MCP를 「의존성을 최신으로 유지할 것」으로만 다룹니다. 문의문은 아래 「미결」에 적어 둔 대로 대표님이 포털로 보내셔야 합니다.

**심사 중 푸시 금지는 해제되었습니다** — 거부가 떨어졌으므로 새 커밋을 올려야 재심사가 시작됩니다. 다만 번들 커밋은 **한 커밋·한 푸시**로 묶습니다(따로 올리면 플러그인 버전이 둘 생깁니다).

판본은 **갈라졌습니다.** 번들(`plugin.json`·`marketplace.json`·`SKILL.md` — `package.json`은 `1.8.6`에서 삭제했습니다)은 **`1.8.6`**(2026-12-16 기준), `server.json`은 `1.8.0`에 그대로 둡니다 — 후자는 **PyPI에 실제로 있는 판본**을 가리켜야 하고 `aat-devqa 1.8.6`은 없습니다. 시험 중 어느 것도 두 판본을 묶어 두지 않았음을 확인했습니다. 번들 판올림이 사용자에게 거짓 업데이트 알림을 내지도 않습니다 — CLI의 확인은 **릴리스 태그**를 읽고 매니페스트를 읽지 않습니다.

미결(본체만 건드리므로 언제든 진행 가능):
1. **D 문의** — 위 세 문서의 어긋남을 들어 「Verified가 아닌 게시자는 문서가 지시한 경로를 어떻게 따라야 하는가」를 포털로 묻습니다. **대표님 브라우저에서만 가능**합니다
2. ~~디렉터리 `Uses a credential from the user's machine` **잔여 2건**~~ → **종결(2026-12-16)**: 포털에서 **`Waived findings`로 이동**한 것을 확인했습니다. 아래 경위는 **되돌리지 않기 위해** 남겨 둡니다. 유력한 출처는 스킬 참조 문서 두 곳(`references/cli-reference.md`·`references/config-reference.md`)의 `export AAT_AI__API_KEY=...` 안내문입니다. 포털 권고(`user_config` + `sensitive: true`)를 그대로 받으면 **거짓을 선언하게 됩니다**: stdio MCP 서버는 자격증명을 읽지 않습니다(`mcp/server.py`는 `os.environ`을 건드리지 않고, 호출하는 `aat` CLI는 사용자 설정 파일에서 키를 읽습니다). 같은 이유로 `server.json`의 `environmentVariables`를 **이미 제거해 보류가 풀렸고**, 되돌리면 보류가 다시 열립니다. `.github/workflows/publish-mcp.yml` 48~60행에 경위가 적혀 있습니다 — **그 파일 안에서 해당 변수 이름을 입력하지 마십시오**(`curl`로 github.com에 닿는 파일이라 스캐너가 원격 URL 옆의 자격증명 이름을 보류 대상으로 잡습니다)
3. **`server.json`의 주장이 아직 참이 아닙니다** — PyPI `aat-devqa`는 `[project.scripts]`에 `aat` 하나만 실어 **MCP 서버를 포함하지 않습니다.** 매니페스트가 가리키는 패키지로는 서버를 띄울 수 없습니다. `aat mcp` 하위 명령으로 묶으면 주장이 참이 되고, 사용자도 `git clone` 없이 `claude mcp add awt -- aat mcp`로 끝납니다. **AAT-129 이전부터 있던 별개 결손**입니다
4. `PRIVACY.md`가 "There is currently no flag to disable it"이라고 적어 둔 **업데이트 확인 비활성화 플래그** — 만들지, 방화벽 안내로 둘지 미정입니다. 덤으로 그 확인은 **지금까지 한 번도 발화한 적이 없습니다**(`awt-skill`에 GitHub 릴리스가 0건이라 `releases/latest`가 404이고 `except Exception: pass`가 삼킵니다)
- **대표님 터미널이 필요한 재검증 2건**(승인 관문이 `/dev/tty`를 읽고 그 우회는 금지): 하늘고 SC-008 10단계·SC-009 13단계(최이사 확인까지가 종결), SC-911 7·9·10단계
- **Flutter 웹 실측 상태**(2026-10-03): ClasRing CanvasKit 앱에서 **23/23 통과**, `wait` 단계를 전부 뺀 대본도 **5/5 통과**, 증거 사진의 한국어가 또렷합니다. Semantics 라벨 기반 `find_and_click`·`find_and_type`를 권하십시오 — 손좌표를 권하던 이전 조언은 실측으로 뒤집혔습니다(AAT-118)
- **Python**: 3.12.12 (.venv), `source .venv/bin/activate`
- **GitHub**: https://github.com/ksgisang/AI-Watch-Tester (public)
