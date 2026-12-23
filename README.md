# Minason Web Launcher

The launcher is a standalone SVG (`index.svg`) with one centered button on a black background.

When clicked, it opens a detached `about:blank` tab, fetches the latest commit SHA for `minasonchicabison/clever` on `main` from the GitHub API, and redirects that tab to `minason.online.svg` through jsDelivr using the exact 40-character SHA.

Open `index.svg` directly as a document in a browser. SVG scripts will not run when the SVG is embedded as an image inside another page; it must be opened as a top-level document.
