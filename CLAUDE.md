# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this project is

**Guia-Infra-N2** is a single-page, self-contained web app that serves as a
study/knowledge base for **infrastructure N2 (level-2) support** work. It's a
personal reference and study aid for Igor Rafhael at 2Com Consulting, covering
Linux, LVM, file permissions, Samba, pfSense, an Oracle Linux lab, quizzes, and
lab checklists.

- **All user-facing content is in Portuguese (pt-BR).** This is a hard
  convention — keep every card title, body, mnemonic, quiz, alert, and checklist
  item in Portuguese. Do not translate content to English.
- It's an installable **PWA** (inline manifest + inline SVG icons), designed to
  be used on a phone or desktop like a pocket reference.
- It's **static** — no backend, no build step, no package manager, no tests.

## Repository layout

```
.
├── index.html    ← the entire application (HTML + inline CSS + inline JS)
├── README.md     ← one-line description
└── CLAUDE.md     ← this file
```

That's it. There is no `package.json`, no bundler, no framework, no lockfile,
and no `.github/` tooling. `index.html` is ~1150 lines and is the whole app.

## Architecture of `index.html`

The file has three parts, in order:

1. **`<head>`** — PWA metadata, inline SVG favicon/apple-touch-icon as `data:`
   URIs, an inline web-app manifest built at runtime from a JS object and
   attached via a `Blob` URL, and one big inline `<style>` block.
2. **`<body>`** — a small static shell: `<header>` (logo, title, search box),
   an empty `<div class="tabs">`, an empty `<div class="content">`, and a
   scroll-to-top button. The tabs and content are rendered by JS.
3. **`<script>`** — a single `DATA` object that holds *all* content, plus the
   render/interaction functions.

### The `DATA` object is the source of truth

Everything the user sees comes from the `DATA` object. It is a map of
**tab key → tab definition**:

```js
const DATA = {
  lvm:        { label: "💾 LVM",           sections: [ ... ] },
  permissoes: { label: "🔐 Permissões",    sections: [ ... ] },
  samba:      { label: "🗂️ Samba",         sections: [ ... ] },
  pfsense:    { label: "🔥 pfSense",        sections: [ ... ] },
  quiz:       { label: "🧠 Quiz",          sections: [ ... ] },
  lab:        { label: "✅ Lab Checklist", sections: [ ... ] },
};
const TABS_ORDER = ['lvm','permissoes','samba','pfsense','quiz','lab'];
```

`TABS_ORDER` controls the order the tabs appear in. A key must be in **both**
`DATA` and `TABS_ORDER` to show up.

Each tab has a `sections` array. A section renders as one of three types,
detected by which field it contains:

- **Concept cards** — section has a `cards` array (default content type).
- **Quiz** — section has `quiz: true` and a `questions` array.
- **Checklist** — section has a `checklist` array of strings (renders with a
  progress bar).

#### Card shape

```js
{
  icon: "🏗️",                          // emoji shown left of the title
  title: "A Hierarquia LVM — ...",     // card heading
  anchor: "CONSTRUÇÃO",                // short badge text (uppercase)
  anchorClass: "anchor-blue",          // badge color class (see palette below)
  anchorMental: "Pensa numa ...",      // the "mental anchor" / mnemonic callout
  anchorClass2: "anchor-blue-box",     // color class for the mnemonic callout box
  body: "O LVM abstrai ...",           // explanatory paragraph
  cmds: `...`,                         // command block, an HTML string (see below)
  alert: { type: "alert-blue", text: "..." }  // optional highlighted warning/tip
}
```

Cards are accordions: collapsed by default, click to expand (`toggleCard`).

#### Quiz shape

```js
{
  q: "Pergunta...",
  opts: ["A", "B", "C", "D"],   // rendered as buttons labelled A., B., C., D.
  correct: 1,                    // zero-based index of the right option
  feedback: "✓ Explicação..."    // shown after answering
}
```

#### Checklist shape

Just an array of Portuguese strings. Each renders as a clickable checkbox; a
progress bar at the top reflects completion.

### The mnemonic teaching pattern (preserve this)

Concept cards deliberately follow a fixed didactic structure. When adding or
editing cards, keep the pattern:

1. **`anchorMental`** — a memorable real-world analogy or rule of thumb (the
   "âncora mental"), shown in a colored callout with a 💡.
2. **`body`** — a short plain-language explanation.
3. **`cmds`** — the actual commands / config.
4. **`alert`** — a critical warning or pro-tip (often the thing that bites you
   in production).

This "anchor → explain → do → warn" flow is the point of the guide. Don't
flatten cards into bare command dumps.

### Rendering & interaction functions

| Function | Role |
|---|---|
| `renderTabs()` | Builds the tab bar from `TABS_ORDER` / `DATA`. |
| `render()` | Renders the active tab's sections, applying the live search filter. |
| `setTab(t)` | Switches tabs, clears the search box, re-renders. |
| `toggleCard(id)` | Expands/collapses a concept card. |
| `toggleCheck(id)` | Toggles a checklist item, updates `checkedItems` + progress. |
| `updateProgress()` | Recomputes the checklist progress bar. |
| `answerQuiz(...)` | Reveals correct/wrong styling and feedback for a quiz option. |
| `installApp()` | Triggers the PWA install prompt (`beforeinstallprompt`). |

