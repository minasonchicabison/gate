# Minason Web Launcher

A single-button SVG launcher for Minason Web.

The new tab wrapper and iframe configuration match the `openMinasonWebV2()` implementation in `minasonclassroomfallback.html`: it opens `about:blank`, sets the same `Home - Classroom` title and favicon, uses the same dark loading overlay, and applies the same iframe title, permissions, sandbox and referrer policy.

The only functional URL change is that the hardcoded jsDelivr commit is resolved dynamically on every click through the GitHub API:
`https://api.github.com/repos/minasonchicabison/clever/commits/main`

The returned 40-character SHA is validated and used in:
`https://cdn.jsdelivr.net/gh/minasonchicabison/clever@<sha>/minason.online.svg`

Open `index.svg` directly as a top-level browser document. SVG scripts do not run when the SVG is embedded as an image. Allow pop-ups for the launcher origin.
