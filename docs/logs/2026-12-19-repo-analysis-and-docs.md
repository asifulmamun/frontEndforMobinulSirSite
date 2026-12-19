> **Do not read unless needed.** Open this log only when the logs index points you here.

# 2026-12-19: Repo analysis and docs

## What was done

- Read every page, SCSS entry, JS file and the git history (21 commits, 2021-02-08 to 2021-04-08).
- Checked that all four SCSS entries still compile with Dart Sass 1.x (they do, with deprecation warnings).
- Added: `README.md` (rewritten), `AGENTS.md`, `CLAUDE.md`, `skills/task-log-manage/SKILL.md`,
  `docs/project-analysis.md`, `docs/architecture.md`, `docs/structure.md`,
  `docs/logs/` (this log + index), `docs/tasks/index.md`, `docs/plans/README.md`.

## Files changed

Docs only. No HTML, SCSS, JS, CSS or image file was changed.

## Result

The repo now explains what it is, how to open it and how to rebuild the CSS.

## Open issues

Recorded in `docs/project-analysis.md` under "Known problems" (forms send passwords in the URL,
unfinished register validation, missing forgot-password page, placeholder content, etc.).
