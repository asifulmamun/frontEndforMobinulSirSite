# Project analysis

## Summary

| Item | Value |
|------|-------|
| Name | frontEndforMobinulSirSite ("Amar Sheba" template) |
| Type | Static front-end template: HTML5, SCSS, vanilla JavaScript |
| Purpose | UI for a local-services marketplace; meant to sit on a Python/Django back end (not in this repo) |
| Author | asifulmamun (Al Mamun), all 21 commits |
| Built | 2021-02-08 (first commit) to 2021-04-08 (last commit) |
| Default branch | `master` |
| Back end | None. Forms post back to the same page. |
| Dependencies | Bootstrap 5.0.0-beta1 SCSS (vendored, grid/reboot/type only), Google Fonts (Roboto) |
| Build | Any Sass compiler; compiled CSS and `.map` files are committed |
| Tests | None |

## Pages

| Page | File | Status (from code and commits) |
|------|------|------|
| Home | `index.html` | Done: header with search, banner search, category cards, service cards with grid/list toggle, footer. Responsive. |
| Service detail | `services/index.html` | Done: service info, seller card, comments, 5-star rating, feedback form. Responsive. |
| Login | `login/index.html` | Layout done. No JS. |
| Register | `register/index.html` | Layout done. Validation only partly written (last commit message: "just need add feature of registration form validation"). |

## How it works

- Each page loads one compiled stylesheet and, except login/register, `assets/js/global.js` plus its own `app.js`.
- `global.js` builds the mobile menu toggle, swaps icon placeholders (`<i class="fas ...">`) for inline SVG,
  and pins/animates the header when the page is scrolled past about 7 percent.
- `assets/js/front/app.js` toggles the home service grid between 5 columns and 2 columns (list view) by
  swapping Bootstrap `row-cols-*` classes.
- `assets/js/services/app.js` draws the 5-star rating and writes the chosen value into the hidden
  `rating` field of the feedback form.
- `assets/js/register/app.js` blocks submit when username or password is empty and shows a notice.

## Known problems

Recorded only. Nothing was changed.

1. **Passwords in the URL.** The login and register forms have no `method`, so they submit with GET to `./`.
   Username, password and contact fields would appear in the address bar and server logs once a back end is added.
2. **Register validation unfinished.** Only empty username/password are checked; the username notice adds an empty
   list item; email, phone, address and password match are not checked.
3. **Broken link.** Login page links to `../forgot-password`, which does not exist.
4. **Icon helper loop bug.** `svg_icon()` in `global.js` loops over the count of `.fa-search` elements for every
   icon type, so icons are replaced only as many times as there are search icons.
5. **Placeholder content.** Service page title is "Document", favicon is `#`, all service cards repeat the same text,
   textarea is pre-filled with "This Service is...", spelling slips such as "Passowrd" and "Builing".
6. **`node_modules` committed.** `assets/node_modules/bootstrap/scss` is in git, but there is no `package.json`
   (only `assets/package-lock.json`, which also lists jQuery 3.5.1 that is never used).
7. **Old Bootstrap.** 5.0.0-beta1. Modern Dart Sass still compiles it but prints deprecation warnings
   (checked 2026-12-19 with Sass 1.x).
8. **External requests.** Google Fonts and a Gravatar image on login/register load from third-party hosts.
9. **No accessibility basics.** Most images have empty `alt`, inputs have no labels (placeholders only).

## Secrets and personal data

No API keys, tokens or passwords found. The pages contain the author's public contact links
(email, GitHub, Facebook, Twitter) in the footer and seller card.
