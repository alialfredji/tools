# Tools

Small browser tools, each one a single HTML file.

- For anyone who wants a quick utility without installing anything.
- No build step, no framework. Open the file and it works.
- Live at https://zayl.dev/tools/

## Tools

| Tool | What it does |
| --- | --- |
| [Blur image](tools/blur-image.html) | Blur sensitive areas of images |
| [Fake tweet](tools/fake-tweet.html) | Make a tweet-style screenshot |
| [JSON editor](tools/jsoneditor.html) | Edit and format JSON |
| [Markdown merger](tools/markdown-merger.html) | Merge several Markdown files into one |
| [Markdown renderer](tools/markdown-renderer.html) | Live Markdown preview with Mermaid diagrams |
| [PDF to Markdown](tools/pdf-to-markdown.html) | Convert a PDF into Markdown |

## Quick start

Use the live site, or run it locally:

```sh
git clone https://github.com/alialfredji/tools.git
cd tools
open index.html
```

Any static file server works too.

## Structure

```
tools/
├── index.html          # Tool directory / landing page
├── tools/              # Individual tool files
└── shared/
    ├── tokens.css      # Design tokens (CSS custom properties)
    ├── base.css        # CSS reset, layer stack, element defaults, utilities
    └── components.css  # Reusable UI component classes
```

## Design

All tools share one warm dark design system, described in [DESIGN.md](DESIGN.md).
Colors and fonts live as CSS custom properties in `shared/tokens.css`.
Tool files don't hardcode hex values.

Every tool links the shared CSS in this order: `tokens.css`, then `base.css`, then `components.css`.
Tool-specific styles go inline after that.

## Adding a tool

1. Copy `tools/tool-template.html` to a new file in `tools/`.
2. Link the shared CSS from `../shared/`.
3. Follow the design rules in `AGENTS.md`.
4. Add the file and a description to the lists in `index.html`.
