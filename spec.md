# Visual Editor for React

---

## Table of Contents

**Main sections:**

1. [General Information](#general-information)
2. [Technology Stack](#technology-stack)
3. [Architecture](#architecture)
4. [Domain Models](#domain-models)
5. [Functional Requirements](#functional-requirements)
6. [Non-Functional Requirements](#non-functional)
7. [Known Platform Constraints](#constraints)
8. [Development Plan](#development-plan)
9. [Acceptance Criteria](#acceptance-criteria)

**Architecture ([§3](#architecture)):**

- [3.1 Project Layer](#project-layer)
- [3.2 Parser & Transformation Layer](#parser-transformation-layer)
- [3.3 Runtime Layer — Server-side Build & Preview](#runtime-layer)
- [3.4 UI Layer](#ui-layer)

**Domain Models ([§4](#domain-models)):**

- [4.1 ID Strategy and UID Lifecycle](#id-strategy)
- [4.2 Style Resolution and Write-back](#style-resolution)
- [4.3 Layout and Box Model — Domain Model](#layout-and-box-model)

**Functional Requirements ([§5](#functional-requirements)):**

- [5.1 Navigator (Left Panel)](#navigator)
- [5.2 Canvas (Center Panel)](#canvas)
- [5.3 Inspector (Right Panel)](#inspector)
- [5.4 Code Editor (Monaco Modal)](#code-editor)
- [5.5 Mock State and Overrides](#mock-state)
- [5.6 Build Lifecycle and Change Application](#build-lifecycle)
- [5.7 Feldspar Integration](#feldspar)

**Non-Functional Requirements ([§6](#non-functional)):**

- [6.1 Performance](#performance)
- [6.2 Browser Support](#browser-support)
- [6.3 Security](#security)
- [6.4 Accessibility](#accessibility)
- [6.5 Testability](#testability)
- [6.6 Out of Scope (v1)](#out-of-scope)
- [6.7 Deployment Profiles](#deployment-profiles)

---

## <span id="general-information"></span>1. General Information

**Goal.** Web-based visual editor for React applications where the code is the single source of truth.

**Target audience.** Web designers with technical background — they understand JSX and CSS, but want to accelerate layout and styling tasks.

**Supported React versions.** React 19.3+ only. No legacy support (no React 15/16/17/18 features, no class components, no legacy context API). If a loaded project declares an older React version in `package.json`, the editor shows a blocking notice and refuses to open it.

**Key integrations.**

- **Rust backend** (this document, [§2](#technology-stack) and [§3](#architecture)) — owns parsing, UID management, bundling, preview, and server-side integrations.
- **Feldspar** ([§5.7](#feldspar)) — data binding and publish.
- **Private npm registries** — resolved server-side.

---

## <span id="technology-stack"></span>2. Technology Stack

| Layer | Technology | Notes |
|---|---|---|
| UI framework | React 19.3+, TypeScript | Strict mode. |
| State | Zustand + XState | XState for build lifecycle state machine ([§5.6](#build-lifecycle)). |
| Editor UI styling | vanilla-extract | Zero-runtime. |
| Backend runtime | Rust + Axum | REST + WebSocket. Owns sessions, parsing, UID map, bundling, preview. |
| Parser / transformer | Native SWC + native SWC plugins | Server-side. ESTree-compatible AST for tooling. Native plugins inject `data-antaeus-*` at preview build time. |
| Preview bundler | Vite + Rolldown | Server-side. Full ecosystem support: path aliases, private npm, git/file deps. HMR over WebSocket. |
| Code editor | Monaco | Lazy-loaded. TSX/JSX + IntelliSense. AST-derived features via backend. |
| API client | Custom fetch + WebSocket wrapper | Talks to backend only. |
| Preview iframe | Separate origin, sandboxed | Served by backend on a dedicated per-session origin ([§3.3](#runtime-layer)). |

---

## <span id="architecture"></span>3. Architecture

### <span id="project-layer"></span>3.1 Project Layer

**Server is the source of truth.** All edits, staged changes, the UID sidecar map, and build artifacts live on the backend. The browser is a thin client.

**Import.**

- Chromium (Chrome/Edge 120+): File System Access API — directory picked, snapshot uploaded to the backend.
- All browsers: drag-and-drop ZIP — uploaded to the backend.

In both cases, the backend becomes the authoritative copy for the session.

**Export (optional).**

- Chromium: "Export to disk" writes the current snapshot back through File System Access API. Optional toggle "Auto-export on Apply".
- Firefox/Safari: "Download ZIP" only.

**Session model.** Backend assigns `sessionId`. Snapshot, UID map, staged changes, build cache, and preview origin are all keyed by `sessionId`. Session TTL and storage policy — implementation-defined, but must meet [§6.3](#security) and [§6.7](#deployment-profiles) requirements.

**Undo/Redo.** Global history stack (Command Pattern) held client-side over **staged change deltas**; each delta references a server snapshot hash. Supports Cmd+Z / Cmd+Shift+Z. Undo/Redo on staged deltas does not require server round-trips until Apply.

**Source purity.** On-disk source (and any exported source) never contains `data-antaeus-*`. All injection happens server-side, at preview build time only ([§4.1.4](#preview-only-injection)).

### <span id="parser-transformation-layer"></span>3.2 Parser & Transformation Layer

All parsing and AST work happens server-side.

**On import.** Backend parses all `.tsx/.jsx` with native SWC. Result: ESTree-compatible AST + source positions, cached per file keyed by content hash.

**Composite component discovery (on import).** Backend scans all `.tsx/.jsx` files for composite components to populate the Insert palette ([§5.1.1](#insert-palette)):

- Auto-detect: top-level exported `function` / `const` declarations whose name starts with an uppercase letter and whose body returns JSX.
- Optional `components.json` at project root for whitelist / blacklist / display-name overrides:

```json
{ "include": ["src/components/**/*.tsx"], "exclude": ["**/*.stories.tsx"], "displayNames": { "Field": "Form Field" } }
```

- Discovered components are cached per snapshot hash; re-scanned on file change.

**On edit.** Backend re-parses only modified files. AST is never mutated in place; modifications go through a formatting-preserving rewrite layer (recast-equivalent in Rust or equivalent), then re-serialize to source.

**UID injection.** A native SWC plugin injects `data-antaeus-uid` (and `data-antaeus-ve-class` where applicable) during the preview build step only, reading from the UID sidecar map ([§4.1](#id-strategy)).

**Monaco integration.** Monaco's built-in TS/JSX tokenizer handles syntax highlighting locally. Any AST-derived feature (outline, go-to-code, symbol lookup, diagnostics) queries the backend.

**Style Strategy Detection** (server-side, on import):

1. Tailwind — `tailwindcss` in deps + `className` strings on JSX elements.
2. Vanilla-extract — `@vanilla-extract/css` in deps + `.css.ts` files.
3. Inline — fallback, or explicitly `style={{...}}` props.

Mixed strategies: most frequent wins and is shown in the toolbar badge. Mixed-strategy editing is out of scope for v1.

**No static analysis of composite-component definitions for the n/a logic.** The layout/position n/a rules ([§4.3.2](#na-logic)) are determined from computed styles in the preview iframe, not from static analysis of the component's definition. This keeps the n/a logic correct for composite-component parents without requiring cross-file analysis in v1.

### <span id="runtime-layer"></span>3.3 Runtime Layer — Server-side Build & Preview

**Build service.** The Rust build service accepts a **snapshot** (map of file path → content, plus staged deltas, plus dependency tree) and produces:

- bundled preview artifacts (Vite + Rolldown);
- a preview URL on a dedicated per-session origin (e.g., `https://preview-<sessionId>.editor.app`);
- an HMR channel.

**Dependency resolution.** Server resolves `@/...` aliases from project config, private npm registries (`.npmrc` / server-side tokens), and git/file dependencies. No browser-side proxy needed.

**Artifact cache.** Snapshot content hash → artifacts. Unchanged re-Apply hits cache (instant rebuild).

**Preview iframe.**

- Served from a **separate origin** (not the parent editor origin). Sandbox attributes: `allow-scripts allow-same-origin allow-forms allow-popups allow-modals`; `allow-top-navigation` is prohibited.
- External resources (fonts, images, CDN scripts) are allowed on the preview origin, scoped by the preview CSP (admin-configurable, [§6.7](#deployment-profiles)).
- **Editor ↔ Backend:** REST for control plane; WebSocket for build status, staged-change ACK, and HMR signaling.
- **Iframe ↔ Backend:** WebSocket for HMR (server pushes module updates directly to preview).
- **Iframe ↔ Editor:** `postMessage` for click events (with `data-antaeus-uid`), intercepted `fetch` results, and runtime errors. Strict origin checks on both sides.

**Injected bootstrap script (inside the iframe):**

- Overrides `window.fetch` to return Mock State data (Mock mode) or proxy to Feldspar via the backend (Live mode).
- Intercepts clicks in Select mode (`stopPropagation`), sends `data-antaeus-uid` to the editor.
- In Play mode, clicks pass through to React handlers.

**Build isolation & safety.**

- Each build runs in an isolated sandbox (container or equivalent) with CPU / memory / wall-clock limits.
- By default, `npm install` lifecycle scripts (`preinstall`, `postinstall`, etc.) are **not executed**. This can be relaxed by the backend admin via Deployment Policy ([§6.7](#deployment-profiles)).
- Filesystem writes outside the build directory are prohibited. Path traversal protection is mandatory.
- Registry tokens and Feldspar tokens are held server-side only and never sent to the browser ([§6.3](#security)).

### <span id="ui-layer"></span>3.4 UI Layer

**Layout:** three columns (Navigator / Canvas / Inspector).

**Top toolbar:**

- Mode switch (Select / Play).
- Code Editor button.
- Mock State button.
- Event Indicators setting (Hover / Always / Off).
- Feldspar Integration button.
- Style Strategy Badge (e.g., 🎨 vanilla-extract).
- Apply Controls with status indicator ([§5.6](#build-lifecycle)): `Synced / Stale (N) / Uploading / Building / Error / Cancelled`.
- Deployment-profile warning banner when the admin has relaxed security defaults ([§6.7](#deployment-profiles)).

---

## <span id="domain-models"></span>4. Domain Models

### <span id="id-strategy"></span>4.1 ID Strategy and UID Lifecycle

UIDs are stable identifiers per React element, stored server-side, and never written to source. This is the single most important architectural decision in the editor: any positional ID scheme (`<file>:<line>:<col>`) would invalidate all IDs on the first edit, lose selection, and break Undo/Redo.

#### <span id="stable-uids"></span>4.1.1 Stable UIDs (server-side).

- On the first parse of a file, every React element receives `uid-<nanoid>`.
- Stored in a **server-side sidecar map**: `Map<uid, ASTPath>` per session, per file.
- The browser never holds the UID map. The client requests UID → AST info from the backend.

#### <span id="rematching"></span>4.1.2 Re-matching on reparse (server-side).

When a file is re-parsed (after Apply, after undo), new nodes are matched to existing UIDs by a heuristic, in priority order:

1. Exact `key` prop match (if both old and new have one).
2. JSX tag name + position-in-parent + text-content hash.
3. JSX tag name + position-in-parent (fallback).

If no match is found for an old UID, the old UID is marked `orphan`.

#### <span id="orphan-handling"></span>4.1.3 Orphan handling.

- If the currently selected React element becomes orphan on reparse, the selection resets to the nearest surviving JSX ancestor. This is the only acceptable v1 policy.
- Orphaned UIDs are retained for one reparse cycle (to allow undo recovery), then garbage-collected.

#### <span id="preview-only-injection"></span>4.1.4 Preview-only injection.

- `data-antaeus-uid` and `data-antaeus-ve-class` are injected **only** in the preview build, by the native SWC plugin, reading from the server-side sidecar map.
- Source files on disk and exported code contain no `data-antaeus-*`.

#### <span id="client-server-contract"></span>4.1.5 Client-server contract.

- The client sends `{ sessionId, uid }` → backend returns `{ astPath, source, location, jsxParent, sidecarMetadata }`.
- The client never sends AST back; only `uid` + edit intent.

### <span id="style-resolution"></span>4.2 Style Resolution and Write-back

#### <span id="read-path"></span>4.2.1 Read path.

- The Inspector displays **computed styles from the iframe** (via `getComputedStyle`) for the selected React element's **rendered root** (the topmost DOM element that element produced).
- The same computed-style source is authoritative for the n/a logic ([§4.3.2](#na-logic)), for Layout System sub-controls ([§4.3.1](#display-matrix)), and for the Parent context strip ([§4.3.5](#parent-context-strip)). Conditions such as "this element has `display: inline`" or "DOM parent display ∉ {`flex`, `inline-flex`, `grid`, `inline-grid`}" are evaluated against the actual rendered DOM — the selected React element's rendered root and its DOM parent — not against static AST.
- Sidecar metadata (e.g., "this padding came from `p-4`") is computed server-side from source and returned alongside the UID lookup response.

#### <span id="write-back"></span>4.2.2 Write-back per strategy.

- **Tailwind:** the Inspector adds or replaces Tailwind utility classes on the `className` string. When an existing class conflicts (e.g., user sets `padding: 16px` on an element that already has `px-2`), conflict resolution is: remove the conflicting utility, add the new one. Arbitrary values use bracket notation (`p-[16px]`).
- **Inline:** the Inspector modifies the `style={{...}}` object.
- **Vanilla-extract:** the Inspector applies ephemeral inline styles for instant visual feedback. On Apply, the backend locates the corresponding `.css.ts` file (using `data-antaeus-ve-class` injected in preview) and mutates the `style()` call's object literal via AST. `createTheme`, `style([...])`, and `recipe` are read-only in v1, with a "Go to code" button.

#### <span id="granularity"></span>4.2.3 Granularity of changes.

- One Inspector input change = one staged change.
- A slider drag (pointerdown → pointerup) = one staged change, not one per input event.
- Undo/Redo operates on staged changes, not on individual keystrokes.

#### <span id="selection-on-composite"></span>4.2.4 Selection on composite components.

- If the selected React element is a composite component (`<Field />`), the Inspector edits the **usage site** (the `className` / `style` on the `<Field />` tag), not the component definition.
- To edit the definition, the user must double-click the node in the Navigator to drill down to the component's file ([§5.1](#navigator)).

### <span id="layout-and-box-model"></span>4.3 Layout and Box Model — Domain Model

All layout sections live in the **Layouts** tab (see [§5.3](#inspector) and the normative appendix).

#### <span id="display-matrix"></span>4.3.1 Display matrix.

`display` is modeled as outer + inner:

- Outer: `block` | `inline`.
- Inner: `flow` | `flow-root` | `flex` | `grid`.

The Layout System section exposes this as a **2×4 matrix plus an Extras collapsible group**:

<pre><code>┌──────────┬──────────────┬───────────────┐
│          │ block-level  │ inline-level  │
├──────────┼──────────────┼───────────────┤
│ Flow     │ block        │ inline        │
├──────────┼──────────────┼───────────────┤
│ Root     │ flow-root    │ inline-block  │
├──────────┼──────────────┼───────────────┤
│ Flex     │ flex         │ inline-flex   │
├──────────┼──────────────┼───────────────┤
│ Grid     │ grid         │ inline-grid   │
└──────────┴──────────────┴───────────────┘</code></pre>

**Extras** collapsible section (below the matrix):

- `contents`
- `list-item`
- `none`
- `table`
- `table-cell`

**Visibility.** The Layout System section is shown for **any selected React element** — host components, self-closing composite components (`<Field />`), and composite components with children. No gate based on AST children or container roles.

**Source of truth for display values.** The matrix selection and all sub-controls read the element's **computed `display` via `getComputedStyle` from the preview iframe** ([§4.2.1](#read-path)), not from static AST analysis. The matrix reflects what is actually rendered.

**Composite-component banner.** When the selected React element is a composite component, the Layout System section shows a banner above the matrix:

> Layout System applies to `className` / `style` on the `<Field />` usage site. The effect depends on whether `<Field />` forwards these props to its root element. [Open definition →](#navigator)

The **Open definition →** button performs the same drill-down as double-click in the Navigator ([§5.1](#navigator)).

**Flex sub-block** (shown when display is `flex` or `inline-flex`):

- `flex-direction`
- `flex-wrap`
- `justify-content`
- `align-items`
- `align-content` — **always visible**; when `flex-wrap: nowrap`, shown disabled with an n/a badge ([§4.3.2](#na-logic)).

**Grid sub-block** (shown when display is `grid` or `inline-grid`):

- `grid-template-columns`
- `grid-template-rows`
- `grid-auto-rows`
- `grid-auto-columns`
- `grid-template-areas` (collapsible textarea)
- `grid-auto-flow`
- `justify-items`
- `align-items`
- `justify-content`
- `align-content`

**Always visible** (outside the flex/grid sub-blocks):

- `row-gap`, `column-gap` numeric inputs. Shown disabled with an n/a badge when computed `display` ∉ {`flex`, `inline-flex`, `grid`, `inline-grid`}.
- `overflow`, `overflow-x`, `overflow-y`. Shown disabled with an n/a badge when computed `display: inline` on a non-replaced element.
- `float` / `clear` row (both selects). Disabled with an n/a badge when the DOM parent's computed display is `flex`/`inline-flex`/`grid`/`inline-grid`; clicking the badge opens the n/a modal.

**Hiding policy.** Whole sub-blocks tied to a display model (Flex sub-block, Grid sub-block) are mode-switched (hidden when not applicable). Individual controls inside a visible sub-block are always shown and use n/a badges when ignored by the browser.

#### <span id="na-logic"></span>4.3.2 n/a logic.

Every layout property that can be ignored by the browser is shown disabled with an **n/a badge**. Clicking the badge opens a **n/a explanation modal** that shows the chain: the element, its triggering ancestor (or the element itself), and the rule.

**Source of truth for n/a rules.** All conditions below refer to **computed styles from the preview iframe** (`getComputedStyle` of the selected React element's rendered root and its DOM parent), not to static AST analysis. This makes the rules work uniformly for host components and composite components, including when a composite component's rendered root is not obvious from its JSX usage site.

- "This element has `display: …`" means: the computed `display` of the selected React element's rendered root.
- "DOM parent display" means: the computed `display` of the actual DOM parent of that rendered root.
- No static analysis of the component's definition is required for the n/a logic ([§3.2](#parser-transformation-layer)).

**Modal content (required chain):**

> element `<Field />` (rendered as `<div>`, display: `inline`) → DOM parent `<section>` (display: `flex`) → rule: `width` is ignored because element has `display: inline`.

The modal identifies which ancestor (or the element itself) triggers the rule and suggests the fix (which parent display or element display to change). Dismissible via Esc.

**Required n/a rules:**

| Property | Ignored when |
|---|---|
| `flex-grow`, `flex-shrink`, `flex-basis` | DOM parent display ∉ {`flex`, `inline-flex`} |
| `align-self` | DOM parent display ∉ {`flex`, `inline-flex`, `grid`, `inline-grid`} |
| `align-content` (flex sub-block) | `flex-wrap: nowrap` |
| `justify-self`, `grid-column`, `grid-row` | DOM parent display ∉ {`grid`, `inline-grid`} |
| `order` | DOM parent display ∉ {`flex`, `inline-flex`, `grid`, `inline-grid`} |
| `row-gap`, `column-gap` | DOM parent display ∉ {`flex`, `inline-flex`, `grid`, `inline-grid`} |
| `top`, `right`, `bottom`, `left` | this element has `position: static` |
| `z-index` | `position: static` **and** DOM parent display ∉ {`flex`, `inline-flex`, `grid`, `inline-grid`} |
| `float`, `clear` | DOM parent display ∈ {`flex`, `inline-flex`, `grid`, `inline-grid`} |
| `vertical-align` | this element is not inline-level **or** DOM parent display ∈ {`flex`, `inline-flex`, `grid`, `inline-grid`} |
| `overflow`, `overflow-x`, `overflow-y` | this element has `display: inline` (non-replaced) |
| `width`, `height` | this element has `display: inline` (non-replaced) |
| `min-width`, `min-height`, `max-width`, `max-height` | this element has `display: inline` (non-replaced) |
| `margin-top`, `margin-bottom` | this element has `display: inline` (non-replaced) |
| `padding-top`, `padding-bottom` | this element has `display: inline` (non-replaced) — visible but layout-neutral |
| `aspect-ratio` | this element has `display: inline` (non-replaced) |
| `box-sizing` | this element has `display: inline` (non-replaced) |

#### <span id="box-model"></span>4.3.3 Box Model (Layouts tab).

- Open by default.
- If the element's computed `display` is `inline` (non-replaced), a warning note is shown above the diagram: width, height, and vertical padding/margin are ignored (matching the n/a rules in [§4.3.2](#na-logic)).

**Nested box-model diagram:**

- **Margin layer** with per-side numeric inputs (top/right/bottom/left).
- **Border layer** with per-side numeric inputs (top/right/bottom/left).
- **Padding layer** with per-side numeric inputs (top/right/bottom/left).
- **Center content area** containing `maxWidth / width / minWidth` and `maxHeight / height / minHeight`.

**Shorthand indicator.** Inputs derived from a shorthand class (e.g., `p-4`, `mt-3`) or CSS shorthand show a small lock icon. Editing the input overrides the shorthand.

**Layer legend.** Below the diagram, a legend toggles which layer's generated CSS is displayed: ● margin, ● border, ● padding.

**CSS block.** Displays the generated CSS for the selected layer, with provenance notes such as `/* from p-4 */`.

**Additional controls:**

- `aspect` → `aspect-ratio`.
- `sizing` → `box-sizing` (`border-box` / `content-box`).

#### <span id="border-geometry"></span>4.3.4 Border geometry vs border styling.

The **Border layer** in the Box Model diagram ([§4.3.3](#box-model)) edits only the **geometry** (per-side width numeric inputs), because border width affects the box model.

The **visual border editor** — per-edge T/R/B/L toggles, 120×120 preview square with `Aa`, four corner "bite" inputs (`borderTopLeftRadius`, `borderTopRightRadius`, `borderBottomRightRadius`, `borderBottomLeftRadius`), and the selected edge's width/style/color controls — lives in the **Styles tab → Border section** (see [§5.3](#inspector) and the appendix). Toggling a specific edge does not collapse the section; UI state persists through re-renders.

#### <span id="parent-context-strip"></span>4.3.5 Parent context strip.

Before "Layout as a Child", if the React element has a JSX parent, a non-section context strip is shown:

> **Parent:** `<JSX parent's tag or component name>` · `display: <computed display of the JSX parent's rendered root>`

The `display` value is read from the actual DOM in the iframe ([§4.2.1](#read-path)). This context makes the n/a rules ([§4.3.2](#na-logic)) comprehensible.

#### <span id="layout-as-a-child"></span>4.3.6 Layout as a Child.

Shown for React elements with a JSX parent. Collapsed by default. Rows:

- **Order** — applies to flex/grid children.
- **Grow, Shrink, Basis** — apply to flex children.
- **Align** (`align-self`) — applies to flex/grid children.
- **Justify** (`justify-self`) — applies to grid children.
- **Grid col** (`grid-column`) — applies to grid children.
- **Grid row** (`grid-row`) — applies to grid children.
- **V-align** (`vertical-align`) — applies to inline-level non-flex/grid children.

The "applies to …" conditions refer to the **computed display of the DOM parent** in the iframe (same source of truth as [§4.3.2](#na-logic)). This makes the rules behave correctly when the parent is a composite component whose rendered root has `display: flex`/`grid`/etc., regardless of the JSX tag name.

Inapplicable controls are disabled with an n/a badge ([§4.3.2](#na-logic)); clicking the badge opens the n/a modal.

#### <span id="position"></span>4.3.7 Position.

- Collapsed by default.
- Position segmented buttons: `Static`, `Relative`, `Absolute`, `Fixed`, `Sticky`.
- Inset grid: T/R/B/L inputs for `top` / `right` / `bottom` / `left`. Disabled with an n/a badge when the element's computed `position` is `static`.
- `z-index` input. Disabled with an n/a badge when the element is neither non-static positioned nor a flex/grid child (per [§4.3.2](#na-logic)).

---

## <span id="functional-requirements"></span>5. Functional Requirements

### <span id="navigator"></span>5.1 Navigator (Left Panel)

The Navigator header contains:

- **Tabs:** **Elements** (default) and **Computed values**.
- **Insert button:**  `+` icon, opens the Insert palette popover ([§5.1.1](#insert-palette)).

#### <span id="insert-palette"></span>5.1.1 Insert palette popover.

Opened by the Insert button. **Draggable by its header**; has a **close (×) button** in the header. Position and size persist within the session.

**Tab 1 — HTML.** Host components grouped into categories:

- **Layout:** `div`, `section`, `article`, `header`, `footer`, `nav`, `main`, `aside`.
- **Text:** `h1`–`h6`, `p`, `span`, `strong`, `em`, `code`, `pre`, `blockquote`.
- **Lists:** `ul`, `ol`, `li`, `dl`, `dt`, `dd`.
- **Forms:** `form`, `label`, `input`, `textarea`, `select`, `button`.
- **Media:** `img`, `video`, `audio`, `svg`, `canvas`.
- **Tables:** `table`, `thead`, `tbody`, `tr`, `td`, `th`.
- **Other:** `a`, `hr`, `br`.

**Tab 2 — Components.** Composite components discovered by the backend ([§3.2](#parser-transformation-layer)), with optional `components.json` override.

**Search.** Required in both tabs; filters by name.

**Deferred (out of scope for v1):** component miniatures, "Frequently used" category, component descriptions/API hints.

**Drag-to-insert.**

- Source: any item in the popover.
- **Navigator tree target:** drop zones **before** / **after** / **inside** the hovered tree node. Visual drop indicator (line or highlight).
- **Canvas target:** drop zones **before** / **after** / **inside** the hovered rendered DOM element. Target React element identified by `data-antaeus-uid`. Visual drop indicator on the canvas.
- Drop outside a valid zone is ignored.

**Insertion semantics.**

- HTML tag → JSX element with empty children.
- Composite component → `<Field />` self-closing with no props. TS errors for missing required props are surfaced via Monaco, not blocked at insert time.
- Drop **inside** a composite component (e.g., `<Field>…</Field>`) inserts the dropped element as children of the JSX element. Allowed by default.
- One insertion = one staged change (Undo/Redo works).

**Validation.** v1 does not block insertions that violate HTML content model; a warning badge may be added later.

#### <span id="navigator-tabs"></span>5.1.2 Navigator tabs.

**Elements tab.** The main JSX tree.

- **Tree generation:** built from the server-side AST.
- **Drill-down:** double-clicking a nested composite component (`<Field />`) switches the editor context to that component's file. Both Navigator tabs switch scope to the new file.
- **Node types:** host components (`div`, `span`, `h3`, …) and composite components (`Field`, `UserCard`, …).

**Badges** (each with distinct color):

- `&&` (logical AND conditional) — amber.
- `?:` (ternary conditional) — cyan.
- `ret` (early return, e.g., `if (!user) return null`) — rose.
- `ƒ` (event handler, e.g., `onClick`) — blue.
- `S` (`useState` in the component) — violet.

Badges are **indicators only**. Clicking a badge opens the Inspector's **Logic** tab ([§5.3](#inspector)) without changing the canvas selection.

**Computed values tab.** Flat list of derived state — any non-`useState` expression used in render, e.g. `const activeModer = isModer && isWithinWorkingHours(now)`. One node per derived expression.

- Selecting a computed value: **no canvas highlight**; focus moves to the Inspector's **Logic** tab.
- Empty state when no derived expressions exist.

**Selection synchronization (bidirectional, click-only).**

- Selection is **single across tabs**: selecting in Elements clears selection in Computed values and vice versa.
- Click on a Canvas element in Select mode → the corresponding node is highlighted in the Navigator (Elements tab) and the Inspector opens for it.
- Click on a Navigator node (either tab) → the marching-ants overlay appears on the Canvas for that React element (if it has a rendered DOM node) and the Inspector opens for it.
- **Hover:** no cross-panel highlight. Only click drives synchronization.
- **Composite components (single-click):** selects the **usage site** in the JSX parent (does not drill down). Double-click drills down.
- **Drill-down / back:** the editor maintains a drill-down stack. Going **back** restores the previous file context and the previously selected node in the active tab, if that node still exists. If it has become an orphan, fall back to the nearest surviving JSX ancestor per [§4.1.3](#orphan-handling).

### <span id="canvas"></span>5.2 Canvas (Center Panel)

- **Rendering:** server-hosted preview iframe ([§3.3](#runtime-layer)).
- **Selection:** blue border with an animated "marching ants" dashed outline.
- **Conditional rendering visualization.** When "Show Conditional" is toggled, inactive branches are covered with a semi-transparent diagonal stripe pattern (`repeating-linear-gradient`). Active branches remain fully visible.
- **Play mode:** disables selection; real `onClick` handlers fire.
- **Event indicators:** small `ƒ` badges shown based on the user's setting (Hover / Always / Off).

### <span id="inspector"></span>5.3 Inspector (Right Panel)

**Common header (all tabs):** icon of the selected React element, name of its JSX tag (host component name or composite component name), type badge.

**Tabs, in order:**

1. **📐 Layouts** — Box Model, Layout System, Position, Parent context strip, Layout as a Child. All n/a rules from [§4.3.2](#na-logic) apply. Layout System is shown for any React element ([§4.3.1](#display-matrix)), with the composite-component banner where applicable.
2. **T — Contents** — `JSX content` (`textTemplate` with `{variable}` tokens highlighted, "Go to code" button) and **Typography** (editable): `font-size`, `font-weight`, `color` (with swatch), `line-height`, `text-align`. If the node has neither content nor typography, show the placeholder state.
3. **🎨 Styles** — Container (opacity, radius), Background, Border, Shadow. Border provides the visual editor described in [§4.3.4](#border-geometry).
4. **✨ Effects and animations** — placeholder in v1 ("Effects and animations panel — coming soon").
5. **⚡ Logic** — cards: Early return, Conditional (`&&` / `?:` with true/false expressions), `onClick` handler, State source (state key, current value as JSON, derived badge for computed state). Each card has a "Go to code →" button. Placeholder if no logic is attached.
6. **🔗 Data binding** — Feldspar integration ([§5.7](#feldspar)). This tab is **not** a placeholder; Feldspar binding UI lives here.

**Section behavior.** Sections are collapsible. Open/closed state is remembered **per node within the session**, keyed by UID.

### <span id="code-editor"></span>5.4 Code Editor (Monaco Modal)

- **Manual save.** Code changes are buffered as staged deltas.
- **Apply Changes** (or Cmd+S) triggers server re-parse → rebuild → iframe refresh.
- **Go to code.** The server returns line/column for the target UID; Monaco scrolls to and highlights the relevant line.

### <span id="mock-state"></span>5.5 Mock State and Overrides

- **Mock State modal.** Edit data using a JSON textarea or key-value inputs.
- **State override (Inspector).** For `useState` variables, designers can override values via a JSON input or a dropdown populated from the current Mock State.
- **Injection.** Mock data is injected into the iframe via the bootstrap script ([§3.3](#runtime-layer)), not by re-bundling.

### <span id="build-lifecycle"></span>5.6 Build Lifecycle and Change Application

**State machine (XState):**

<pre><code>Idle → Staged(n) → Uploading → Building → 
  ├─ Success   → Synced
  ├─ Cancelled → Stale(n)   (queued edits preserved)
  └─ Failure   → Error       (iframe keeps last successful build)</code></pre>

**Toolbar indicators:**

| State | Indicator | Behavior |
|---|---|---|
| Synced | ● Green/Gray | Preview matches code. |
| Stale (N) | ● Amber | N staged changes pending. |
| Uploading | ⇡ Blue | Snapshot sync to server in progress. |
| Building | ⟳ Blue + spinner | Server compilation in progress. |
| Error | ▲ Red | Compilation failed; last successful build retained in iframe. |
| Cancelled | ⨯ Gray | Build cancelled by user or new edits; queued edits preserved. |

**Manual mode (default).** Changes from Inspector or Monaco are staged. The **Apply Changes** button becomes active. Clicking Apply triggers `Uploading → Building → Synced/Error`.

**Auto-apply mode (opt-in).** Debounce 800 ms before automatically triggering the build. If a build is in progress when new changes arrive, the current build is **cancelled** and the new changes are queued (one level deep; older queued changes are merged).

**Artifact cache.** Rebuilding an unchanged snapshot hits the server artifact cache; the transition `Staged → Synced` completes without a network build.

**Editing lock.** During `Uploading` and `Building`, all Inspector and Monaco inputs are disabled by default. An optional setting **"Queue edits during build"** keeps inputs active and stages changes into the queue. Off by default.

**Error recovery.** On build failure, the iframe retains the last successful build (does not crash, does not blank out). The Monaco editor and Inspector remain interactive; the user can fix the error and re-apply.

### <span id="feldspar"></span>5.7 Feldspar Integration

- Implemented inside **Inspector → Data binding** tab ([§5.3](#inspector)).
- **Required capabilities:** connection modal (URL + API token); schema retrieval (list of tables + fields); field-to-JSX text binding; publish (send bundled ZIP to deployment endpoint).
- **Research required before implementation.** The implementing LLM must research the Feldspar platform and its REST API contract before designing the integration layer. Do not hardcode API endpoints or response shapes in the TRD.
- **Token handling.** Tokens are held server-side ([§6.3](#security)). Client talks to the backend proxy, not directly to Feldspar, subject to research outcome.

---

## <span id="non-functional"></span>6. Non-Functional Requirements

### <span id="performance"></span>6.1 Performance

The main thread must never block on parsing: all parsing is server-side; the client awaits responses.

### <span id="browser-support"></span>6.2 Browser Support

- **Full support:** Chrome/Edge 120+ (File System Access API, all features).
- **ZIP-import + ZIP-export only:** Firefox, Safari (no live write-back to disk).
- **No support:** IE, legacy Edge.

### <span id="security"></span>6.3 Security

**Hard invariants** (never relaxable, regardless of Deployment Policy):

- The preview iframe is served from a **separate origin** from the editor. `allow-top-navigation` is prohibited.
- Feldspar tokens and registry credentials are held server-side only; the browser never receives them.
- Path traversal protection on every write path.
- Strict origin checks on `postMessage` between editor and preview.
- Sandbox attributes on the preview iframe are not removed.

**Defaults and implementation requirements** (admin-relaxable via [§6.7](#deployment-profiles)):

- Strict CSP on the editor origin.
- Preview origin allows external resources (fonts, images, CDN) scoped by the preview CSP.
- Build runs in an isolated container/VM with CPU / memory / wall-clock limits.
- `npm` lifecycle scripts are not executed by default.
- Session TTL and at-rest encryption for snapshot, AST, UID map, and artifacts.
- Consent on import (user is informed that source is uploaded to the backend).

### <span id="accessibility"></span>6.4 Accessibility

- All interactive elements keyboard-navigable.
- ARIA labels on icon buttons (including the Insert button in the Navigator header and the close button in the Insert palette).
- Color contrast meets WCAG AA.
- The n/a modal must be dismissible via Esc.
- The Insert palette must be operable via keyboard: open, switch tabs, search, select, and insert without a mouse.

### <span id="testability"></span>6.5 Testability

- **UID re-matching heuristic:** unit tests in Rust covering rename, reorder, wrap, delete, undo.
- **Build state machine:** state-transition tests including `Cancelled` and artifact-cache paths.
- **n/a logic:** snapshot tests for each rule in [§4.3.2](#na-logic), plus a snapshot of the n/a modal chain for each rule. Coverage must include: host-component parent vs composite-component parent with the same computed `display`; selected element being a composite component whose rendered root has `display: inline`; `align-content` in flex sub-block with `flex-wrap: nowrap` (n/a) and with `wrap` (enabled); `row-gap` / `column-gap` with display ∈ {flex, grid} (enabled) and display: block (n/a).
- **Selection synchronization:** integration tests covering Canvas→Navigator, Navigator→Canvas, drill-down, back-restore, drill-down from the Layout System banner, and selection propagation between the Elements and Computed values tabs.
- **Insert palette:** tests for component discovery (with and without `components.json`), drag-to-insert into Navigator (before/after/inside) and Canvas (before/after/inside), and undo of an insertion.
- **Layout System visibility:** any React element — including self-closing composite components — shows the Layout System section (with banner where applicable).

### <span id="out-of-scope"></span>6.6 Out of Scope (v1)

- Collaborative editing.
- Custom user plugins.
- Live browser-to-disk write on Firefox/Safari.
- Static analysis of composite-component prop forwarding (forwarding correctness is surfaced via the banner, not enforced).

### <span id="deployment-profiles"></span>6.7 Deployment Profiles

**Purpose.** The backend can be deployed in different trust environments (public SaaS, internal, self-hosted, air-gapped). Admin-configurable policy allows strict defaults to be relaxed where appropriate, while hard invariants ([§6.3](#security)) always remain in effect.

**Configuration source.** Environment variables or a backend config file. Admin UI is out of scope for v1.

**Settings:**

| Key | Default | What it controls |
|---|---|---|
| `BUILD_ALLOW_LIFECYCLE_SCRIPTS` | `false` | `preinstall`, `postinstall`, `prepare`, etc. |
| `BUILD_ALLOW_NETWORK` | `false` | Network inside the build sandbox (git deps, remote resources). |
| `BUILD_CPU_LIMIT` / `BUILD_MEMORY_LIMIT` / `BUILD_WALL_CLOCK_LIMIT` | strict | Resource limits. |
| `EDITOR_CSP` | strict | CSP on the editor origin. |
| `PREVIEW_CSP` | strict, allowing external fonts/images/CDN | CSP on the preview origin. |
| `PREVIEW_ALLOW_EXTERNAL_RESOURCES` | `true` | External resources in preview. |
| `EDITOR_ALLOWED_ORIGINS` | own origin | Origins allowed for iframe `postMessage`. |
| `SESSION_TTL_SECONDS` | e.g. 3600 | Session TTL. |
| `REQUIRE_IMPORT_CONSENT` | `true` | Consent prompt on import. |
| `SESSION_AT_REST_ENCRYPTION` | `true` | Encryption of snapshot, AST, UID map at rest. |

**Hard invariants.** The list in [§6.3](#security) cannot be overridden by any setting.

**Editor UX.** When the admin has relaxed a security-relevant default (e.g., `BUILD_ALLOW_LIFECYCLE_SCRIPTS=true`), the editor toolbar shows a **warning banner**: "Admin has enabled lifecycle scripts in build sandbox — projects may run arbitrary code during build." Designers must know which environment they are working in.

**Audit.** Changes to security-relevant settings are logged (file or stdout). UI for viewing the audit log is out of scope for v1.

---

## <span id="constraints"></span>7. Known Platform Constraints

| Constraint | Impact | Mitigation |
|---|---|---|
| Server build latency (network round-trip) | Apply slower than local | Artifact cache by snapshot hash; debounce; optimistic UI. |
| Build sandbox default disallows lifecycle scripts | Some packages require `postinstall` | Refuse projects depending on `postinstall`-required packages at import with an explicit message; admin can relax via `BUILD_ALLOW_LIFECYCLE_SCRIPTS`. |
| Separate preview origin | Cross-origin `postMessage` + CSP coordination | Strict origin checks; documented CSP for preview origin. |
| File System Access API: Chromium only | No auto-write-back on Firefox/Safari | ZIP download; auto-export only on Chromium. |
| Server-side source storage | Privacy / security exposure | Session TTL, at-rest encryption, consent on import, token isolation ([§6.3](#security)). |
| vanilla-extract: `style()` AST-editable; `createTheme` / `style([...])` not | Read-only for complex compositions | "Go to code" for unsupported cases. |
| Composite component with Fragment root | No single DOM root to overlay / read `display` from | v1: overlay and n/a use the first rendered DOM root. Documented limitation. |
| Composite component not forwarding `className` / `style` | Layout edits on the usage site have no visible effect | Banner in Layout System ([§4.3.1](#display-matrix)) with drill-down; user is informed, not silently surprised. |
| Composite component rendering `null` (early return / conditional off) | No DOM root in the iframe | Selection possible from the Navigator; no canvas overlay; Inspector opens. Edits still apply to the usage site. |
| Auto-discovery of composite components | False positives (helpers returning JSX), missing components (wrapped in `memo`/`forwardRef`) | `components.json` override for both directions; UI shows a "not found?" hint. |

---

## <span id="development-plan"></span>8. Development Plan

1. **Rust Backend: foundations.** Session API, snapshot import (ZIP + FS-picker), REST + WebSocket skeleton, source storage, consent flow, Deployment Policy loader.
2. **Rust Backend: parsing & UID.** Native SWC integration, per-file AST cache, UID sidecar map, re-matching heuristics, orphan handling, composite component discovery.
3. **Rust Backend: build service.** Vite + Rolldown integration, artifact cache, dependency resolution (aliases, private registries), preview origin, HMR WebSocket, build isolation, lifecycle-script policy.
4. **Client core.** Session client, staged changes, undo/redo, build lifecycle UI ([§5.6](#build-lifecycle)), Apply / Auto-apply, editing lock, Deployment-profile warning banner.
5. **Navigator & Canvas.** Two Navigator tabs (Elements / Computed values), tree from server AST, badges, bidirectional click selection sync ([§5.1](#navigator)), drill-down stack with back-restore, marching-ants, Select/Play modes.
6. **Insert palette.** Navigator header button, draggable popover, HTML / Components tabs, search, drag-to-insert into Navigator and Canvas, drop-zone visuals, undo.
7. **Inspector.** Tabs per appendix, Layout System (2×4 matrix + Extras) driven by **computed styles from iframe**, composite-component banner + drill-down from banner, Box Model (nested diagram + legend + CSS block), n/a logic + chain modal, Parent context strip, Layout as a Child (computed-style-driven), Position, Tailwind + Inline write-back, Typography (editable), Logic tab.
8. **Vanilla-extract.** Detection, `.css.ts` AST editing (`style({...})` only), ephemeral preview, "Go to code" for read-only compositions.
9. **Mock State.** Modal UI, runtime injection via bootstrap.
10. **Feldspar.** Research → connection, schema fetch, field binding inside Data binding tab.
11. **Monaco.** Integration, go-to-code via backend, staged deltas.
12. **Polish.** Conditional stripes, event badges, keyboard shortcuts, cross-origin `postMessage` hardening, session TTL policy, accessibility pass (including Insert palette keyboard operation).

---

## <span id="acceptance-criteria"></span>9. Acceptance Criteria

1. **Project load.** A project is imported via ZIP (all browsers) or FS Access (Chromium). The server assigns a session. Styling strategy is detected and shown in the toolbar badge. React 19.3+ is enforced; older projects are rejected with a clear message.
2. **Source purity.** After any Apply or export, source files contain no `data-antaeus-*` attributes.
3. **Server preview.** The preview iframe loads from a separate origin; HMR updates apply without full reload.
4. **Path aliases.** A project using `@/...` imports previews successfully.
5. **Private npm.** A project depending on a private-registry package builds successfully with server-side token config.
6. **Select mode.** Clicking an element in the iframe highlights it in the Navigator and opens the Inspector; handlers don't fire; the marching-ants overlay appears.
7. **Navigator → Canvas sync.** Clicking a node in the Elements tab of the Navigator highlights it on the Canvas and opens the Inspector.
8. **Hover does not synchronize.** Hovering a Navigator node does not highlight on Canvas, and vice versa.
9. **Play mode.** Clicking elements executes real handlers.
10. **Selection stability.** After 20 edits, selection and Undo/Redo continue to work; no orphan without explicit ancestor fallback.
11. **UID re-matching.** Renaming a component, wrapping an element, or reordering children preserves UIDs for unchanged nodes.
12. **Drill-down / back.** Double-click `<Field />` drills in; **back** restores the previous file and the prior selection (or nearest surviving JSX ancestor if orphan). Both Navigator tabs switch scope accordingly.
13. **Composite component selection.** Single-click on `<Field />` in the Navigator selects the usage site in the JSX parent (no drill-down).
14. **Badge click.** Clicking `&&`/`?:`/`ret`/`ƒ`/`S` badge in the Navigator opens the Logic tab without changing canvas selection.
15. **Computed values tab.** Derived state appears in the **Computed values** Navigator tab as a flat list; selecting one focuses the Logic tab, with no canvas highlight. Selection is single across the Elements and Computed values tabs.
16. **Tailwind write-back.** Padding slider updates the iframe instantly (ephemeral) and writes the correct utilities on Apply, removing conflicts.
17. **Vanilla-extract write-back.** Editing a simple `style({...})` updates the AST; `createTheme` / `style([...])` are read-only with "Go to code".
18. **Manual Apply.** Monaco edit → `Stale`. Apply → `Uploading` → `Building` → `Synced`. During Uploading/Building, inputs are disabled.
19. **Auto-apply + cancellation.** With auto-apply on, a new edit during `Building` cancels the build; queue merges; new build starts.
20. **Artifact cache.** Re-Apply with no changes reaches `Synced` within 200 ms without a cold rebuild.
21. **Error handling.** Syntax error in Monaco → `Error` status; the iframe retains the last successful build.
22. **Conditional visualization.** Toggling "Show Conditional" applies the diagonal stripe overlay to inactive branches (`&&` and `?:`).
23. **Mock State.** Updating a Mock State value updates the preview without re-bundling.
24. **Feldspar binding.** Connecting to a mock Feldspar instance allows selecting a table field and binding it to a text node, inside the Data binding tab.
25. **Undo/Redo.** Cmd+Z reverts Inspector, Monaco, and Insert palette changes; the UID map is restored server-side alongside.
26. **n/a honesty (host component).** Each rule in [§4.3.2](#na-logic) shows a disabled control + n/a badge; clicking opens a modal with the chain (element → DOM parent → rule) and current display/position.
27. **n/a via computed styles (composite-component parent).** For an element whose DOM parent is rendered by a composite component (e.g., `<Card>` that renders a `<div style={{ display: 'flex' }}>`), the flex-child rules (`grow`, `shrink`, `basis`, `align-self`, `order`) are enabled correctly — determined from the actual DOM parent's computed `display`, not from the JSX tag name.
28. **n/a consistency.** `align-content` in the flex sub-block is always visible; when `flex-wrap: nowrap`, it is disabled with an n/a badge. `row-gap`/`column-gap`, `overflow` family, `aspect-ratio`, `box-sizing`, `min/max-width/height` follow their n/a rules in [§4.3.2](#na-logic).
29. **Display matrix visibility.** The Layout System section shows the 2×4 matrix plus the Extras group (`contents`, `list-item`, `none`, `table`, `table-cell`) for any selected React element, including self-closing composite components.
30. **Composite-component banner.** On a composite component, the Layout System section shows a banner about `className`/`style` forwarding with an "Open definition →" button that drills down to the component file.
31. **Box Model.** The nested diagram (margin / border / padding / content) renders per-side numeric inputs; the legend toggles the displayed CSS layer; `aspect` and `sizing` controls are present and follow their n/a rules.
32. **Insert palette.** Navigator header has an icon-only Insert button that opens a draggable popover with close (×) button. Both tabs (HTML, Components) have working search. Items can be dragged into the Navigator (before/after/inside) and onto the Canvas (before/after/inside). Drop indicator is visible. One insertion = one undoable staged change.
33. **Component discovery.** Composite components in the project appear in the Insert palette's Components tab. `components.json` overrides (include/exclude/displayNames) are respected.
34. **Security — hard invariants.** Preview iframe origin ≠ editor origin; registry and Feldspar tokens never reach the browser; path traversal blocked; lifecycle scripts not executed under default policy.
35. **Security — Deployment Policy.** With `BUILD_ALLOW_LIFECYCLE_SCRIPTS=false` (default), lifecycle scripts are not executed. With `true`, they execute and the editor shows a warning banner. Hard invariants from [§6.3](#security) remain in effect regardless.
36. **Session TTL.** After session expiry, snapshot, AST, UID map, and artifacts are purged server-side.
