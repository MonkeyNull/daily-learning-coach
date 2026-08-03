# OpenAI Plugins Directory submission

Use this sheet when creating a **Skills only** submission at <https://platform.openai.com/plugins>.

## Listing

- Plugin name: `每日学习教练`
- Developer identity: `MonkeyNull` or the verified legal identity connected to this GitHub account
- Category: `Productivity`
- Website: <https://github.com/MonkeyNull/daily-learning-coach>
- Support: <https://github.com/MonkeyNull/daily-learning-coach/blob/main/SUPPORT.md>
- Privacy: <https://github.com/MonkeyNull/daily-learning-coach/blob/main/PRIVACY.md>
- Terms: <https://github.com/MonkeyNull/daily-learning-coach/blob/main/TERMS.md>
- Logo: `platforms/codex/daily-learning-coach/skills/daily-learning-coach/assets/brand/icon-512.png`

### Short description

用计划、主动回忆、练习纠偏和间隔复习推进每日学习

### Long description

每日学习教练把任意主题组织成可跨会话恢复的 Markdown 学习项目。它会先确认目标和现有基础，建立学习计划、运行状态与 D0/D1/D3/D7/D14/D30 复习表；以后每次按真实日期恢复进度、核对到期和逾期复习，再根据用户本次可用时间安排主动回忆、互动纠偏、新内容与学习记录。未实际完成的复习不会被标记完成，时间不足时由用户在纯复习、延长时间和拆分复习之间选择。

## Starter prompts

1. `使用 $daily-learning-coach 创建一个新的每日学习项目。`
2. `使用 $daily-learning-coach 恢复当前项目，检查今天到期的复习。`
3. `使用 $daily-learning-coach 安排今天的学习。我只有 20 分钟。`

## Bundle

Upload `dist/daily-learning-coach-openai.zip`. It contains a validated skills-only Codex plugin with the final Skill and all referenced templates and assets. No account, authentication, MCP server, executable script, or fixture data is required.

## Availability

Select only the countries or regions where the verified publisher is prepared to support the listing. Chinese is the primary interface language, but the file format and workflow are platform-neutral.

## Initial release notes

Initial public submission of Daily Learning Coach, a Markdown-only Skill for initializing and resuming structured learning projects with active recall, time-aware scheduling, durable records, and D0-D30 spaced review.

## Manual checks before submission

- Confirm the selected developer identity is verified and matches the publisher information.
- Confirm the public GitHub links resolve from a logged-out browser.
- Upload the exact ZIP produced from the reviewed commit.
- Copy the eight cases from [openai-test-cases.md](openai-test-cases.md).
- Review the final policy attestations personally before selecting **Submit for Review**.
