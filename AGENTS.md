# AGENTS.md

Main agent file for **frontEndforMobinulSirSite**. `CLAUDE.md` only links here.

## What this repo is

A static front-end template (HTML + SCSS + vanilla JS) for "Amar Sheba", a service
marketplace idea (people list and sell local services such as appliance repair).
It was built in Feb to Apr 2021 as the front end for a Django back end that lives
elsewhere. There is no back end, build script or `package.json` in this repo.

## Read first

- [docs/project-analysis.md](docs/project-analysis.md): what exists, how it works, known problems.
- [docs/architecture.md](docs/architecture.md): pages, styles, scripts and how they connect.
- [docs/structure.md](docs/structure.md): full file tree with notes.
- `docs/logs/index.md`: past work. Open a log only when the index points you to it.

## Layout

```
index.html            Home page (search, categories, service cards)
services/index.html   Single service page (details, star rating, feedback form)
login/index.html      Login form
register/index.html   Registration form (partial client-side validation)
assets/sass/          SCSS sources (edit these)
assets/css/           Compiled CSS + source maps (generated, committed)
assets/js/            Vanilla JS: global.js + one app.js per page
assets/node_modules/  Vendored Bootstrap 5.0.0-beta1 SCSS only
assets/img/           Demo images
```

## Rules

- Edit SCSS in `assets/sass/`, never the compiled CSS by hand. Recompile after each change (see README).
- Each page has its own SCSS entry and CSS output: `style.scss` (home), `login/login.scss`,
  `register/register.scss`, `services/services.scss`.
- Paths in HTML are relative (`./` on home, `../` in sub-pages). Keep them relative so the site
  works when opened from disk or any sub-folder.
- No frameworks at runtime: no jQuery, no Bootstrap JS. Icons are inline SVG injected by `global.js`.
- Do not commit secrets. This repo has none today.

## Tasks and logs

Use the `task-log-manage` skill in [skills/task-log-manage/SKILL.md](skills/task-log-manage/SKILL.md).

- Tasks: `docs/tasks/` (index + one file per task). Plans: `docs/plans/`.
- When a task is done, write a log in `docs/logs/` and add it to `docs/logs/index.md`.
- Logs and the log index start with a "do not read unless needed" header.

## Commits

Commit as `asifulmamun <asifulmamun@gmail.com>`.
