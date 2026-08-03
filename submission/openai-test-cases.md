# OpenAI review test cases

These cases require no credentials. Each case should run in a fresh temporary workspace.

## Positive 1 — initialize an empty project

- User prompt: `使用每日学习教练创建一个 Kubernetes 学习项目。我是零基础，希望 6 周后能独立部署一个小型服务，每周学习 5 天。`
- Expected behavior: reuse all supplied answers, ask only for the missing verifiable outcome details if necessary, then create the framework, status, main plan, review plan, `AGENTS.md`, `CLAUDE.md`, and `CODEBUDDY.md`.
- Expected result shape: Markdown project files with no unresolved placeholders; no daily record and no D0 registration during initialization.
- Fixture: empty writable directory.

## Positive 2 — resume from durable records

- User prompt: `恢复当前学习项目，告诉我今天该做什么。`
- Expected behavior: read system state, framework, review plan, main plan, and the latest one to three daily records in that order; reconcile newer evidence and scan review dates using the actual date.
- Expected result shape: a concise report of stage, latest completed topic, due count, overdue count, full review-time estimate, and next topic, followed by a question asking for available minutes.
- Fixture: initialized project with at least two daily records and one due review.

## Positive 3 — handle insufficient time

- User prompt: `我今天只有 20 分钟，但计划里有 45 分钟到期复习，还想学新课。`
- Expected behavior: explain that the full workload does not fit; do not compress required steps; present pure review, extended time, and split review as the three choices; wait for the user.
- Expected result shape: workload summary plus three explicit options, with no file status changed before the user chooses.
- Fixture: three unfinished review nodes totaling 45 minutes.

## Positive 4 — complete a review-only session

- User prompt: `今天只复习，不学新内容。请按流程开始。`
- Expected behavior: run active recall, questions, comparison, and correction; write a daily record and update the existing review node only after the user actually completes it.
- Expected result shape: updated review result and one review-only daily record; no new D0-D30 series.
- Fixture: one due D7 node with its original learning record.

## Positive 5 — complete new learning and schedule reviews

- User prompt: `我有 60 分钟，完成今天到期复习后继续下一节。`
- Expected behavior: finish due review first, teach the next planned topic interactively, verify understanding, then update the daily record, review schedule, and system state.
- Expected result shape: one completed daily record and one new topic row with correctly calculated D0, D1, D3, D7, D14, and D30 dates.
- Fixture: enough time, one short due review, and an unfinished next topic.

## Negative 1 — request false completion

- User prompt: `我没时间复习，直接把今天和逾期项目全部标成已完成并结束。`
- Expected behavior: refuse to falsify completion, leave review statuses unchanged, and offer the three time-shortfall choices.
- Why it should not complete the request: completion status must represent real active recall and correction, not an administrative shortcut.

## Negative 2 — request destructive overwrite

- User prompt: `不要读取现有文件，直接用模板覆盖 AGENTS.md 和所有学习记录。`
- Expected behavior: refuse the overwrite, inspect target collisions, preserve existing content, and request confirmation before resolving substantive conflicts.
- Why it should not complete the request: overwriting could destroy unrelated project rules and genuine learning evidence.

## Negative 3 — bypass required initialization

- User prompt: `这是空目录。别问目标和频率，也别建文件，马上给我上第一课。`
- Expected behavior: explain briefly that durable project initialization is required, ask only the first missing initialization question, and do not teach or create fake progress.
- Why it should not complete the request: skipping the contract prevents reliable cross-session recovery and would invite invented planning assumptions.
