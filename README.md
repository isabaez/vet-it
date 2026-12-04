# Vet-It

Vet-It is a web app where military veterans read and post reviews of employers and schools: company, interview and
education reviews, questions and answers, and job openings and programs that companies post. It was built as an
MVP in 2016–2019 and is being revamped as a showcase demo.

## Getting it running locally

**Prerequisites:** Node.js **11.11.0** (the `engines` pin in `package.json`; newer Node versions crash at startup,
see CLAUDE.md › Gotchas) and a MongoDB server that Mongoose 5 supports (4.4 works).

1. Install dependencies with `npm install` (`npm ci` fails: `npm-shrinkwrap.json` is out of sync with `package.json`).
2. Create `.env` in the repo root (it is git-ignored) with these variables:
   - `mlab`: the MongoDB connection string.
   - `faceBookClientID`, `faceBookClientSecret`, `linkedInClientID`, `linkedInClientSecret`: OAuth apps for social
     login. The app won't start without the two client IDs; placeholder values are enough for the pages that need
     no social login.
   - `sendgridAPIKey`: email for account verification and feedback.
   - `AWSKEY`, `AWSSecret`: S3 access for profile picture uploads.
3. Optional: `node seed.js` writes 200 companies from `companies.json`, with sample reviews, jobs and programs, into
   the database in `mlab`.
4. `npm start` serves the app at http://localhost:3000 (set `PORT` to change it).

There are no tests yet.

## Directory layout

```text
app.js           Express setup: views, session store, Passport strategies, routers
bin/www          starts the HTTP server (port 3000 or PORT)
routes/auth.js   register, login, Facebook and LinkedIn login, logout
routes/index.js  every other page; routes below its "Authentication wall" need a login
models/          Mongoose schemas (models.js)
views/           Handlebars pages, rendered inside layout.hbs
public/          page scripts (one per view), stylesheets/ and images/
config/          S3 upload and download helpers (processMedia.js)
seed.js          sample data loader, reads companies.json
```

`views/Not Used Views/`, `public/Not Used jquery/` and `routes/testing cleanup.js` are unused. `bin/` also holds
MongoDB binaries the app doesn't use.

## Working with Claude Code

This project is set up for [Claude Code](https://code.claude.com/docs). [CLAUDE.md](CLAUDE.md) holds the rules
Claude follows here; [CONTRIBUTING.md](CONTRIBUTING.md) describes the same workflow for people.

**Skills** (run with `/<name>`, or Claude runs them when they apply):
- `/update-changelog`: the dev runs it before a production deploy to write the release notes in CHANGELOG.md.
- `/update-readme`: checks this README against the code and fixes what drifted.
- `/update-claude-md`: keeps CLAUDE.md accurate; `/update-claude-md deep` audits it thoroughly.
- `/update-contributing`: keeps CONTRIBUTING.md in step with the workflow.

**Agents** (Claude runs them before opening a pull request):
- `code-reviewer`: reviews every change for bugs and the project's conventions.
- `security-auditor`: changes to login, sessions, uploads, user-written content, secrets or dependencies.
- `test-engineer`: logic changes without tests; proposes a test runner until one exists.
- `accessibility-auditor`, then `design-reviewer`: changes to views, page scripts or styles.
- `docs-reviewer`: changes to behaviour, commands, configuration or environment variables.
- `workstream-builder`: builds one part of a large change in its own worktree.

**Rules:** `.claude/rules/` holds conventions that load with matching files: `express.md` (escaping, sessions,
redirects and error handling in the server and views) and `accessibility.md` (keyboard, focus, labels and dialogs in
views and page scripts), plus `git-workflow.md`, the full git workflow, which loads in every session.

**Hooks:** a git guard blocks the git and gh commands the workflow never allows (merging into `develop` or
`master`, force pushes, discarding uncommitted work, editing CHANGELOG.md outside a release branch, …).
