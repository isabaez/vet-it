# vet-it — working agreements

Vet-It: a 2016–2019 MVP where military veterans read and post reviews of employers and schools ("Glassdoor for
veterans"). Express 4 + Handlebars views + Mongoose 5 / MongoDB + Passport, pinned to **Node 11.11.0**; listens on
**port 3000** (`PORT` overrides, `bin/www`). It is being revamped as a showcase demo; see the open `revamp` issues.
README.md is the product doc: read the section for the area you are touching before changing it.

## Commands

```bash
node --check routes/index.js   # syntax check of a changed file (no install needed)
npm start                      # node ./bin/www: needs Node 11, node_modules, MongoDB and .env (the dev runs it)
node seed.js                   # loads companies.json (200 companies) plus sample reviews into the database in `mlab`
```

- **No tests, linter, build or CI exist yet.** `npm ci` fails: `npm-shrinkwrap.json` is out of sync with
  `package.json`; `npm install` works.
- **Never run `npm start` or `seed.js` yourself:** both connect to whatever `mlab` in `.env` points at.

<!-- init-project:git-workflow v3 — managed by /init-project; re-sync replaces everything up to the end marker, so put project notes below it -->
## Git workflow

The full rules are in `.claude/rules/git-workflow.md`, which loads in every session; CONTRIBUTING.md describes the
same workflow for people. A hook (`.claude/hooks/git-guard.py`) blocks the commands the workflow never allows.

| Branch | Holds | Rules for Claude |
|---|---|---|
| `main` (or `master`) | Production | Never branch from it, open a PR into it, merge into it or push to it. The dev deploys by merging `develop` in a PR titled exactly `[ production deploy ]`. |
| `develop` | Reviewed work waiting for production; the base for all work | Cut every branch from an up-to-date `origin/develop` and open every PR into it. Never merge into it, commit on it or push to it. |
| `beta` (or `deploy`) | Features in review, merged together for QA | Merge a branch into it only when the dev asks. Never branch from it, merge it anywhere, or open a PR from or into it. |

- **Ask first:** show the exact command and wait for the dev's yes before any git or gh command that changes
  something (commit, push, pull, merge, switch, branches, worktrees, issues, PRs). Read-only commands run freely.
- **Issues:** every feature and fix has one; always ask before creating an issue or linking work to one.
- **Branches:** `feature/<issue>-<short-description>` or `fix/<issue>-<short-description>` from `origin/develop`;
  sub-branches `<branch>--<part>`. Catch up by merging `origin/develop` in; never rebase or force-push pushed work.
- **Pull requests:** into `develop`, body starting `Closes #<issue>`; run the project agents first. No changelog
  bullet: the dev writes the release notes with `/update-changelog`. The dev reviews and merges.
- **Always:** never stash, discard or reset uncommitted work; delete a branch only when the dev approves; never
  commit secrets; in a public repo keep personal and sensitive data out of files, commits, issues and PRs.
<!-- /init-project:git-workflow -->

### Branches in this project

`master` is production (no `main`), `develop` is the base, `beta` is QA. Nothing runs from a checkout, so nothing
restarts after a QA merge. Until the setup (2026) every change was a direct commit to `master`.

<!-- init-project:changelog v2 — managed by /init-project; re-sync replaces everything up to the end marker, so put project notes below it -->
## Changelog

`CHANGELOG.md` follows Keep a Changelog: `## [Unreleased]`, then releases `## [YYYY-MM-DD]` (the day the
`[ production deploy ]` merge reached production), newest first, each with `### Added`, `### Changed`, `### Removed`,
`### Fixed`, `### Security` in that order, only the ones that have bullets.
- **Only the dev writes it**, with `/update-changelog` before a production deploy: it cuts `changelog/<date>` from
  an up-to-date develop, writes a bullet for everything merged since the last release under `## [<date>]`, and opens
  a PR into develop. Claude never edits CHANGELOG.md or runs that skill on its own, and pull requests need no
  bullet. A hook blocks edits and commits of CHANGELOG.md outside a `changelog/` branch, so it is never changed on a
  feature branch, develop, production or the QA branch.
- One user-visible change per bullet, the reason in the wording, the issue at the end: "Export file names include
  the date, so exports from different days don't overwrite each other (#5)". Never invent a reason: ask the dev, and
  if there is none, state just the change. A correction to a release is a new bullet in the next one.
- Check it with `python3 .claude/skills/update-changelog/scripts/changelog.py lint CHANGELOG.md` from the repo root
  (`normalize --write` tidies it).
<!-- /init-project:changelog -->

## Architecture

- **Entry:** `bin/www` starts the HTTP server around `app.js`, which sets up Handlebars, the session (stored in
  MongoDB through `connect-mongo`), Passport (local, Facebook, LinkedIn strategies) and mounts `routes/auth.js` and
  `routes/index.js` at `/`.
- **Routes:** `routes/auth.js` has register, login, OAuth and logout. `routes/index.js` has every other page; the
  routes above its "Authentication wall" `router.use` (about line 730) are public, everything below needs a login.
- **Data:** all schemas are in `models/models.js` (User, Veteran, Company, CompanyReview, InterviewReview,
  EducationReview, Follow, Question, Reply, JobOpening, Program). The connection string comes from `mlab` in `.env`
  (`models/connect.js` is local-only and fully commented out).
- **Views:** `views/*.hbs` render inside `views/layout.hbs`, which loads jQuery, Bootstrap 3 and every
  `public/*.js` page script on every page, so a script runs on pages it wasn't written for.
- **Outside services:** SendGrid email (verification, feedback) in both route files; profile pictures go through
  `multer` into `uploads/` and then S3 (`/addProfilePicture`, plus `config/processMedia.js`).

## Recipes

### Add a page
1. Add the route in `routes/index.js`, above the Authentication wall if it is public, below if not.
2. Add `views/<page>.hbs`; it renders inside `views/layout.hbs`.
3. Page script: add `public/<page>.js` and a `<script>` tag for it in `views/layout.hbs`.

### Add a field to a review
1. Add it to the schema in `models/models.js`.
2. Add the input to the form view (`views/companyReview.hbs`, `interviewReview.hbs` or `educationReview.hbs`).
3. Read it in the matching `router.post('/<kind>Review/:id')` handler in `routes/index.js`, and show it on
   `views/companyProfile.hbs` (and the scroll template string in `views/dashboard.hbs` if it lists reviews).

### Change a design element
1. Site styles are in `public/stylesheets/style.css`; the local `public/stylesheets/bootstrap.css` loads after it in
   `views/layout.hbs`, so Bootstrap wins on equal specificity.
2. Brand images are in `public/images/`; fonts (Cairo, Open Sans) come from Google Fonts in `views/layout.hbs`.

<!-- init-project:conventions v1 — managed by /init-project; re-sync replaces everything up to the end marker, so put project notes below it -->
## Code conventions and accessibility

These apply to new and changed code; existing code is brought in line through its refactor issue, not in passing.
Stack-specific practice from the official docs is in `.claude/rules/`, which loads with the files it covers.
- **Names:** descriptive, not verbose. No single-letter names, loop counters and callback parameters included
  (`index`, `event`, `error`).
- **CSS:** BEM with descriptive block names (`savings-card__total--negative`); never style by id. Style state through
  its semantic attribute when one exists (`[aria-expanded="true"]`, `[aria-current]`, `:disabled`), else a modifier.
- **JS hooks:** prefer the framework's refs. When a script has to find an element, use a `js-` prefixed class
  (`js-period-toggle`) that is never styled; never hook onto a styling class.
- **Accessibility (WCAG 2.2 AA):** native elements first; everything works by keyboard alone, in a logical order,
  with a visible focus indicator and no traps; every control has an accessible name; text contrast 4.5:1 (3:1 for
  large text and UI parts); colour is never the only signal; respect `prefers-reduced-motion`; targets ≥ 24×24 px.
- **Legibility:** body text 16px or more, set in `rem`; line-height 1.5 or more; lines of about 80 characters at
  most; layouts survive 200% zoom and a 320px-wide viewport.
- **Helpers:** reuse the project's accessibility helpers (listed below). When a pattern repeats (visually hidden
  text, skip link, focus management, live announcements), add a helper instead of a one-off.
