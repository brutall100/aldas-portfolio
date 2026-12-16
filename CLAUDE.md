# CLAUDE.md

Notes for Claude when working on this repository.

## Working with the owner

- **Merging into `main` is always allowed.** After a change is committed and pushed,
  open a pull request and merge it into `main` without asking first. Then tell the owner
  what changed and link the pull request.
- Talk to the owner in **Lithuanian**, in simple words, and explain things step by step.

## How the site works

- Plain static site: `index.html`, `style.css`, `script.js`, `about-viz.js`. No build step,
  no dependencies.
- Served by **GitHub Pages** from `main` at <https://alditeq.lt> (`CNAME`; it used to be
  aldas-portfolio.site). A merge to `main` goes live in 1–2 minutes.
- `_config.yml` keeps build-only files (`docs/`, READMEs, `CLAUDE.md`) off the live site.
  `.htaccess` does the same job for Apache hosting and is unused on Pages.
- The contact form sends mail through **FormSubmit** (`formsubmit.co`), because Pages cannot
  send email. The form action uses FormSubmit's alias for the inbox instead of the address.
  FormSubmit activates **each site address separately**: the first message from a new domain
  sends an "Activate Form" email that the owner must click. Its replies can take 40+ seconds.

## Things that must stay

- `google5588160909fd039e.html` and the `google-site-verification` meta tag in `index.html`
  keep Google Search Console verified. Never remove them.

## Project cards

- Each card has a light and a dark screenshot in `img/projects/` (`name.webp` and
  `name-dark.webp`), 720×450, taken at 1440×900 and scaled down.
- Badge is **Live** (`Veikia`) with a "Live site" link, or **Demo** with a "Demo" link.
- The hero "Live products" number counts the Live cards, **not** counting the portfolio itself.
  "Projects built" also leaves the portfolio out.
- `docs/projektai.md` lists every card and its repository; update it when cards change.
