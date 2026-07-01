# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## What this repository is

This is the **GitHub Learning Lab** repository for the "Introducing GitHub"
course. It is a Jekyll-powered slideshow site: each slide is a Markdown post,
and the site is rendered into an HTML presentation using
[reveal.js](https://github.com/hakimel/reveal.js/).

Learners fork/use this repo as the hands-on subject of the course — the
GitHub Learning Lab bot opens issues and reacts to pull requests against it to
teach Git/GitHub concepts (commits, branches, PRs, merges, etc.). There is no
application backend, API, or test suite in the traditional sense; "building"
this project means generating the static Jekyll site.

## Tech stack

- **Jekyll** (via the `github-pages` gem) — static site generator, config in
  `_config.yml`.
- **reveal.js** — the slide/presentation framework. It is vendored directly
  into `node_modules/reveal.js` (checked into git); there is a
  `package-lock.json` but **no `package.json`** at the repo root, so `npm
  install` is not the way dependencies are managed here — reveal.js is just
  committed as a dependency-in-place. Do not assume standard npm tooling
  works.
- **Ruby/Bundler** — `Gemfile` / `Gemfile.lock` pull in `github-pages` (pins
  Jekyll and the same plugin set GitHub Pages uses) and `html-proofer` for
  link/markup validation.
- **Liquid templates** — layouts and includes use Jekyll's Liquid templating.

## Repository structure

```
_config.yml            Jekyll site config: theme, reveal.js options, plugins,
                        title/author/description, build excludes
_posts/                 One Markdown file per slide (Jekyll "posts" convention,
                        but used here purely as ordered slide content)
  0000-01-01-intro.md    Example slide with front matter (layout, title)
_layouts/
  presentation.html      Top-level layout: wraps all posts as reveal.js slides
  slide.html              Per-slide standalone layout (rarely used directly)
  print.html              Print/PDF export layout
_includes/
  head.html               <head> content: reveal.js CSS, theme, print stylesheet
  slide.html               Renders a single post as a <section> slide
  script.html              Loads reveal.js JS + Reveal.initialize() config
index.html               Site entry point; layout: presentation
script/
  setup                   Bootstrap script: installs Ruby/gem deps, git submodules
  server                   Runs `bundle exec jekyll serve` (local dev server)
  cibuild                  CI build: `jekyll build` + `html-proofer` validation
  stage                    Internal-only staging deploy script (GitHub-internal use)
node_modules/reveal.js/  Vendored reveal.js library (checked into git, not npm-installed)
Gemfile / Gemfile.lock   Ruby dependencies (github-pages, html-proofer)
.editorconfig            Tabs for most files; 2-space for json/js/css/yml/html;
                          4-space for markdown
```

## How slides work

1. Each file in `_posts/` is one slide, written in Markdown with YAML front
   matter (`layout: slide`, optional `title`).
2. `_layouts/presentation.html` loops over `site.posts` (reversed, so the
   oldest-dated post — `0000-01-01-intro.md` — appears first) and includes
   `_includes/slide.html` for each one, wrapping content in a reveal.js
   `<section class="step">`.
3. `index.html` uses `layout: presentation` to render the full deck at the
   site root.
4. `_includes/script.html` loads `node_modules/reveal.js/js/reveal.js` and
   calls `Reveal.initialize(...)`, wiring up the markdown/highlight/notes
   plugins from the vendored reveal.js.

To add a new slide: add a new Markdown file to `_posts/` following the
`YYYY-MM-DD-name.md` naming convention with `layout: slide` front matter — the
date determines ordering (posts are rendered oldest → newest, since the loop
uses `reversed` on Jekyll's newest-first `site.posts`).

## Development workflow

- **Setup**: `script/setup` — installs Ruby via rbenv if `.ruby-version`
  exists, runs `bundle install --without production`, and updates git
  submodules (legacy; `.gitmodules` is currently empty since reveal.js was
  moved from a submodule to a vendored `node_modules` directory).
- **Local dev server**: `script/server` → `bundle exec jekyll serve` (rebuilds
  on change, serves at `http://localhost:4000` by default).
- **CI build/validation**: `script/cibuild` → `jekyll build --baseurl "."`
  then `html-proofer _site/index.html --empty-alt-ignore` to check for broken
  links/markup in the generated output. Run this before pushing changes that
  touch layouts, includes, or `_config.yml`.
- There is no GitHub Actions workflow in this repo (`.github/` has no
  `workflows/`); CI referenced in `script/cibuild` is invoked externally by
  the Learning Lab infrastructure, not by an in-repo CI config.

## Conventions

- Follow `.editorconfig`: tabs (size 4) by default; 2-space indentation for
  `.json/.js/.css/.scss/.yml/.htm/.html`; 4-space, space-indented for
  Markdown, with trailing whitespace preserved (`trim_trailing_whitespace:
  false`) since Markdown uses trailing spaces for line breaks.
- `_config.yml`'s `exclude` list keeps `Gemfile`, `Gemfile.lock`, `vendor`,
  and select `reveal.js` files (tests, its own README/license/package files)
  out of the generated `_site` — extend this list rather than deleting
  vendored reveal.js files if new non-site files are added there.
- `baseurl` in `_config.yml` is intentionally commented out (see commit
  "Comment out `baseurl`") — do not re-enable it without understanding why it
  was disabled (it affects both GitHub Pages hosting and the Learning Lab
  staging flow in `script/stage`).
- This repo intentionally preserves specific git history for the Learning Lab
  course flow — avoid rewriting history (`push --force`, `rebase` on shared
  branches, amending pushed commits) unless explicitly asked.
- Because this repo doubles as teaching material, prefer small, well-labeled
  commits over squashed/bulk changes when making example-visible edits (e.g.
  adding a slide), since the Learning Lab bot and course content may
  reference commit/PR structure.

## Things to be careful about

- `node_modules/reveal.js` is vendored and checked into version control —
  don't run `npm install`/`npm update` expecting a `package.json` to manage
  it, and don't `.gitignore` it.
- `.gitmodules` exists but is empty; reveal.js used to be a git submodule
  (see commits "removed submodule", "use node module for reveal.js") — don't
  reintroduce submodule config unless intentionally reverting that change.
- `script/stage` pushes to an internal GitHub staging remote
  (`ghe.io/training-staging/...`) — this is not a general-purpose deploy
  script for this repo; don't run it outside the GitHub-internal context it
  was written for.
