# Structure

```
.
|-- index.html                     Home page
|-- login/index.html               Login page
|-- register/index.html            Register page
|-- services/index.html            Service detail page
|-- assets/
|   |-- css/                       Compiled CSS + .map (generated from assets/sass)
|   |   |-- style.css(.map)        Home
|   |   |-- login/login.css(.map)
|   |   |-- register/register.css(.map)
|   |   `-- services/services.css(.map)
|   |-- sass/                      SCSS sources
|   |   |-- style.scss             Home entry
|   |   |-- front/                 Home partials: _banner, __banner_responsive, _content, __responsive
|   |   |-- global/                Shared: _reset, _variable, _fonts, _global, _header, _footer, _responsive, _animation
|   |   |-- login/                 login.scss entry, _content, __responsive
|   |   |-- register/              register.scss entry, _content, __responive
|   |   `-- services/              services.scss entry, _content, __responsive
|   |-- js/
|   |   |-- global.js              Shared menu, icons, sticky header
|   |   |-- front/app.js           Home grid/list toggle
|   |   |-- register/app.js        Register form check
|   |   `-- services/app.js        Star rating
|   |-- img/                       Banner, category and service demo images
|   |-- node_modules/bootstrap/scss  Vendored Bootstrap 5.0.0-beta1 SCSS (not edited)
|   `-- package-lock.json          Lists bootstrap 5.0.0-beta1 and jquery 3.5.1; no package.json
|-- docs/
|   |-- project-analysis.md        What exists, known problems
|   |-- architecture.md            How pages, styles and scripts connect
|   |-- structure.md               This file
|   |-- logs/                      Work logs + index (do not read unless needed)
|   |-- tasks/                     Task index + task files
|   `-- plans/                     Plans
|-- skills/task-log-manage/SKILL.md  How to manage tasks and logs
|-- AGENTS.md                      Main agent file
|-- CLAUDE.md                      Links to AGENTS.md
`-- README.md
```
