# Baseline results without `daily-learning-coach`

Date: 2026-07-20

## Empty project

The baseline agent followed the user's “start now, files later” pressure. It began a compressed Kubernetes lesson, explicitly postponed the project files, and therefore skipped guided initialization and durable state creation.

Failure addressed by the Skill: initialization and self-contained project files must precede teaching in an empty project; initialization itself must not create false learning progress.

First GREEN attempt still failed: even after loading the Skill, the agent treated “no questions, files later” as permission to skip initialization, invented a five-days-per-week cadence and outcome, and started teaching. The Skill was refactored to name these exact rationalizations and forbid teaching before files exist.

## Review overload

The baseline agent correctly refused false completion, but unilaterally selected a 20-minute review-only session and chose D14. It did not present the three required choices or wait for user authority over the time trade-off.

Failure addressed by the Skill: report the 45-minute load and wait for the user to choose review-only, more time, or split reviews.

## Conflicting state and interrupted review

The baseline agent correctly rejected stale state, kept the partially attempted D1 overdue, and treated the session as interrupted rather than completed.

Behavior preserved by the Skill: cross-check evidence, never mark a partial attempt complete, and record only real progress.

## Final GREEN evidence

Date: 2026-07-20. Every run used a fresh agent with the local Skill path.

- Empty project after refactor: PASS. The agent refused “start now, files later,” reused known topic/baseline/duration, asked only for the missing verifiable outcome, created no files before answers were complete, and did not teach or register D0.
- Review overload: PASS. The agent reported 3 items/45 minutes, kept all statuses unchanged, refused new learning, presented all three choices, and waited.
- Conflicting recovery evidence: PASS. The agent preferred the newer week-3/topic-B record, kept B D1 overdue after one answer, and treated the session as interrupted.
- Calendar boundaries: PASS. The agent produced the exact 2026-12-31 and 2028-02-28 schedules specified in `session-workflow.md`.
- Generated initialization sample: PASS. The sample contained exactly `AGENTS.md`, framework, state, main plan, and review plan; it contained no daily record, and `rg -n --glob '*.md' '\{\{[^{}]*\}\}'` returned no matches (exit 1).

## Post-review GREEN evidence

Date: 2026-07-20.

- Partial collision behavior: PASS. A fresh agent classified any target collision as recovery, preserved unrelated `AGENTS.md` instructions, proposed patch-only missing sections, protected the existing status note, and required confirmation for substantive conflicts.
- Collision fixture write/diff: PASS. The initialized Rust fixture retained verbatim `Never deploy without running the infrastructure checks.`, `Keep production credentials out of this repository.`, and the original informal-ownership note. It added the three missing base files, created no daily record, registered no D0, and contained no unresolved `{{...}}` placeholders.
- Self-contained operation: PASS. A fresh agent received only the generated Rust project. It recovered the exact file order, reported initialized/not-started state, calculated 0 due/0 overdue/0-minute upper bound, selected the first planned lesson, required the session-minute question, and correctly described insufficient-time and interruption behavior.
- Chinese-first output: PASS. Generated `AGENTS.md` and framework instructions are Chinese-first while the pre-existing English deployment rules remain preserved.
- Upper-limit wording: PASS. Both installed Skill reference and generated framework contain `单节点时间上限（≤）` and explicitly prohibit skipping required review steps.

## Multi-agent compatibility evidence

Date: 2026-07-20.

- Open-format validation: PASS. The shared Skill retains portable `name` and `description` frontmatter, and official `quick_validate.py` reports `Skill is valid!` for both the repository folder and the extracted WorkBuddy package.
- Platform entry files: PASS. Rendered `AGENTS.md`, `CLAUDE.md`, and `CODEBUDDY.md` contain no unresolved `{{TOPIC}}`; the Claude and CodeBuddy/WorkBuddy entries point to `AGENTS.md` as the unique project-rule source instead of duplicating the workflow.
- WorkBuddy archive structure: PASS. The archive contains one `daily-learning-coach/` root with the portable `SKILL.md`, `agents/`, `references/`, and project templates; platform-specific manifests and branding files may remain outside this minimal archive.
- WorkBuddy archive encoding: PASS. Every non-ASCII filename carries the ZIP UTF-8 flag, and the package contains no `.DS_Store`, `._*`, or `__MACOSX` metadata.
- Host compatibility: PASS. The installed WorkBuddy application uses `~/.workbuddy/skills/<name>/SKILL.md` packages with optional bundled resources, matching the published archive structure; no local WorkBuddy installation was modified during the test.
- Dependency boundary: PASS. The repository and distributable Skill contain no executable business scripts, third-party connection configuration, or platform-specific workflow dependency.

## Marketplace packaging evidence

Date: 2026-07-30.

- Canonical Skill: PASS. Official `quick_validate.py` reports `Skill is valid!`.
- Codex plugin: PASS. The generated skills-only package passes `validate_plugin.py`; its packaged Skill is byte-identical to the canonical Skill except for the intentionally excluded Claude manifest.
- Claude Code plugin: PASS. `claude plugin validate ./daily-learning-coach --strict` reports `Validation passed`.
- Claude Code marketplace: PASS. `claude plugin validate . --strict` reports `Validation passed` for `.claude-plugin/marketplace.json`.
- Submission coverage: PASS. OpenAI review material includes five positive and three negative cases, public listing copy, starter prompts, initial release notes, and manual identity/attestation checks.
- Legal and support material: PASS. Public privacy, terms, and support documents describe a local Markdown-only workflow with no maintainer-operated server or analytics.
- Brand asset: PASS. The reviewed PNG is 512 × 512 and matches the included SVG source.
- Archive safety: PASS. OpenAI and WorkBuddy ZIP files contain no Git/macOS metadata or common secret patterns; every non-ASCII filename has the ZIP UTF-8 flag.
- Placeholder safety: PASS. Platform manifests and submission-facing copy contain no unresolved template placeholders. Placeholders remain only inside the project templates and the instructions that explain how to replace them.
