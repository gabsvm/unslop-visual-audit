---
name: unslop-visual-audit
description: Use when the user asks to unslop, de-AI, polish or redesign a UI screen (or section by section across an app) using the unslop skill with a mandatory Before/After comparison image approval gate before modifying any source code. Audits slop signs, writes the unslop direction, renders an @2x ANTES/DESPUÉS board with numbered pins and a diagnostic table, then stops for approval.
license: CC-BY-4.0
metadata:
  based_on: "unslop by Damir Sokolovsky (@heydamir) — https://heydamir.design/unslop — CC BY 4.0"
---

# Unslop Visual Audit (Before / After Approval Gate)

Run the **unslop** process (audit → direction → nine passes) on one or more UI screens, produce a high-resolution `@2x` side-by-side **ANTES vs. DESPUÉS** comparison board with numbered callout pins (`1..N`), and **stop to get explicit user approval before modifying any application code**.

Based on **unslop** by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), licensed CC BY 4.0. Keep this credit in any copy or adaptation.

The unslop skill lives at `~/.claude/skills/unslop/`. Its `SKILL.md` and `references/` (`signs.md`, `tokens.md`, `visuals.md`, `effects.md`, `refs.md`) are the authority for every rule and value used here.

## Core Rules (Non-Negotiable)

1. **HARD GATE — Zero Source Edits Before Approval:**
   - Do **NOT** edit any application source files (`.tsx`, `.ts`, `.jsx`, `.js`, `.css`, `.vue`, `.svelte`, etc.) during Phases 1–3.
   - First generate and display the **ANTES (Estado Actual) vs. DESPUÉS (Unslopped)** PNG board(s), the **direction** and the diagnostic table, then wait for the user's explicit go-ahead.
