# frontend-checkpoint

프론트엔드 변경사항의 시각적 체크포인트를 자동 생성하는 Claude Code 스킬.

## 기능

- `git stash` 기반 변경 전/후 스크린샷 자동 촬영
- Playwright 동적 시나리오 탐색 (탭, 차트, 테이블 등 인터랙션 자동 감지)
- 의미 있는 차이만 필터링, 중복 시나리오 자동 제거
- 문제/해결 방안/변경사항을 포함한 비교 리포트 생성
- 체크포인트 히스토리 관리 (이미지 + 리포트 + 메타데이터)

## 설치

```bash
git clone https://github.com/<your-username>/frontend-checkpoint.git ~/.claude/skills/frontend-checkpoint
```

## 사용법

```
/frontend-checkpoint "포트폴리오 비중 차트 ECharts 전환"
```

### 워크플로우

1. 변경된 프론트엔드 파일 자동 감지
2. `git stash`로 변경 전 상태 복원 → 스크린샷 촬영
3. `git stash pop`으로 변경 적용 → 동일 시나리오 재촬영
4. before/after 비교 분석 → 의미 있는 차이만 리포트에 수록
5. `.screenshots/checkpoints/`에 히스토리 저장

### 출력 구조

```
.screenshots/checkpoints/
└── 2026-03-18_feature-echart_포트폴리오-비중-ECharts/
    ├── REPORT.md
    ├── meta.json
    ├── backtest_detail_default_before.png
    ├── backtest_detail_default_after.png
    └── ...
```

## 요구사항

- [Claude Code](https://claude.com/claude-code)
- Playwright MCP 서버 연결

---

# frontend-checkpoint (English)

A Claude Code skill that automatically generates visual checkpoints for frontend changes.

## Features

- Automatic before/after screenshots using `git stash`
- Dynamic scenario exploration via Playwright (auto-detects tabs, charts, tables, interactions)
- Filters only meaningful visual differences, removes duplicate scenarios
- Generates comparison reports with problem/solution/changes
- Checkpoint history management (images + report + metadata)

## Installation

```bash
git clone https://github.com/<your-username>/frontend-checkpoint.git ~/.claude/skills/frontend-checkpoint
```

## Usage

```
/frontend-checkpoint "Migrate portfolio chart from Plotly to ECharts"
```

### Workflow

1. Auto-detect changed frontend files
2. `git stash` to restore pre-change state → capture screenshots
3. `git stash pop` to apply changes → recapture same scenarios
4. Compare before/after → include only meaningful differences in report
5. Save history to `.screenshots/checkpoints/`

## Requirements

- [Claude Code](https://claude.com/claude-code)
- Playwright MCP server connection

---

# frontend-checkpoint (中文)

自动生成前端变更视觉检查点的 Claude Code 技能。

## 功能

- 基于 `git stash` 自动截取变更前后的截图
- 通过 Playwright 动态场景探索（自动检测标签页、图表、表格等交互元素）
- 仅保留有意义的视觉差异，自动去除重复场景
- 生成包含问题/解决方案/变更内容的对比报告
- 检查点历史管理（截图 + 报告 + 元数据）

## 安装

```bash
git clone https://github.com/<your-username>/frontend-checkpoint.git ~/.claude/skills/frontend-checkpoint
```

## 使用方法

```
/frontend-checkpoint "将投资组合图表从Plotly迁移到ECharts"
```

### 工作流程

1. 自动检测已变更的前端文件
2. `git stash` 恢复变更前状态 → 截图
3. `git stash pop` 应用变更 → 以相同场景重新截图
4. 对比前后截图 → 仅将有意义的差异纳入报告
5. 将历史保存到 `.screenshots/checkpoints/`

## 环境要求

- [Claude Code](https://claude.com/claude-code)
- Playwright MCP 服务器连接
