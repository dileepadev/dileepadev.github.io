# AGENTS.md

Canonical instructions for AI coding agents working in this repository.

> This file is the **single source of truth**. `CLAUDE.md` and
> `.github/copilot-instructions.md` intentionally contain only tool-specific notes and point
> back here. Add shared rules **here only** — duplicating them causes drift and contradictory
> guidance.

## What this is

`dileepadev.github.io` is the **public build log** — a static dashboard over everything publicly
visible about the `dileepadev` GitHub account. Repositories, commits, workflow runs, releases,
deployments, issues, and languages, rendered as one page a visitor can read in thirty seconds.

It answers a question a profile page cannot: _what is actually being built, and is it moving?_

Served from GitHub Pages at `https://dileepadev.github.io`.

### What it was, and why it changed

Through v1 this repo was an image host — preview screenshots for 26 projects, hot-linked from
READMEs across the account, plus a two-line landing page. That is a filesystem, not a website,
and it wasted the one repository GitHub deploys for free with no configuration.

v2.0.0 repurposes it. Project preview images move out to the repositories they belong to (see
**Image migration** below); what stays is the dashboard.

**This repo hosts nothing for other repositories.** Brand assets — the guide, the canonical token
sheet, logo lockups, favicons, banners — live in `dileepadev/docs/brand/` and only there. Like
every other frontend, this one vendors the token sheet into its own styles.