2. **Keep the Product, Change the Craft:**
   - Features, content and the order of sections stay (unslop's rule). What changes is spacing, color, icons, copy, type, layout details, visuals and motion.
   - Keep a real brand (logo file, real brand color, a typeface that is not slop) and build the direction around it. Gradients, glows and sparkles are not brand unless the user says so.
   - Do not invent features, claims or data. Unverifiable claims are listed and asked about.
3. **Consistency Across Sections:**
   - When auditing an app section by section, the direction (product, character, world, moments, signature) and the chosen tokens (neutral ramp, accent, type families, radii, easing) are set once in the first section, and every later section reuses them. Only revisit the direction if the user asks.
   - Record the agreed direction and tokens in the project (for example `.audit/unslop-direction.md`, or the project's `DESIGN.md` if it exists) so later sections and sessions can reuse them.
4. **Zero Overlapping Callout Badges:**
   - Every red/green numbered pin on the board must sit on a frame border or in whitespace (`top: -11px; right: -11px`, or a side slot) so it never covers text or icons. Elements with `overflow:hidden` clip pins: wrap them.
   - Always inspect the rendered PNG with your image-reading tool before showing it to verify zero overlaps.

---

## Phase 1: Look & Audit (unslop steps 1–3)

1. **Load the `unslop` skill** (or read `~/.claude/skills/unslop/SKILL.md`) and read `references/signs.md` and `references/tokens.md`.
2. **Look at the screen.** Read the exact source files (views, components, design tokens/CSS, `lib/ui`-style class constants) and note file paths and line numbers. If the app can run cheaply, screenshot it; otherwise reconstruct it faithfully in the board from code (say so in the board subtitle).
3. **Audit.** Go through `signs.md` and list every sign found, one line each, with where it lives (file:line).
4. **Decide how much to change** (unslop step 3), and state it:
   - **Heavy slop** → full nine passes.
   - **Light slop** → polish mode: fix only what the audit found, keep palette, type, layout and visual; bigger ideas become suggestions.
   - **No slop** → say so and suggest at most two or three refinements with exact values.
5. **Pick 3 to 7 high-impact changes per screen** to pin on the board, grouped by pass (Spacing, Color, Icons, Copy, Type, Layout, Details, Visuals, Motion). Lesser findings go in the table without a pin or in a short "resto del audit" list.

## Phase 2: Direction (unslop step 4)

Write the five lines, derived from what the product does and who it's for, never from trends:

- **Producto** — what it does and for whom, one plain sentence.
- **Carácter** — two or three concrete words (not clean/modern/sleek/minimal/premium).
- **Mundo** — the place or material the product belongs to; it sets the neutral tint, the accent and the visual.
- **Momentos** — one or two places where the screen gets rich color/material/detail.
- **Firma** — one small detail only this product would have, used consistently.

Also state the concrete token choices from `tokens.md` you'll apply (neutral ramp, accent + contrast, type family/partner and scale, radii, easing/durations).

If the direction was already approved in an earlier section, restate it in one line and reuse it.

## Phase 3: Generate the `@2x` Side-by-Side Before/After PNG Board

1. Copy `scripts/render_before_after_template.mjs` (inside this skill directory) next to where Playwright resolves (for example a git-ignored `.audit/` folder inside the project) and build a board script.
2. Customize the `SCREENS` array so that:
   - **Left phone (`beforeHtml`)** faithfully renders the current UI at mobile width (~388–390 px), highlighting each sign with `.outline-bad` and `<span class="pin-badge bad">N</span>`.
   - **Right phone (`afterHtml`)** renders the unslopped screen following the direction and tokens, highlighting each change with `.outline-good` and `<span class="pin-badge good">N</span>`. Same content and section order as the left phone.
   - **Legend (`legendItems`)** lists each number with a concise title, the **ANTES** sign and the **DESPUÉS** fix (name the pass).
   - If a desktop view matters (dashboards, admin panels), add a second board at desktop width.
3. Run it with Node + Playwright (`deviceScaleFactor: 2`).
4. **Visual verification:** open the PNG and confirm icons render, no pin overlaps text or icons, and the difference is obvious at a glance. Fix and re-render if not (at most three renders per screen, as unslop advises).

## Phase 4: Present & Wait for Approval (STOP HERE)

Present in this structure:

1. **The board image(s)** (embed or send the file).
2. **Dirección** (the five lines + token choices) and the slop level (heavy / light / none).
3. **Diagnostic table per screen:**

   | # | Pasada | Severidad | Archivo y líneas | Señal detectada (`ANTES`) | Cambio propuesto (`DESPUÉS`) |
   | :--- | :--- | :--- | :--- | :--- | :--- |
   | **①** | Color | **P1 · Alta** | [`Component.tsx`](path/Component.tsx#L10-L45) | Señal de slop concreta. | Valor exacto del token que la reemplaza. |

4. **Claims or content to confirm**, if any (unverifiable numbers, badges, copy facts).
5. **Explicit approval prompt:**
   > *"¿Apruebas esta dirección y estos cambios para aplicarlos en el código?"*

   **STOP and wait. Do not touch application code until approved.** If the user adjusts points or the direction, update the board/table and ask again.

## Phase 5: Implementation & Verification (After Approval Only)

1. Apply the approved changes **in the nine-pass order** (Spacing → Color → Icons → Copy → Type → Layout → Details → Visuals → Motion), finishing each pass across the whole screen before the next. Prefer changing shared tokens/components (e.g. `lib/ui.ts`, shared headers) so later sections inherit them; call out when a shared change affects other screens.
2. Update tests whose selectors or copy changed (Playwright/Vitest), and add assertions for the new structure where useful.
3. Run unslop's **Checklist** against the result, then the project's verification (`tsc`, unit tests, lint if configured, build). Run heavier suites (e2e with a local database) only when the user's workflow asks for it.
4. Commit locally if the user works that way; never push or deploy without explicit approval.
5. Report: direction (one line), what changed per pass, verification results, and anything left as a suggestion.
