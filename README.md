# frontEndforMobinulSirSite (Amar Sheba front-end template)

A static front-end template for **Amar Sheba**, a local-services marketplace idea where people
find and sell services such as appliance repair, construction and cleaning. It was made as the
front end for "Mobinul Sir"'s project, to sit on a Python (Django) back end that is not part of
this repo. This repo is the template only: HTML, SCSS and plain JavaScript, with no server code.

## Who made it and when

- Author: **asifulmamun** (Al Mamun). Every commit is theirs.
- Built between **8 February 2021** (initial commit) and **8 April 2021** (last commit), 21 commits.
- Work order from the history: framework setup and home page (Feb 2021), menu animation and smooth
  scroll, px to rem, service page with star rating (Mar 2021), login page, then register page
  (validation left unfinished).

## Pages

| Page | Path |
|------|------|
| Home: search, categories, service cards with grid/list toggle | `index.html` |
| Service detail: info, seller, comments, 5-star rating, feedback form | `services/index.html` |
| Login | `login/index.html` |
| Register | `register/index.html` |

## Tech

- HTML5, SCSS, vanilla JavaScript (no jQuery, no Bootstrap JS)
- Bootstrap 5.0.0-beta1 SCSS (grid, reboot, type), vendored in `assets/node_modules/bootstrap/scss`
- Google Fonts (Roboto), inline SVG icons

## Open and run

### 1. Get the code

```
git clone https://github.com/asifulmamun/frontEndforMobinulSirSite.git
cd frontEndforMobinulSirSite
```

### 2. Open it

The compiled CSS is already in the repo, so no build is needed to view it.

- Quickest: double-click `index.html` to open it in a browser.
- Better (links between pages behave like a real site): serve the folder, then open http://localhost:8000

```
python3 -m http.server 8000
```

or, with Node.js installed:

```
npx serve -l 8000 .
```

An internet connection is needed for the Roboto font and the avatar image on the login and register pages.

### 3. Change the styles (optional)

Edit files in `assets/sass/`, never `assets/css/` directly. Then rebuild the CSS with Dart Sass
(needs Node.js). Run from the repo root:

```
npx sass --watch \
  assets/sass/style.scss:assets/css/style.css \
  assets/sass/login/login.scss:assets/css/login/login.css \
  assets/sass/register/register.scss:assets/css/register/register.css \
  assets/sass/services/services.scss:assets/css/services/services.css
```

Drop `--watch` to build once. Sass prints deprecation warnings for the old Bootstrap beta; they are safe to ignore.
The VS Code "Live Sass Compiler" extension also works if you point it at the same four entry files.

## Project docs

- [AGENTS.md](AGENTS.md): guide for AI agents and contributors
- [docs/project-analysis.md](docs/project-analysis.md): what exists and known problems
- [docs/architecture.md](docs/architecture.md): how pages, styles and scripts fit together
- [docs/structure.md](docs/structure.md): full file tree

## Status

Front-end template only. Login and register forms are not wired to any back end, and register
validation is unfinished. See [docs/project-analysis.md](docs/project-analysis.md) for details.
