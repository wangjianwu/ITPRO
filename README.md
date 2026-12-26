# ITPRO

IT PMO Kanban board: a single-page demo and training tool for a **fictitious** bank's internal IT PMO. All data is made up, and it is not affiliated with any real bank.

![IT PMO dashboard with KPI boxes, view tabs and a four-column Kanban board](docs/screenshot.png)

## Features

- Cute retro design with animation, which is turned off when the system asks for reduced motion
- Big KPI boxes: total, percent complete, in progress, blocked, overdue and due in 7 days
- Tabs for the Board, a due-date Timeline by project, and Status charts with project health
- Four board columns (Backlog, In Progress, Blocked, Done) with task counts
- Built-in chat assistant that looks up tasks on the page (not generative AI) and speaks its greeting
- A pop-up reminder of the IT meeting after 10 seconds on the page
- Add and delete tasks
- Move tasks by drag and drop or with the keyboard-friendly "Move" control
- Filter by project, assignee and priority
- Overdue tasks are labelled
- Nothing is stored: refreshing the page resets the board to the demo tasks
- Optional email notification for new tasks through FormSubmit, off until an address is set in `index.html`

## Run locally

Double-click `index.html`, or serve it over HTTP:

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

There is no build step or dependency: vanilla HTML, CSS and JavaScript in one file.

## Deployment

GitHub Actions ([.github/workflows/pages.yml](.github/workflows/pages.yml)) publishes `index.html` to GitHub Pages on every push to `main`. The Pages source must be set to "GitHub Actions" in the repository settings.

Live site: <https://wangjianwu.github.io/ITPRO/>
