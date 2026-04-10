# AGENTS.md — Dev Tools Design System

Agent instructions for the `tools` repository.
This file is read by AI coding agents (Copilot, Claude, Cursor, Windsurf, Codex, etc.) on every request.
Keep it concise. Detailed specs live in `DESIGN.md` and `shared/` file headers.

---

## Project

A collection of standalone developer utility tools. Each tool is a **single vanilla HTML file** — no build step, no framework, no bundler. All files are served directly from disk or a static host.

**Tools:**
- `index.html` — tool directory / landing page
- `tools/blur-image.html` — blur sensitive areas of images
- `tools/fake-tweet.html` — generate fake tweet screenshots
- `tools/jsoneditor.html` — JSON editor and formatter
- `tools/markdown-merger.html` — merge multiple markdown files
- `tools/markdown-renderer.html` — markdown + Mermaid live preview
- `tools/pdf-to-markdown.html` — convert PDFs to markdown
- `tools/tool-template.html` — reference template for new tools

---

## Design System

### North Star
**Warp-inspired warm dark aesthetic** — see `DESIGN.md` for the full specification. Every color traces back to a token in `shared/tokens.css`. No hardcoded hex values outside that file.

### Fonts

Two font roles — do not swap them:

| Role | Family | Token |
|------|--------|-------|
| UI text — headings, body, buttons, labels, nav | `system-ui, -apple-system, 'Helvetica Neue', Arial, sans-serif` | `var(--font-ui)` |
| Code / terminal — `<code>`, `<pre>`, `<kbd>`, monospace displays | `'Berkeley Mono', 'IBM Plex Mono', ui-monospace, ...` | `var(--font-mono)` |

No Google Fonts. Both stacks are defined in `shared/tokens.css`. Do not add any `<link>` tags for fonts.

### Light/Dark Mode
All tools support both themes. The active theme is set via `data-theme="dark"` or `data-theme="light"` on the `<html>` element. Semantic tokens in `shared/tokens.css` provide different values per theme.

Theme toggle pattern — add to every tool's `<html>` and JS:
```html
<html lang="en" data-theme="dark">
<meta name="color-scheme" content="dark light">
```

```js
(function() {
    var saved = localStorage.getItem('theme');
    var preferred = window.matchMedia('(prefers-color-scheme: light)').matches ? 'light' : 'dark';
    var theme = saved || preferred;
    document.documentElement.setAttribute('data-theme', theme);
    var btn = document.getElementById('theme-toggle');
    if (btn) btn.textContent = theme === 'dark' ? 'light' : 'dark';
})();
document.getElementById('theme-toggle').addEventListener('click', function() {
    var current = document.documentElement.getAttribute('data-theme');
    var next = current === 'dark' ? 'light' : 'dark';
    document.documentElement.setAttribute('data-theme', next);
    localStorage.setItem('theme', next);
    this.textContent = next === 'dark' ? 'light' : 'dark';
});
```

Add the toggle button (use `.theme-toggle` class from `shared/components.css`):
```html
<button class="theme-toggle" id="theme-toggle">light</button>
```

### Shared CSS Files

| File | Purpose |
|------|---------|
| `shared/tokens.css` | CSS custom property definitions — primitives and semantics, dark + light mode |
| `shared/base.css` | `@layer` stack declaration, CSS reset, element defaults |
| `shared/components.css` | Reusable UI component classes |

**Required `<head>` order** (no font links — fonts are in the stack):
```html
<link rel="stylesheet" href="../shared/tokens.css">
<link rel="stylesheet" href="../shared/base.css">
<link rel="stylesheet" href="../shared/components.css">
<style>/* tool-specific overrides only */</style>
```
Use `href="shared/..."` (no leading `../`) for `index.html` in the repo root.

---

## Rules

These rules are absolute. Do not deviate.

