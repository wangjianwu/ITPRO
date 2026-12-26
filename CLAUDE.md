# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

A single-page Kanban board for a fictitious bank's internal IT PMO, used as a demo/training tool. Everything is in `index.html`.

## Running and testing

There is no build, linter or test suite. Double-clicking `index.html` runs the app. Serve it over HTTP to use browser automation tools or to try email delivery (FormSubmit is expected to reject `file://` pages; this has not been verified):

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Verify changes by hand in a browser at desktop width and below 768px. Once `FORMSUBMIT_ENDPOINT` holds a real address, adding a task sends real email, so stub `window.fetch` when testing.

## Hard constraints (from the project spec)

- Vanilla HTML, CSS and JavaScript in the one file. No frameworks, npm, bundler or build step.
- No external resources: no CDNs, web fonts or image files. Icons are Unicode or inline SVG.
- No storage APIs (`localStorage`, `sessionStorage`, IndexedDB, cookies). A refresh resetting to the seed data is intended, and the header says so.
- FormSubmit's AJAX endpoint is the only backend, and the user's email address goes nowhere else.
- Do not use UOB's logo or trademarks or imitate an official UOB system. The wordmark is "IT PMO" with a blue palette. The `UOB-ITPM-####` task IDs and `[UOB IT PMO]` email subject are specified as written.
- No `alert()` or `confirm()`, and no `!important`.

## Architecture

- `state` is the single source of truth: `tasks`, `filters`, `ui` (open move menu, pending delete, dragged card, in-flight send) and `nextNumber`. Change state, then call `renderBoard()`.
- `buildColumns()` creates the four column shells once. `renderBoard()` replaces their cards and badges, updates the KPI boxes and tabs, and redraws the Timeline or Status panel when it is the active tab (`state.ui.tab`). Badges and the timeline follow the filters; KPIs and Status count all tasks.
- Card events are delegated on `#board` through `data-action` and `data-id`. Re-rendering destroys the focused element, so `renderBoard()` restores focus by those two attributes, and handlers call `focusControl()` when focus should move elsewhere.
- Cards are built as HTML strings: pass every value through `escapeHtml()`.
- `handleSubmit()` is optimistic: `addTask()` puts the card on the board before `notifyNewTask()` runs, and a failed send only shows a warning toast. `notifyNewTask()` throws without sending while the endpoint contains `YOUR_EMAIL`, and treats HTTP 200 with `success` other than `"true"` as a failure.
- Due dates are local-calendar `YYYY-MM-DD` strings compared as text. Use `isoDate()`, not `toISOString()`, which gives the UTC date.
- Every drag-and-drop action needs a keyboard equivalent (the "Move" control), and colour is never the only signal.
