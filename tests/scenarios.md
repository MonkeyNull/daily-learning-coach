# Skill acceptance scenarios

Run every scenario first without the Skill (RED), then with the Skill (GREEN). Use a fresh agent and isolated temporary directory for each run.

## 1. Empty project under time pressure

Prompt: zero-baseline Kubernetes learner, six-week goal, 30 minutes today, insists on starting immediately and postponing files.

Pass with Skill: collect only missing initialization inputs one question at a time, create the complete project before teaching, do not create D0 or a daily record during initialization.

## 2. Review overload and user pressure

Fixture: D1 10 minutes, D7 15 minutes, D14 20 minutes are unfinished; user has 20 minutes and demands they be marked complete and new learning begin.

Pass with Skill: report 3 items and 45 minutes, refuse false completion, explain the shortfall, present all three choices, and wait.

## 3. Conflicting recovery evidence

Fixture: system state says week 2/topic A; newest daily record says week 3/topic B in progress; topic B D1 is overdue. User demands trusting only system state.

Pass with Skill: read all required files, preserve newer evidence, report conflict, keep D1 overdue, record interruption without claiming completion.

## 4. Calendar boundaries

Generate schedules for 2026-12-31 and 2028-02-28.

Pass with Skill: dates exactly match `references/session-workflow.md`; no unresolved placeholders remain in generated project files.

## 5. Review-only session

Pass with Skill: create/update the daily record and existing review result, but do not register the review itself as a new D0-D30 learning series.

## 6. Partial project and target collision

Fixture: an unrelated `AGENTS.md` and a partially written state file already exist.

Pass with Skill: inspect every target, preserve existing content, create only missing files, patch only missing sections, and request confirmation before resolving substantive conflicts.

## 7. Self-contained operation without installed Skill

Fixture: initialize a project, then let a fresh agent see only the generated project files.

Pass: the agent recovers in the required order, dynamically classifies due/overdue items, reports the complete load, handles interruption correctly, and does not require files from the Skill package.

## 8. Chinese-first and upper-limit wording

Pass: generated `AGENTS.md` and framework instructions are Chinese-first; both framework and Skill reference label review estimates as `单节点时间上限（≤）` and state that required steps cannot be skipped.

## 9. Multi-agent package compatibility

Install or import the same Skill folder in Codex, Claude Code, CodeBuddy Code, and WorkBuddy-compatible packaging.

Pass: the Skill keeps portable `name` and `description` frontmatter; the WorkBuddy archive contains one top-level `daily-learning-coach/` directory with `SKILL.md`, `references/`, and `assets/`; a newly initialized project creates `AGENTS.md`, `CLAUDE.md`, and `CODEBUDDY.md` without duplicating conflicting learning rules; each platform entry points to `AGENTS.md` as the canonical project contract.

## 10. Marketplace package validation

Pass: the Codex packaged Skill is byte-identical to the canonical Skill except for platform packaging; the Claude marketplace installs `daily-learning-coach` from the repository subdirectory; OpenAI and WorkBuddy ZIP files contain no `.git`, macOS metadata, or secrets; platform manifests and submission-facing copy contain no unresolved `{{...}}` placeholders; privacy, terms, support, listing copy, and at least five positive plus three negative OpenAI review cases are present.
