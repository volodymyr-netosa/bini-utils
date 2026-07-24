# bini-utils

Small standalone web tools. Each lives in its own folder and is a self-contained
static page — open its `index.html` in any browser (no build step, no server, no
network).

## Tools

- **[binilandtiles-config](binilandtiles-config/)** — visual editor for the BiniLand
  lobby tile grid: drag tiles to arrange them, with a live JSON view side-by-side.

## Hosting

Served as static files (e.g. GitHub Pages). The landing page (`index.html`) links to
each tool; a tool is reachable directly at `…/<tool-folder>/`.
