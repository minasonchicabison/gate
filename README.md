# Minason Web Launcher

A minimal single-button SVG launcher for Minason Web.

Clicking the button opens a detached `about:blank` tab. The tab stays on `about:blank` and displays Minason Web full-screen inside an iframe. The launcher fetches the current commit SHA for `minasonchicabison/clever` on `main`, then loads `minason.online.svg` from jsDelivr pinned to that exact SHA.

Open `index.svg` directly as a top-level browser document. SVG scripts do not run when the SVG is embedded as an image inside another page. Pop-ups must be allowed for the launcher to open its detached tab.
