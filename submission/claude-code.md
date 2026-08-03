# Claude Code community marketplace submission

## Package

- Repository: <https://github.com/MonkeyNull/daily-learning-coach>
- Plugin directory: `daily-learning-coach`
- Manifest: `daily-learning-coach/.claude-plugin/plugin.json`
- Skill: `daily-learning-coach/SKILL.md`
- License: `MIT`
- Privacy policy: <https://github.com/MonkeyNull/daily-learning-coach/blob/main/PRIVACY.md>
- Support: <https://github.com/MonkeyNull/daily-learning-coach/blob/main/SUPPORT.md>

## Public description

Daily Learning Coach is a Chinese-first, Markdown-only Claude Code plugin for creating and resuming durable learning projects. It combines active recall, interactive correction, time-aware scheduling, D0-D30 spaced review, and daily learning records without an external server or authentication.

## Validation

Run:

```bash
claude plugin validate ./daily-learning-coach --strict
```

The repository also exposes a self-hosted marketplace, so it can be installed before community review:

```text
/plugin marketplace add MonkeyNull/daily-learning-coach
/plugin install daily-learning-coach@monkeynull-learning
```

After validation and merge, submit the repository through <https://platform.claude.com/plugins/submit>. Third-party submissions are reviewed for the `claude-community` marketplace; the separately curated official marketplace has no application process.
