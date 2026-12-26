---
description: Scan for secrets, push to GitHub, update the README, deploy to GitHub Pages and fill in the About section
argument-hint: <github-repo-url or owner/name>
disable-model-invocation: true
---

Publish this project to the GitHub repository given in: $ARGUMENTS

If no repository was given, show the current `git remote -v` and ask which repository to use. Do not guess. Accept a full URL or `owner/name`.

Follow the steps in order. Step 1 must pass before anything is pushed. Follow CLAUDE.md throughout.

## Before starting

- Check `git status`, `git remote -v`, the current branch and whether `gh auth status` succeeds.
- If `origin` points to a different repository from the one given, ask before changing it.
- If `gh` is missing or not signed in, continue with what `git` can do, and give me the exact manual steps for the rest at the end. Never ask me to paste a token into the chat.
- Find out whether the repository is public. Tell me before making a private repository public.

## 1. Sensitive data scan (before any push)

Scan every file that will be pushed, the files that will be deployed to the site, and the git history (`git log -p --all`, including author names and email addresses). Look for:

- API keys, tokens, passwords, private keys and connection strings
- `.env` files, credential files and local settings such as `.claude/settings.local.json`
- Real email addresses (including the one in `FORMSUBMIT_ENDPOINT`), phone numbers and personal names
- Local file paths, internal hostnames and private IP addresses
- Real company data, logos or trademarks

Report each finding with file, line and a masked value. If there are findings, stop and ask me what to do. A secret that is already in git history must be revoked; deleting the file is not enough. Do not rewrite history without my approval.

## 2. Screenshot

Capture the app with the Playwright MCP server before writing the README:

- serve the project with `python -m http.server 8765 --bind 127.0.0.1`
- resize to 1440x900 (`browser_resize`), open `http://127.0.0.1:8765/index.html` (`browser_navigate`) and take a full-page `browser_take_screenshot`
- save it as `docs/screenshot.png`, look at it to confirm it shows the current app and no personal information, and stop the server
- if the Playwright server is not connected, tell me; do not reuse an old screenshot or a hand-taken one

## 3. README

Create `README.md`, or edit the existing one and keep what is still accurate. Include: what the project is, its features, how to run it locally, how it is deployed, and the live site link. Embed `docs/screenshot.png` near the top, with alt text. State that it is a fictitious demo.

## 4. CI/CD with GitHub Actions

Reuse `.github/workflows/pages.yml` if it exists; otherwise create it. It must:

- run on pushes to the default branch and on manual dispatch
- check that `index.html` exists and fail if a likely secret is found, before deploying
- publish only the site files (`index.html`), not the rest of the repository

This project has no build, linter or test suite, so do not add npm or a build step.

## 5. Push

Show me the files to be committed and the commit message, then commit and push. Leave out untracked files that are not part of the project, and tell me which ones. Never force-push. If the push is rejected, stop and explain why.

## 6. GitHub Pages

Set the Pages source to "GitHub Actions" (`gh api`), then watch the workflow run until it finishes. If it fails, read the log, fix the cause and push again. Open the live URL and confirm it returns HTTP 200 and serves this app.

## 7. About section

Use `gh repo edit` to set:

- the description: one sentence about the project
- the website: the live GitHub Pages URL
- topics (tags): all that accurately apply, up to 20, lowercase with hyphens, for example `kanban`, `vanilla-javascript`, `html`, `css`, `github-pages`, `github-actions`, `project-management`, `demo`

Read the values back to confirm they were saved.

## 8. Final check and report

Repeat the sensitive data scan on the live page. Then report: the repository URL, the live URL, the workflow result, the About values, the scan result, and anything skipped or left for me to do by hand.
