---
name: frontend-checkpoint
description: >
  프론트엔드 변경사항의 시각적 체크포인트를 자동 생성하는 스킬.
  git stash 기반으로 변경 전/후 스크린샷을 촬영하고, 동적 시나리오 탐색으로
  인터랙션 상태별 비교를 수행하며, 문제/해결/변경사항을 포함한 비교 리포트를 생성.
  트리거: /frontend-checkpoint, "체크포인트", "프론트 변경 기록", "UI 변경 비교",
  "스크린샷 비교 리포트", "변경 전후 기록"
---

# Frontend Checkpoint

프론트엔드 코드 변경 시 before/after 스크린샷 + 비교 리포트를 자동 생성하여 히스토리로 저장.

## 워크플로우

```
/frontend-checkpoint "<설명>"
```

1. **변경 감지** — `git diff --name-only`로 변경된 프론트엔드 파일 식별
2. **페이지 매핑** — 변경 파일 → 영향받는 `@ui.page` 라우트 매핑
3. **Before 촬영** — `git stash` → 서버 기동 → 동적 시나리오 탐색 & 촬영 → 서버 종료
4. **After 촬영** — `git stash pop` → 서버 기동 → 동일 시나리오 재실행 & 촬영 → 서버 종료
5. **비교 분석** — before/after 비교하여 의미 있는 차이만 필터링
6. **리포트 생성** — 문제/해결/변경사항 + 스크린샷 비교를 REPORT.md로 작성
7. **히스토리 저장** — 체크포인트 폴더에 이미지 + 리포트 + 메타데이터 저장

## Step 1: 변경 감지 및 페이지 매핑

```bash
git diff --name-only
```

변경 파일에서 프론트엔드 파일(예: `frontend/*.py`)을 필터링.
각 파일 내 `@ui.page` 데코레이터 또는 import 관계를 추적하여 영향받는 라우트 결정.
매핑 불분명 시 사용자에게 확인.

### 코드 diff 기반 시나리오 도출

`git diff`를 분석하여 UI에 영향을 주는 변경을 자동 식별:
- **인터랙션 추가**: `onclick`, `on_click`, `on_change`, `cursor: pointer` 등이 추가된 경우 → 해당 요소 클릭 시나리오 필수 캡처
- **새 컴포넌트 추가**: 차트, 테이블, 드롭다운 등 UI 요소 추가 → 해당 영역 캡처
- **기존 요소 변경**: 스타일, 레이아웃, 데이터 표시 변경 → before/after 비교 캡처
- **새 기능 추가**: 새로운 기능(예: 새 버튼, 오버레이, 필터 등)이 추가된 경우 → 해당 기능을 **실제로 동작시킨 상태**의 스크린샷 필수 캡처

이 분석으로 시나리오 목록을 만들고, before/after 촬영에 사용.

### 시나리오 완전성 검증 (촬영 전 필수)

시나리오 목록 작성 후, 촬영을 시작하기 전에 diff와 대조하여 누락을 점검:

1. diff에서 추가된 **모든 새 기능**을 나열
2. 각 기능에 대응하는 시나리오가 목록에 있는지 확인
3. 누락된 기능이 있으면 시나리오 추가
4. "해당 기능 없음"으로 before를 생략해도 되지만, **after는 반드시 촬영**

## Step 2: Before 스크린샷 촬영

```bash
git stash
```

변경 전 상태에서 서버 기동 후, 매핑된 페이지에 **동적 시나리오 탐색** 수행.

### 동적 시나리오 탐색

Playwright MCP로 페이지를 열고 DOM 스냅샷 분석:

1. 페이지 로드 → `browser_snapshot`으로 DOM 구조 파악
2. 인터랙션 요소 식별: 탭, 테이블 행, 차트, 토글, 드롭다운, 모달 트리거, 버튼 등
3. 각 요소에 인터랙션 → 상태 변화 시 스크린샷 촬영
4. 발견 시나리오 목록 기록 (After에서 동일하게 재실행하기 위함)

**네이밍:** `{페이지명}_{시나리오설명}.png`

예: `backtest_detail_default.png`, `backtest_detail_tab-holdings.png`, `backtest_detail_chart-click.png`

## Step 3: After 스크린샷 촬영

```bash
git stash pop
```

서버 재기동 후, Step 2에서 기록한 **동일 시나리오 목록을 그대로 재실행**하여 촬영.

**중요: before/after는 반드시 쌍으로 촬영.** before만 찍고 after를 빼먹지 않도록 시나리오 목록을 체크리스트로 관리.

## Step 4: 비교 분석 및 필터링

before/after 스크린샷 쌍을 순회:

1. 두 이미지를 비교하여 **의미 있는 시각적 차이** 판단
2. 차이 없음 → "제외된 시나리오" 섹션에 목록만 기록, 이미지 삭제
3. 유사한 변화를 보여주는 시나리오 여러 개 → 대표 1개만 남기고 나머지 삭제
4. 최종: 의미 있는 차이가 있는 시나리오만 리포트 수록

## Step 5: 리포트 생성

리포트 구조와 예시는 [references/report-template.md](references/report-template.md) 참조.

**문제/해결 방안/변경사항** 섹션의 정보 소스:
- `git diff` — 코드 변경 내용 분석
- `git log` — 커밋 메시지에서 의도 파악
- 사용자 제공 설명 문자열
- 부족하면 사용자에게 추가 질문

## Step 6: 히스토리 저장

### 저장 구조

```
.screenshots/checkpoints/
└── {YYYY-MM-DD}_{브랜치}_{설명슬러그}/
    ├── REPORT.md
    ├── meta.json
    ├── {페이지}_{시나리오}_before.png
    └── {페이지}_{시나리오}_after.png
```

### meta.json

```json
{
  "date": "YYYY-MM-DD",
  "branch": "브랜치명",
  "commit_before": "HEAD at stash time",
  "changed_files": ["frontend/backtest_detail.py"],
  "pages_captured": ["backtest_detail", "overview"],
  "scenarios_total": 12,
  "scenarios_with_diff": 5,
  "scenarios_excluded": 7,
  "description": "사용자 제공 설명"
}
```

## 서버 기동/종료

```bash
# 기동
uv run aed.py &
SERVER_PID=$!
# 포트 응답 대기 후 촬영 진행
# 종료
kill $SERVER_PID
```

서버 포트는 프로젝트 `.env` 또는 실행 설정에서 확인. 불분명하면 사용자에게 질문.

## 주의사항

- `git stash` 전 변경사항 존재 확인. 없으면 중단.
- stash 충돌 시 사용자에게 알리고 중단.
- 서버 기동 실패 시 `git stash pop`으로 원복 후 에러 보고.
- 인증 필요 페이지, 데이터 의존 페이지는 사전에 사용자 확인.
- Playwright 캐시 문제: `rm -rf ~/Library/Caches/ms-playwright/mcp-chrome-*`
- **서버 종료/재시작은 항상 허용**: 기존 서버가 실행 중이면 `lsof -ti:PORT | xargs kill -9`로 즉시 종료 후 재시작. 사용자 확인 불필요.
- **불필요한 확인 질문 금지**: "열어볼까?", "진행할까?" 같은 질문 대신 바로 실행. 체크포인트 과정에서 사용자에게 질문하는 경우는 stash 충돌, 서버 기동 실패 등 진짜 문제가 있을 때만.
- **체크포인트 완료 후 서버 유지**: after 촬영 후 서버를 종료하지 않는다. 사용자가 직접 브라우저에서 확인할 수 있도록 서버를 켜둔 채로 둔다.
