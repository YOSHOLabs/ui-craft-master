# Icons, CTA Patterns & UX Microcopy Reference

Synthesizes `neaticons.com` icon specifications, `cta.gallery` conversion patterns, `frontend-design` writing craft, `impeccable/reference/clarify.md`, and `web-design-guidelines`.

## 1. Iconography System

Grounded in clean `24px` vector architecture (`neaticons.com`):

### Grid & Stroke Standards
- **Base grid:** Author and align icons strictly on a **`24 × 24 px`** canvas (`viewBox="0 0 24 24"`).
- **Default stroke weight:** **`1.5px`** (or match the active typeface's optical weight consistently—e.g., `1.5px` for light/regular UI, `2px` for bold compact indicators). Never mix disparate stroke weights side-by-side.
- **Format:** Scalable inline `<svg>` or icon component library only.

### 7 Coherent Style Families
Pick **one** family as the project standard and stay consistent across the entire UI (optionally pairing `Outline`/`Linear` for inactive navigation with `Bold` or `Duotone` for the active state):

1. `Outline` — Crisp hollow strokes for clean minimal interfaces.
2. `Linear` — Uniform geometric linework for technical/utility apps.
3. `Duoline` — Primary stroke + lighter secondary accent stroke for subtle hierarchy.
4. `Bold` — Solid filled forms for active tabs, emphasis, or small sizes (`≤16px`).
5. `Gestalt` — Negative-space forms relying on closure and silhouette.
6. `Bulk` — Soft low-opacity backing shape + solid primary detail.
7. `Duotone` — Two-tone palette-tinted fills echoing brand colors.

### Icon Rules
- **No emoji or Unicode glyphs as UI icons.** Never substitute `⚙️`, `🚀`, `✓`, or `→` as an icon system.
- **Accessibility:** Decorative icons paired with visible text get `aria-hidden="true"`. Icon-only `<button>` elements MUST have a descriptive `aria-label` (e.g., `aria-label="Close settings"`).
- **Animation:** Wrap animated parts in `<g>` with `transform-box: fill-box; transform-origin: center;`.

## 2. CTA Section Patterns

Adapted from `cta.gallery`:

### 5 Functional CTA Types
1. **Inline Action Button** — Immediate task or route navigation (`"Start Free Trial"`, `"Open Studio"`).
2. **Input Capture (Email / Waitlist)** — Minimal single field paired with a crisp submit button.
3. **Modal / Drawer Trigger** — Use **only** when the task genuinely needs interruption or protected focus (avoid unnecessary modals for routine actions).
4. **Pricing / Buy CTA** — High-intent checkout or tier selection block with transparent terms nearby.
5. **Download / Install CTA** — Desktop binary, CLI command copy block, or store badges.

### 4 Closing Section Layouts
- **Centered Minimalist:** Generous whitespace, decisive headline, short supporting line, 1 primary button (plus at most 1 quiet secondary action).
- **Split-Screen:** Action copy and trigger on one side; real product screenshot, demo, or visual on the other.
- **High-Contrast Contained Banner:** Distinct surface inversion (e.g., dark panel on light page or accent-tinted slab) framed cleanly above the footer to create a natural stop-scroll moment.
- **Lead-Capture Strip:** Compact value proposition paired inline with an accessible email input and submit button.

## 3. CTA & UX Microcopy

Every word in the interface is a functional signpost, not decoration:

### Action Labels & Flow Cohesion
- **Active voice + specific verb + object:** Name what happens when clicked.
  - Prefer: `"Save API Key"`, `"Create Project"`, `"Publish Site"`, `"Download Installer"`
  - Avoid: `"Submit"`, `"Continue"`, `"OK"`, `"Click Here"`, `"Yes"` / `"No"`
- **Keep one vocabulary across the entire flow:** A button labeled **`Publish`** transitions to **`Publishing…`** while running and produces a confirmation saying **`Published`**. Do not rename the same concept for literary variety.
- **Destructive actions:** Name both the object and consequence (e.g., `"Delete 3 Drafts"`). Prefer safe Undo over confirmation dialogs when reversible; when confirmation is required, match the button verb to the message.
- **No decorative `→` suffix** glued to every button/link by default.

### Conversion Friction Reduction (Honest Only)
- Pair high-commitment CTAs with concise factual reassurance placed directly beneath or beside the button (e.g., `"No credit card required"`, `"Cancel anytime"`, `"Runs locally — no cloud upload"`).
- Pair social proof only when **real and verified**. Never fabricate user counts, ratings, or testimonials; label placeholder copy explicitly in prototypes.

### Forms, Validation & States
- **Persistent `<label>`** on every input. Placeholders are format examples only—never replacements for labels—and end with `…` (e.g., `name@company.com` or `Search projects…`).
- **Actionable errors:** Answer (1) what failed, (2) why (when known), and (3) how to fix it. Never apologize vaguely (`"Oops! Something went wrong"`) and never expose raw internal stack codes as the primary message.
- **Empty states:** Distinguish first use, no search results, active filters, missing permissions, and load failure. Treat emptiness as a calm invitation to the next useful action.
- **Loading states:** Name the real operation and end with an ellipsis (`"Saving…"`, `"Uploading…"`, `"Generating…"`). Use determinate progress only when genuinely measured.
- **Brief success:** Confirm the outcome cleanly; add next-step detail only when it changes what the user should do next.

### Typographic & Localization Polish
- Use proper ellipsis **`…`**, never three periods `...`.
- Use curly quotes **`“”`** in prose rather than straight `"` (except inside code).
- Use non-breaking spaces where wrapping breaks readability (`10&nbsp;MB`, `⌘&nbsp;K`).
- Use numerals for counts (`"8 deployments"`, not `"eight deployments"`).
- Use `Intl.DateTimeFormat` and `Intl.NumberFormat` rather than hardcoded locale strings.
- Wrap brand names, CLI commands, identifiers, and code tokens with `translate="no"`.
- Write complete translatable messages rather than concatenating sentence fragments.