<!-- /init-project:conventions -->

### Conventions in this project

- Express and Handlebars practice from the official docs: `.claude/rules/express.md`. Existing code (callbacks,
  `var`, single-letter names, camelCase classes in `style.css`) is left as is until the revamp issues replace it.
- `views/Not Used Views/`, `public/Not Used jquery/` and `routes/testing cleanup.js` are dead code: nothing loads them.

### Accessibility in this project

- No helpers yet: no skip link, focus-visible style, reduced-motion rule or live region. Bootstrap's `.sr-only`
  exists in `public/stylesheets/bootstrap.css` but no view uses it. Rules: `.claude/rules/accessibility.md`.
- Bootstrap 3 modals (`data-dismiss="modal"`) are the only dialogs. No contrast check exists.

<!-- init-project:agents v2 — managed by /init-project; re-sync replaces everything up to the end marker, so put project notes below it -->
## Agents

Project agents live in `.claude/agents/`. Before opening or updating a PR, run the ones this project has that apply,
giving each the absolute path of the checkout or worktree. `test-engineer` goes first, alone; then the rest in one
message, except `design-reviewer`, which starts after `accessibility-auditor` returns (they share the browser).
- `test-engineer`: logic changed without matching tests. `code-reviewer`: always.
- `security-auditor`: the diff touches an area its "This project" section lists, or adds dependencies, endpoints,
  file or network access, or secret handling.
- `accessibility-auditor`, then `design-reviewer`: UI files changed.
- `docs-reviewer`: behaviour, commands, config, env vars or ports changed; it also checks CONTRIBUTING.md, the README's
  Claude section, that the PR body gives the reason and that CHANGELOG.md is untouched. `workstream-builder`: one
  sub-branch, in a worktree Claude made.
Fix each finding or list it as deferred in the PR body. Prefer these agents over the built-in `/code-review` and
`/security-review`: they know this project.
<!-- /init-project:agents -->

## Deployment

None today. It used to run on Heroku from `master` (the OAuth callback URLs in `app.js` still point there). The
revamp plans a demo at a subdomain of the dev's personal site, deployed from `master`.

## Gotchas

- **Node 11 only:** the abandoned `s3` package pulls in `graceful-fs@3`, which crashes on Node 12+ at startup
  ("primordials is not defined").
- **Startup needs the OAuth IDs:** Passport throws if `faceBookClientID` or `linkedInClientID` is unset.
- **Passwords are compared in plain text** in `app.js`'s LocalStrategy, and the session secret is the literal
  `"secret"`.
- **`GET /cleanup` is public and deletes** unverified users older than a week (`routes/index.js`); it never responds.
- **`bin/mongo`, `bin/mongod`, `bin/mongos` are committed** macOS x86_64 binaries (about 160 MB); the app doesn't
  use them.
- **`.env` and `models/connect.js` are never committed** (both git-ignored, with any `.env.*` except the templates
  `.env.example`, `.env.sample`, `.env.template` and `.env.dist`). A 2019 `.env` leaked into the public history (#7
  tracks its revocation and purge); clones, forks and GitHub's pull-request refs from before the purge may still hold
  it, so never quote old commits' contents.
