# Minason Web Launcher

A minimal single-button SVG launcher for Minason Web.

Clicking the button synchronously opens a detached `about:blank` tab and builds the same full-screen wrapper used by the Minason Classroom launcher: classroom-style tab title and favicon, dark loading screen, and an iframe with the supported fullscreen, media, clipboard, camera, microphone, pointer-lock, and gamepad permissions.

At launch time, it requests the latest commit on `minasonchicabison/clever` branch `main` from the GitHub API, validates the 40-character commit SHA, and loads `minason.online.svg` from jsDelivr pinned to that exact SHA inside the iframe. The tab itself remains on `about:blank`.

Open `index.svg` directly as a top-level browser document. SVG scripts do not run when the SVG is embedded as an image inside another page. Pop-ups must be allowed for the launcher to open its detached tab.