Element IDs are generated deterministically from position, e.g.
`card_<tab>_<sectionIndex>_<cardIndex>`, `q_<tab>_<si>_<qi>`,
`chk_<tab>_<si>_<ci>`. Search matches against card title/body/cmds/mnemonic and
quiz question/options.

## Styling conventions

- **Theme:** dark "terminal / cyberpunk neon" aesthetic. All colors are CSS
  custom properties in `:root` (`--neon-blue`, `--neon-green`, `--neon-orange`,
  `--neon-pink`, `--neon-yellow`, `--neon-purple`, plus `--bg*`, `--text`,
  `--muted`, `--border`).
- **Fonts:** `Share Tech Mono` (monospace, code/labels) and `Exo 2` (display),
  loaded via a Google Fonts `@import` at the top of the `<style>` block.
- **Color palette for badges/callouts** — six named colors, each with a solid
  badge class and a matching `-box` callout class:

  | Badge class | Callout class | Meaning it usually signals |
  |---|---|---|
  | `anchor-blue` | `anchor-blue-box` | standard/common concept |
  | `anchor-green` | `anchor-green-box` | safe/best-practice, zero-downtime |
  | `anchor-orange` | `anchor-orange-box` | caution / config detail |
  | `anchor-pink` | `anchor-pink-box` | critical risk |
  | `anchor-yellow` | `anchor-yellow-box` | "the math/logic" — rules to memorize |
  | `anchor-purple` | `anchor-purple-box` | roles/personas, structural |

- **Alert boxes:** `alert-red` (danger), `alert-orange` (caution),
  `alert-blue` (info/tip), `alert-green` (confirmation).
- **Command syntax highlighting** inside `cmds` strings is done manually with
  spans — there is no highlighting library:
  - `<span class="comment"># ...</span>` — comments (dim green)
  - `<span class="highlight">cmd</span>` — the actual command / key value (blue)
  - `<span class="warn">TEXT</span>` — emphasis / danger words (orange)

  `cmds` is an HTML string injected via `innerHTML`, so wrap the parts you want
  colored in these spans. Lines starting with `#` also get auto-dimmed, but
  prefer explicit spans for consistency with existing cards.

## How to make common changes

- **Add a concept card:** find the tab in `DATA`, pick a section (or add one
  with a `cards: []` array), and append a card object following the shape and
  mnemonic pattern above. Reuse an existing card as a template.
- **Add a new section:** push `{ title: "...", cards: [...] }` (or `quiz` /
  `checklist`) onto a tab's `sections` array. Section `title` is a
  Portuguese string, usually prefixed with an emoji.
- **Add a new tab:** add a key to `DATA` with `{ label, sections }` **and** add
  the key to `TABS_ORDER` in the position you want.
- **Add a quiz question:** append to a quiz section's `questions` array; set
  `correct` to the zero-based index of the right `opts` entry.
- **Add a checklist item:** append a Portuguese string to the `checklist` array.

Keep edits inside `index.html` — there is nowhere else content can live.

## Running & previewing

There is no build. To preview:

```bash
# from the repo root
python3 -m http.server 8000
# then open http://localhost:8000/
```

Or just open `index.html` directly in a browser. Because content is data-driven
JS, a hard refresh after edits is enough — no compilation.

## Deployment

The app is a single static file served at the site root (`index.html`), which
is the standard shape for **GitHub Pages**. Treat a merge to the default branch
(`main`) as the release: whatever is on `main` is what ships. Keep `index.html`
self-contained so it works when served as a lone static file.

## Gotchas & constraints

- **No persistence.** Checklist state and quiz answers live only in memory
  (`checkedItems` and DOM classes). They survive tab switches within a session
  but are **lost on page reload** — there is no `localStorage`/`sessionStorage`.
  If you're asked to "remember progress," that means adding storage; it doesn't
  exist today.
- **Search resets on tab switch** (`setTab` clears the input). Intentional.
- **"PWA" but not offline.** The app is installable (inline manifest + icons)
  but ships **no service worker**, so it is not truly offline-capable. Adding
  offline support means adding a service worker (and that needs same-origin
  hosting, not `file://`).
- **Google Fonts requires network.** The `@import` pulls fonts from a CDN; with
  no connection it falls back to system mono/sans. Fine, but note it if asked
  about offline behavior.
- **`cmds`/content is injected as raw HTML** via `innerHTML`. Content is
  author-trusted today. If content ever becomes user-supplied, this is an XSS
  surface — sanitize before that ever happens.
- **Quiz feedback is interpolated into an inline `onclick`** with only
  `'`-escaping (`.replace(/'/g,"\\'")`). Avoid unusual quoting in `feedback`
  strings, or the handler string can break. Prefer plain sentences.
- **`fmtCode()` exists but is unused** by `render()` (cmds already carry their
  own spans). Don't rely on it; don't assume it runs.
- Keep everything inline. Do **not** split the app into separate `.css`/`.js`
  files or add a bundler/framework unless explicitly asked — the whole value
  here is a single portable file.

## Git & contribution workflow

- Default branch: **`main`**.
- Make changes on a feature branch, commit with clear messages, and push. Do
  **not** open a pull request unless explicitly asked.
- Because the project is a single file, keep commits focused (e.g. "add pfSense
  DHCP card", "fix quiz answer index") so history stays readable.
