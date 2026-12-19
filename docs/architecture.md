# Architecture

Plain static site. No framework, no bundler, no server code.

```
Browser
  |-- index.html ------------> assets/css/style.css ------- from assets/sass/style.scss
  |                            assets/js/global.js + assets/js/front/app.js
  |-- services/index.html ---> assets/css/services/services.css -- from assets/sass/services/services.scss
  |                            assets/js/global.js + assets/js/services/app.js
  |-- login/index.html ------> assets/css/login/login.css -------- from assets/sass/login/login.scss
  |-- register/index.html ---> assets/css/register/register.css -- from assets/sass/register/register.scss
                               assets/js/register/app.js
```

## Styles (SCSS)

- One entry file per page. Each imports:
  - Bootstrap partials from `assets/node_modules/bootstrap/scss`: functions, variables, mixins, root, reboot,
    type, containers, grid (home and services). Login imports none; register imports them.
  - Shared partials from `assets/sass/global/`: `_reset`, `_variable` (colours, fonts, sizes), `_fonts`
    (Google Fonts Roboto), `_global`, `_header`, `_footer`, `_responsive`, `_animation`
    (login/register use only reset, variable, global).
  - The page's own `_content.scss` and responsive partials.
- Theme colours live in `assets/sass/global/_variable.scss` (`$primary_color` green `#00B760`,
  `$secodary_color` pink `#B70057`, `$bg_deep` `#222E3D`).
- Sizes were converted from px to rem (Feb 2021 commits).

## Scripts

| File | Used by | Does |
|------|---------|------|
| `assets/js/global.js` | home, services | Mobile menu toggle, inline SVG icons, sticky animated header on scroll |
| `assets/js/front/app.js` | home | Grid/list toggle for service cards |
| `assets/js/services/app.js` | services | 5-star rating, sets hidden `rating` input |
| `assets/js/register/app.js` | register | Empty-field check for username/password |

All scripts are loaded at the end of `<body>` and look elements up by id, so they must stay after the markup.

## Data flow

None at runtime. All forms submit with GET to the page they are on. A back end (Django, per the
original README) was expected to replace the `action` targets and render real data.
