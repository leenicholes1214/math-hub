# AGENTS.md

Guidelines for AI coding agents working on **math-hub** (`leenicholes1214/math-hub`) — the bilingual HKDSE Interactive Geometry & 3D Mathematics Learning Hub for **CCC Kwei Wah Shan College (中華基督教會桂華山中學)**.

---

## 1. Identity, Context & Communication Rules

- **School & Curriculum:** Secondary school Mathematics at **CCC Kwei Wah Shan College (中華基督教會桂華山中學)**, Hong Kong, covering S1–S6 and HKDSE Compulsory Part.
- **Exact Naming Rule:** Always write `Enhancing Learning and Teaching Committee` (never `Optimising`) when referencing the school committee.
- **Clarify Before Executing (Traditional Chinese):** Before implementing any non-trivial feature, module, or layout change, ask targeted clarifying questions in **Traditional Chinese** to confirm:
  1. Whether to extend `index.html` directly or create a separate standalone HTML tool.
  2. Specific teaching scenarios, HKDSE past-paper questions, or interactive controls required.
  3. Layout, header/title preferences (always ask before adding a school name or custom title to a new tool/page), and UX options when multiple valid approaches exist.
- **Preview & Test Before Pushing:** **Never** push or overwrite `main` (GitHub Pages) immediately after editing. Always provide a local/embedded preview first so the user can test it, and only push to `main` after explicit user confirmation.
- **HKDSE Syllabus Boundary:** Keep content strictly within the current HKDSE Compulsory Part syllabus (note: True Bearing / Compass Bearing is **out of syllabus** and should not be added).
- **Bilingual HK Standard:** All user-facing UI, proofs, solutions, and controls must provide parallel **Traditional Chinese (Hong Kong standard)** and **English** (`zh` / `en`).

---

## 2. Repository & Single-File Architecture

This repository deploys directly to **GitHub Pages** (`https://leenicholes1214.github.io/math-hub/`) from the `main` branch root (`/`).

- **Single-File Portability:** Keep HTML, CSS, SVG/Canvas rendering, and JavaScript self-contained inside `index.html` (no build step, bundler, or split local asset dependencies unless explicitly requested). This ensures seamless deployment on GitHub Pages and direct embedding in Google Sites.
- **Modular Separation:** Keep student-facing classroom tools separate from teacher authoring backends.
- **Backup Before Large Edits:** Before making major patches to `index.html`, save a temporary backup copy outside the repository (e.g., in the conversation scratch directory) so changes can be diffed or restored safely.

### Key Codebase Landmarks in `index.html`

- **External CDN Dependencies:** Tailwind CSS (`3.4.17`) and Google Fonts (`Noto Sans TC`, `Inter`).
- **`UI_TEXT`**: Bilingual (`zh` / `en`) interface labels and classroom controls.
- **`CATEGORIES`**: 7 topic categories (`circles`, `triangles`, `polygons`, `measurements`, `cross-sections`, `angles-3d`, `dse-3d-examples`).
- **`TOPICS`**: 42 interactive learning units and practice generators across S1–S6.
- **`LEVEL_GROUPS`**: Form-level grouping (`S1`, `S2`, `S3`, `S4`, `S5`, `S5–S6`).
- **`DSE_3D_BANK`**: 33 interactive HKDSE 3D past-paper models (Section A & Section B, Paper 1 & Paper 2, SP/PP/2012–2024).
- **Rendering Engines:** `circle`, `circle-gen`, `centres`, `centres-gen`, `poly-angles`, `quad`, `mpt`, `pyth`, `trig`, `trig-gen`, `solid`, `cross-section`, `3d-gen`, `dse-3d`.

---

## 3. Visual Design, Branding & Typography Standards

### School Branding
- **Primary Palette:** Deep maroon/burgundy (`#7B2418` / `#5A180F`), warm gold (`#FFE17D` / `#F5C84C`), white, and black, paired with category-specific theme accents defined in `CATEGORIES`.