v2.1.0 is released: the monochrome brand and the dashboard polish on top of v2.0.1, which carried
the data-refresh deploy fix (#6). [TODO.md](TODO.md) records scope; detailed tasks and
verification are in [issue #7](https://github.com/dileepadev/dileepadev.github.io/issues/7).
Brand provenance is in [docs/brand-source.md](docs/brand-source.md).

## Layout

| Path                                    | Status                                                                      |
| --------------------------------------- | --------------------------------------------------------------------------- |
| `src/pages/`                            | **Built.** Overview, repos, activity, CI, deployments, 404                  |
| `src/components/`                       | **Built.** Stat tiles, heatmap, activity feed, page head, empty state       |
| `src/layouts/Layout.astro`              | **Built.** Head, nav, footer, theme bootstrap                               |
| `src/lib/`                              | **Built.** `snapshot.ts` (the single typed read point), `format.ts`         |
| `src/styles/`                           | **Built.** `global.css`, vendored `brand-tokens.css`, component CSS         |
| `scripts/fetch-github.mjs`              | **Built.** Build-time data fetch                                            |
| `src/data/snapshot.json`                | **Generated.** The current state, committed. Never hand-edited              |
| `data/history/YYYY-MM-DD.json`          | **Generated.** Daily headline records — the time series                     |
| `public/images/<project>/`              | **v1, still hosted. Migrating out** — 26 folders, hot-linked externally     |
| `public/assets/`                        | **v1, still hosted.** `github-mark.svg`, `github-mark-white.svg`            |
| `public/` (root files)                  | **Built.** Favicon set, `og.png`, `manifest.json`, `robots.txt`             |
| `.github/workflows/`                    | **Built.** `deploy.yml` (Pages) and `refresh-data.yml` (the 6-hourly fetch) |
| `index.html`, `styles.css`, `script.js` | **Deleted.** The v1 landing page, replaced by the Astro build               |

> [!IMPORTANT]
> **`images/` and `assets/` live under `public/`, and that is load-bearing.** Astro publishes
> only what is under `public/`, so anything moved out of it stops being served the moment the
> site deploys — silently, with no build failure, breaking every README across the account that
> hot-links a preview. `deploy.yml` fails the build if `dist/images` is ever empty.

## Toolchain

- Astro 7 + Tailwind CSS 4.3, matching `links-dileepa-dev`. Node 22+, npm.
- `npm run dev` · `npm run build` · `npm run preview` · `npm run check` · `npm run format`
- `npm run fetch` refreshes `src/data/snapshot.json`. The build never calls the API — it reads
  the snapshot on disk, so a build works offline and an API outage cannot fail a deploy.
- Deploys to GitHub Pages from `main` via Actions. **Pages must be set to build from GitHub
  Actions, not from a branch** — the legacy branch-root source serves the repository tree rather
  than the Astro build.

> The v1 rule _"do not add a bundler"_ is retired. It was correct for an image host and is wrong
> for a data-rendering site. Astro is the choice because it matches the platform's other static
> site and gives the design system and token setup for free.

## Data

**Everything is fetched at build time and baked into static output.** There are no runtime API
calls, no client-side fetching, and no secrets in the browser. A visitor loads HTML.

### Sources

| Data                                                 | Endpoint                               | Auth    |
| ---------------------------------------------------- | -------------------------------------- | ------- |
| Repo list, stars, languages, `has_pages`, `homepage` | `GET /users/dileepadev/repos`          | none    |
| Contribution calendar, commit/PR/issue totals        | GraphQL `user.contributionsCollection` | token   |
| Workflow runs                                        | `GET /repos/{o}/{r}/actions/runs`      | none    |
| Deployments                                          | `GET /repos/{o}/{r}/deployments`       | none    |
| Releases                                             | `GET /repos/{o}/{r}/releases`          | none    |
| Pages status, CNAME, build type                      | `GET /repos/{o}/{r}/pages`             | **PAT** |

Verified against the live API. Everything except the Pages endpoint reads unauthenticated;
`/pages` returns **404** without admin on the repo, which `GITHUB_TOKEN` does not have for other
repositories.

**The Pages endpoint is therefore optional, not required.** `has_pages` and `homepage` are
already on the public repo object, so the deployments view works without a PAT and simply gains
CNAME and build-status detail when one is present. Do not make a PAT a hard dependency for the
site to build.

### Auth

Use a token for rate-limit headroom regardless — unauthenticated is 60 requests/hour, which
cannot survey 56 repositories. `GITHUB_TOKEN` in Actions gives 5,000/hour and covers everything
but `/pages`. A fine-grained, **read-only** PAT with metadata access across owned repos covers
the rest.

### Budget

~56 public repos. Batch repo metadata through GraphQL in one or two queries; use REST per-repo
only for runs, deployments, and releases. That is roughly 170 REST calls per refresh against a
5,000/hour ceiling — comfortable, but do not add a fourth per-repo call without checking.

### Refresh

Scheduled every 6 hours, plus `workflow_dispatch`, plus a push to `main` that changes the fetch
script or the workflow. Every page states when its data was last fetched — a dashboard that hides
its own staleness is lying.

The refresh saves to the **`snapshot-data`** branch and `deploy.yml` reads from it. The snapshot
and history on `main` stop at 2026-12-31: they are the fallback and the starting point for local
work, so do not commit newer ones there. **Never delete `snapshot-data`** — it holds the only copy
of the history after that date.

### History

Each successful fetch commits a dated snapshot to `data/history/` on `snapshot-data`. This is the
one thing the GitHub API cannot give back: **it has no memory.** Snapshots turn point-in-time
numbers into trend lines, and they cost a few KB a day.

Never rewrite a historical snapshot. If a fetch produces bad data, add a correction — do not
edit the past.

## Coding standards

- Match the style already in the file you're editing.
- Astro components and plain CSS. No UI framework — this renders tables and numbers.
- All data access goes through `scripts/fetch-github.mjs`. Components read the snapshot; they
  never call the API.
- **The fetch script must degrade, never fail the build.** A rate limit, a 404, or a deleted
  repo produces a partial snapshot and a logged warning. A dashboard that goes offline because
  one endpoint moved is worse than one showing yesterday's numbers.
- Every number on the page traces to a field in the snapshot. No computed-in-template figures
  that cannot be checked against the source.
- Comments explain _why_, not _what_.

## Brand rules — v2.1.0

These are the **v2.1.0** rules (dileepadev#4).

- **No brand hue.** The accent is the text colour — `--brand` is Ink 100 `#F1F1F1` on Carbon and
  Paper 900 `#131313` on Paper. Colour appears only as a state: `--success`, `--error`,
  `--warning`. Never add a hue as an accent.
- Components use semantic tokens only — never a hex, never a raw ramp token.
- Three text steps: `--fg` for titles, `--fg-body` for running text, `--fg-muted` for metadata.
- Manrope for display and UI, JetBrains Mono for code and data. No third family.
- Weights 400, 500, 700 only. No 600. Every heading is 500; 700 is the display line and
  `<strong>` only. Nothing smaller than 13px (`--text-label`).
- Corners are fixed (panel, tile, block, inline), capsule (every control and field), or
  concentric (a row inside a tile). Never invent a radius.
- An edge means it acts: buttons, selects and interactive chips take `--border-strong`, fields
  take `--border-input`, labels take none.
- Every text link carries an arrow — `→` on the site, `↗` off it.
- The logo is the handle, `@dileepadev`: the `@` in `--fg-muted`, the wordmark in `--fg`, both
  Manrope 500, no gap. Black and white only.
- Sentence case everywhere — headings, buttons, nav, labels.
- Banned words, without exception: _passionate about, leveraging, cutting-edge, revolutionize,
  game-changing, unlock, seamless, AI enthusiast, thought leader, journey, humbled to announce,
  10x._

## Content and voice

The numbers are the argument. Do not editorialise them.

- **Do not lead with stars.** The account has 3. A "stars" hero tile invites exactly the wrong
  comparison and undersells 1,743 commits and 15 live deployments. Lead with volume of work:
  commits, repositories, deployments, languages.
- Report private contributions as a count only — `restrictedContributionsCount` is available and
  gives a truthful total without leaking anything.
- No growth-hacking framing. No "🔥 streak", no trophies, no rank badges.
- Empty and zero states say so plainly. A repo with no CI says "no workflows", not nothing.

### Shared UI parity

- Panels follow the main site's final soft treatment: shadow on Paper, a structural
  `--border` hairline on Carbon. `--border-strong` belongs to controls and menus.
- Section headings and footer copyright/navigation use Manrope. Data, including the
  footer's provenance note, keeps JetBrains Mono. Footer links use the main site's SVG
  arrow mask; the package version links to its own release, expected after publication.
- The inline navigation fits from 768px. Escape and breakpoint changes must move focus
  to a visible control; outside pointer presses and Tab must close menus without trapping focus.
- A column chart is an accessible list of individually named values. Never wrap its
  focusable marks in a single image role. Dropdown highlights use `aria-activedescendant`;
  repository filter results use a polite live region.

The voice rules in `DESIGN.md` §17 apply to every string, including column
headers and tooltips. There is no separate `voice.md`.

## Image migration

Project previews move to the repositories they document — `images/burgerplus-web/preview.png`
becomes an asset inside `burgerplus-web`.

> [!WARNING]
> **Every one of these paths is hot-linked from a README, and GitHub Pages cannot issue
> redirects.** Deleting a file breaks an image in someone's README with no error, no build
> failure, and no notification.

The order:

1. Copy the asset into its own repository.
2. Update the README there to reference the new path.
3. **Search every repository for the old `dileepadev.github.io/images/...` URL** and update each
   hit, including READMEs, issues, and the `dileepadev/docs/` tree.
4. Only once no reference remains, remove the file here.

Do not batch step 4. Retiring one project's images at a time is slower and recoverable;
deleting `images/` wholesale is neither.

**Nothing here is exempt.** Once the previews are gone, this repo keeps no assets on behalf of
another repository. If something needs to be linked from elsewhere, it belongs in
`dileepadev/docs/brand/`, not here.

## Testing

No test suite. Before calling a change done:

- `npm run build` clean.
- Run the fetch script against the live API and check the snapshot has the fields the page reads.
- **Test the degraded path** — run a build with a deliberately broken endpoint and confirm the
  site still builds and says what is missing.
- Run live/degraded fetch checks in a temporary repository copy so verification never replaces
  the working snapshot or rewrites history. The README records the local recipe.
- Both themes, and 375px width. Data tables are where narrow layouts break first.
- If any `images/` path was touched, verify every reference to it across the account.

## Docs

- `README.md` explains what the dashboard shows, where the data comes from, how to refresh it,
  and the image migration status.
- [`TODO.md`](TODO.md) records v2.1.0 scope; detailed progress stays in issue #7.
- `CHANGELOG.md` is new in v2.0.0.
- Document any new data source in the table above in the same commit that adds it.

## Git workflow

This repository does not carry the guideline documents the application repos do. The
conventions still apply:

- Branches: `feat/x`, `fix/x`, `docs/x`, `chore/x`. `main` is protected and deploys to Pages.
- Commits: `<type>(<scope>): <short message> (<issue refs>)` — types `feat`, `fix`, `docs`,
  `style`, `refactor`, `perf`, `test`, `chore`. v2.1.0 work traces to `refs #7`.
- The scheduled data refresh commits as `chore(data): refresh snapshot`. Keep it distinguishable
  from human commits — it will be the majority of the log.

**Pushing to `main` publishes immediately.** There is no preview environment.

## Secrets

- If a PAT is used for the Pages endpoint, it is **fine-grained and read-only**. It never needs
  write access to anything.
- Store it as a repository secret. Never in a workflow file, never in the snapshot, never in
  build output.
- **The snapshot is committed and public.** Before adding a field to it, confirm the value is
  already public on GitHub. The fetch script must never write a token, an email, or anything
  from a private repository beyond aggregate counts.

## Gotchas

- **Never rename or delete an existing image without auditing references first.** See **Image
  migration**. This is the failure mode that produces no error anywhere.
- **The Pages API 404s without a PAT.** That is permission, not a missing site. Fall back to
  `has_pages`.
- **`GITHUB_TOKEN` is scoped to this repository.** It reads other repos' public data fine, but
  has no admin anywhere else.
- **The API has no memory.** Anything you want a trend for must be snapshotted; you cannot ask
  for it retroactively.
- **The dashboard reports on itself.** Its own workflow runs and deployments appear in its own
  activity feed. Expect that, and do not filter it out — it is the most honest entry in the log.
- **A bot push does not deploy.** GitHub never triggers a workflow from a push made with
  `GITHUB_TOKEN`, so the refresh commit cannot start `deploy.yml` through `on: push`. The refresh
  dispatches the deploy explicitly instead. Remove that step and the site silently stops updating
  — that is exactly what happened from 2026-09-03 until #6.
- **The refresh cannot push to `main`.** `main` only accepts pull requests, administrators
  included. Every refresh failed from 2026-12-31 until #12 moved the data to `snapshot-data`.
- **A scheduled commit is still a commit.** The refresh will dominate this repo's history and
  will show up in the contribution calendar it renders. Use a consistent commit prefix so it can
  be filtered in the activity view.

## Brand vendoring and release review

- `docs/brand-tokens.css`, `docs/brand-guide.md`, `docs/design-system.md` and
  `DESIGN.md` are exact canonical copies. Re-copy; never tune a copy in place.
- The runtime token sheet removes only the Google Fonts import. Its header
  records the source and how fonts load. Application-specific styles
  use semantic tokens in global/component CSS.
- [docs/brand-source.md](docs/brand-source.md) records the source and the
  refresh procedure. There is no `docs/brand/` folder here: the logo, icons and
  covers live in `dileepadev` only.
- Detailed checklists belong in the GitHub issue, not in `TODO.md`.
- Merge, tag and GitHub release each require owner approval.
- **Tables scroll sideways on phones.** The first column is capped so the next
  one shows at the edge; `table.data--scroll` keeps the other cells on one line.
- **External arrows are one mask in the text colour**, as on `dileepa-dev`;
  never type `↗` or `→` into link text.