1. **Never hardcode a color hex, rgb(), or rgba() value** outside of `shared/tokens.css`. Use semantic tokens: `var(--color-bg)`, `var(--color-text)`, etc. Exception: RGBA values needed inside CSS functions (e.g. `radial-gradient`) that can't use custom properties may be stored in tool-local CSS variables prefixed `--local-*`.

2. **Never modify primitive tokens** (`--color-warp-*`, `--color-blue-*`, etc.). To adjust color intent, change a semantic token or add one.

3. **Never use `!important`** except inside `@layer reset` (where it is already present).

4. **Never use inline `style=""` attributes** for static styles. Dynamic JS-driven values (e.g. `element.style.width = value + 'px'`) are fine.

5. **Always use semantic tokens** in component and layout CSS, not primitive tokens:
   - ✅ `color: var(--color-text-secondary);`
   - ❌ `color: var(--color-warp-500);`
   - ❌ `color: #868584;`

6. **Always load shared CSS in order**: `tokens.css` → `base.css` → `components.css` → tool `<style>`.

7. **Tool-specific CSS goes in an inline `<style>` tag** after the shared `<link>` tags.

8. **Prefer `@layer overrides { }` for tool overrides** when changing a shared component's appearance.

9. **For `fake-tweet.html` preview area**: the tweet card has isolated Twitter-accurate styles that must NOT inherit from the design system.

10. **No shadows anywhere.** The design is intentionally flat — no `box-shadow`, no `filter: drop-shadow`, no `backdrop-filter`. Depth is communicated through semi-transparent borders and background color shifts only.

11. **Border radius scale**: `4px` for buttons/containers/badges, `6px` for inputs, `8px` for cards/images, `12px` for large containers, `50px` for pill CTAs. Use the provided radius tokens — do not invent per-element values.

12. **Typography weight**: Use `var(--font-weight-regular)` (400) for almost all text. Use `var(--font-weight-medium)` (500) for buttons, card titles, and emphasis only. Never use `var(--font-weight-bold)` (700) for UI — Warp's design avoids bold weight entirely.

13. **Every new tool must include the theme toggle** (see "Light/Dark Mode" above).

---

## CSS Layer Stack

```
@layer reset, tokens, base, components, utilities, overrides;
         ↑                                               ↑
      lowest priority                            highest priority
```

Un-layered styles beat all layered styles. Use for emergency one-offs only.

---

## Token Quick Reference

```css
/* Backgrounds */
var(--color-bg)           /* main canvas — Deep Void warm near-black */
var(--color-bg-panel)     /* sidebar / panel / card */
var(--color-bg-toolbar)   /* top bar */
var(--color-bg-hover)     /* hover state */
var(--color-bg-active)    /* selected / active */

/* Text */
var(--color-text)           /* Warm Parchment (#faf9f6) — primary */
var(--color-text-secondary) /* Stone Gray (#868584) — labels, captions */
var(--color-text-muted)     /* Stone Gray — placeholders, disabled */
var(--color-text-link)      /* Muted Purple (#666469) — underlined links */
var(--color-text-on-input)  /* text inside inputs */

/* Borders (Mist — semi-transparent warm light) */
var(--color-border)         /* rgba(226,226,226,0.35) — default mist border */
var(--color-border-strong)  /* same mist — no hard outlines in Warp system */
var(--color-border-focus)   /* focus ring — accent blue */

/* Interactive */
var(--color-accent)          /* primary blue (#007aff) */
var(--color-accent-hover)    /* blue hover */
var(--color-accent-active)   /* blue active */

/* Buttons */
var(--color-btn-bg)          /* Earth Gray (#353534) — button background */
var(--color-btn-text)        /* Ash Gray (#afaeac) — button text */

/* Status */
var(--color-success)  var(--color-success-hover)
var(--color-warning)  var(--color-warning-hover)  var(--color-error)
var(--color-error-hover)  var(--color-error-active)

/* Syntax highlighting */
var(--color-syntax-kw)   /* keywords */
var(--color-syntax-str)  /* strings */
var(--color-syntax-num)  /* numbers */
var(--color-syntax-cmt)  /* comments */
var(--color-syntax-fn)   /* functions */
var(--color-syntax-tp)   /* types */
var(--color-syntax-attr) /* attributes */

/* Fonts */
var(--font-ui)    /* system sans-serif — all UI text */
var(--font-mono)  /* Berkeley Mono — code/terminal only */

/* Spacing (8px base grid) */
var(--space-2)  /* 8px  */  var(--space-4)  /* 16px */
var(--space-5)  /* 20px */  var(--space-6)  /* 24px */
var(--space-8)  /* 32px */  var(--space-12) /* 48px */

/* Radius */
var(--radius-control)  /* 4px — buttons, containers, badges */
var(--radius-input)    /* 6px — inputs only */
var(--radius-card)     /* 8px — cards, images */
var(--radius-large)    /* 12px — large containers */
var(--radius-pill)     /* 50px — pill CTAs */

/* Typography */
var(--font-weight-regular)  /* 400 — dominant, nearly all text */
var(--font-weight-medium)   /* 500 — buttons, card titles, emphasis */
var(--line-height-tight)    /* 1.00 — interactive elements */
var(--line-height-standard) /* 1.50 — body text, headings */
var(--line-height-relaxed)  /* 2.00 — captions, button text */
```