### Math Typography & Notation
- **Fonts:** Use `Times New Roman` (`.dse-math-serif`) for English math notation, numbers, units, variables, and **all diagram/figure labels** (even when the UI language is Traditional Chinese). Use `Noto Sans TC` / `Inter` for UI prose.
- **True Minus Sign:** Always use the Unicode minus sign `−` (`U+2212`) in mathematical expressions, equations, and solutions—**never** an ASCII hyphen `-`.
- **HKDSE Math Formatting:** Use vertically stacked fractions (`.dse-frac` with `.dse-num` / `.dse-den`) and radical bars (`.dse-sqrt`) consistent with HKDSE exam typography.
- **Bilingual Spacing:** Maintain clean spacing around punctuation, numbers, and variables in Traditional Chinese text.

### Multi-Device & Classroom Layout
- **Responsive Targets:** Must work cleanly on desktop projectors, iPads (touch gestures enabled with `touch-action: none` on 3D canvases), and phones.
- **Viewport-Locked Teaching Views:** Prefer single-screen, viewport-locked (`100dvh`) layouts with **no outer page scrolling** inside interactive viewers (diagram on the left, scrollable steps/solutions on the right, controls pinned at the bottom).
- **Google Sites Embed Compatibility:** Compact embeds should target `~560–620 px` height without redundant outer navigation bars.
- **Uncluttered Classroom UI:** Keep student-facing topic headers clean and distraction-free.

---

## 4. Mathematical & 3D Geometry Standards

- **Exact Coordinates:** Compute all 2D and 3D vertex coordinates directly from exact mathematical parameters (true side lengths, angles, folding axes, perpendicular feet, and side extensions)—never rough visual approximations.
- **3D Projection & Rendering:**
  - Use **orthographic projection** with uniform 3-axis scaling.
  - Render dynamic **hidden lines** (dashed strokes) based on face/edge depth and camera orientation.
  - Provide smooth progressive construction animations with replay controls for geometric proofs.
- **HKDSE 3D Exam View Reset:** Every HKDSE 3D past-paper model in `DSE_3D_BANK` must include a `🎯 試題原圖 / 🎯 Exam View` button that resets camera orientation, zoom, pan, and folding state to match the official exam paper diagram.
- **Difficulty & Pedagogy:** Support learner diversity with clear step-by-step derivations, toggleable key line/plane highlights, and calibrated junior-secondary difficulty where applicable.

---

## 5. Prohibited Patterns (Gotchas)

- **No Native Browser Dialogs:** **Never** call `window.alert()`, `window.confirm()`, or `window.prompt()`—they are blocked in sandboxed previews and Google Sites iframes. Use inline modals, toast banners, or `textarea` + `document.execCommand('copy')` fallbacks instead.
- **No Unnecessary Build Tooling:** Do not introduce Node build pipelines, bundlers, or split local `.js`/`.css` files unless explicitly asked by the user.
- **Preserve Existing Content:** Do not remove or regress existing units, bilingual strings, or DSE past-paper models when adding new modules.

---

## 6. Verification & Deployment Checklist

Before committing or pushing any change to `index.html`:

1. **JavaScript Syntax Check:** Extract all `<script>` blocks from `index.html` and validate them with Node.js (`vm.Script` or `node --check`) until there are **0 syntax errors**.
2. **Visual & Functional Verification:** Inspect the rendered page in a browser across both **desktop** and **iPad** viewports:
   - Verify Traditional Chinese / English (`zh` / `en`) language switching.
   - Verify 2D proof step animations and 3D drag-to-rotate / zoom / `🎯 試題原圖` reset.
   - Confirm no console errors or broken layouts.
3. **GitHub Pages Deployment:** Changes pushed to `main` automatically publish to `https://leenicholes1214.github.io/math-hub/`.
