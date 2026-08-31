# Oil & Fats Market Report — Daily Routine (Claude Code)

이 저장소는 "유지시황 데일리 리포트" 작성 루틴을 Claude Code로 이관하기 위한 실행 사양을 담습니다.

- 실행 방법: `.claude/skills/daily-oil-fats-report/SKILL.md` 참고 (또는 `/daily-oil-fats-report` 실행)
- 트리거: 사용자가 "오늘자 유지시황 작성/업데이트해줘"라고 명시적으로 요청할 때 실행합니다. 스케줄로 자동 실행되더라도 이 트리거 원칙은 유지합니다 — 실제 리포트 생성·Notion 반영은 사용자 요청 또는 명시적 승인이 있을 때만 수행합니다.
- 데이터 목적지: Notion 데이터베이스 (`data_source_id: 3c1f0073-af02-4cbf-ace4-075a6abf1a10`, 제목 "유지 시황 데일리 리포트"). 이 저장소 자체는 과거 리포트 본문을 보관하지 않습니다 — Notion이 단일 진실 소스(source of truth)입니다.

## 배경

기존에는 사람이 매번 "작성해줘"라고 요청하면 Claude가 브라우저 확장(Claude in Chrome)으로 TradingEconomics·Farmbucks 페이지를 열어 값을 읽고, Notion에 직접 기록해왔습니다. Claude Code(headless) 환경에는 그 브라우저 확장이 없으므로, 이 저장소의 스킬은 처음부터 `WebFetch` 기반 수집으로 설계되어 있습니다.