---

## Component Classes Quick Reference

```html
<!-- Buttons -->
<button class="btn">primary — Earth Gray fill, Ash Gray text</button>
<button class="btn btn-pill">pill CTA — 50px radius</button>
<button class="btn btn-secondary">outline secondary</button>
<button class="btn btn-danger">danger red</button>
<button class="btn btn-success">success green</button>
<button class="btn btn-ghost">ghost transparent</button>
<button class="btn btn-sm">small size modifier</button>
<button class="theme-toggle" id="theme-toggle">light</button>

<!-- Form inputs (Warp: dark bg in dark mode, mist border, 6px radius) -->
<input type="text" placeholder="...">
<textarea>...</textarea>
<select>...</select>

<!-- Header -->
<header class="app-header">
  <span style="font-weight:var(--font-weight-medium);">Title</span>
  <div style="flex:1"></div>
  <button class="theme-toggle" id="theme-toggle">light</button>
</header>

<!-- Upload zone -->
<div class="upload-zone" id="drop-zone">
  <p>Click or drag file here</p>
</div>

<!-- Tabs -->
<div class="tabs__list" role="tablist">
  <button class="tabs__tab is-active" role="tab">Tab 1</button>
  <button class="tabs__tab" role="tab">Tab 2</button>
</div>
<div class="tabs__panel">...</div>

<!-- Toast -->
<div class="toast" id="toast">Copied!</div>
<script>
  toast.classList.add('visible');
  setTimeout(() => toast.classList.remove('visible'), 2000);
</script>
```

---

## What NOT to do

- ❌ Add Google Fonts or any font `<link>` tags — font stacks are in tokens.css
- ❌ Hardcode any color value outside `shared/tokens.css`
- ❌ Use shadows (`box-shadow`, `drop-shadow`, `backdrop-filter`)
- ❌ Use border radius values not in the token scale (4/6/8/12/50px)
- ❌ Use `!important` outside `@layer reset`
- ❌ Use `font-weight: 700` or `var(--font-weight-bold)` in UI — use medium (500) instead
- ❌ Create per-tool `.css` files (inline `<style>` only unless >200 lines)
- ❌ Wrap tool-specific `<style>` in `@layer base` or `@layer components`
- ❌ Reference Twitter/X brand colors outside `.tweet-card` in `fake-tweet.html`
- ❌ Ship a new tool without theme toggle support
- ❌ Change `color-scheme` to `dark` only — all tools support both modes

---

## Detailed Documentation

- Full visual spec and design rationale: `DESIGN.md`
- Token architecture: `shared/tokens.css` file header
- Layer stack: `shared/base.css` file header
- Component API: `shared/components.css` file header
