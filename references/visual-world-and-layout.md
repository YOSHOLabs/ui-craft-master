# Visual World & Layout Reference

Synthesizes inspiration and structural blueprints from `godly.website`, `theinternetdesigns.com`, `wonderlist.design`, `landdding.com`, `wedoflow.com`, `modulify.ai`, and `modulify.ai/templates`, filtered through the anti-cliché discipline of `frontend-design` and `impeccable`.

## 1. Visual World Archetypes

Select an art direction derived from the subject and visitor mode—never by random habit:

| Archetype | Traits | Best Fit | Watch Out For |
|---|---|---|---|
| **Editorial / Minimalist** | Generous whitespace, sharp typographic scale, quiet grids, deliberate asymmetry | Publishing, advisory, premium SaaS, culture | Defaulting to `#F4F1EA` cream + serif + terracotta |
| **Brutalist / Neo-Brutalist** | Raw structural lines, visible grid, unconventional type pairings, optional hard offset shadow (`4px 4px 0`) | Indie tools, creative studios, zines, developer drops | Using block shadows as a costume when the brand is not brutalist |
| **Dark Cinematic & Atmospheric** | Deep layered surfaces, directional light contrast, rich imagery or WebGL focal point | Media, audio, 3D/AI tools, flagship launches | Pure neon-on-black cliché or low-contrast grey secondary text |
| **Spatial / Interactive Showcase** | Artifact-first viewport, full-bleed framing, fluid scroll narrative, minimal chrome | Portfolios (`Experience`), hardware/product reveals | Overloading motion until comprehension drops |
| **Precision Utility** | Compact predictable grid, clear data hierarchy, restrained neutral palette, semantic status colors | Dashboards, editors, admin tools (`Operate`), docs (`Read`) | Turning functional views into decorative bento marketing cards |

**Light vs. dark rule:** Decide from the real use scene (who, where, ambient light)—not because "AI tools are dark" or "fintech is white."

## 2. Typography & Hierarchy

- **Font pairing:** Use 1 family with disciplined weight/size/width steps, or 2 clearly distinct families. On own-world display surfaces, source an intentional typeface rather than falling back to generic system display faces (`Impact`, `Arial Black`, default platform sans).
- **Scale & measure:**
  - Display max size: `6rem`; keep heading hierarchy semantic (`<h1>`–`<h6>`).
  - Tracking floor: `-0.04em` (prefer `-0.02em` to `-0.03em` on large display text).
  - Body line length: `65–75ch` (always under `80ch`). Give serif body text slightly more `line-height` than sans-serif.
  - Apply `text-wrap: balance` (or `text-pretty`) on headings to prevent widows.
  - Use `font-variant-numeric: tabular-nums` for tables, pricing, timers, and metric comparisons.
- **Avoid these typographic tells:**
  - **Banned:** Kickers / eyebrows above headings (delete the label; let the heading carry its own weight).
  - Single-word italic, bold, or accent-color highlight inside a headline.
  - Gradient text (use weight or size for emphasis instead).
  - `ALL-CAPS` labels everywhere.
  - Sequential numbering (`01 / 02 / 03`) unless the content genuinely is an ordered sequence or timeline.
  - Monospace used as decorative "technical" styling rather than code, data, or measurements.

## 3. Modular Landing Page Blueprint (11-Module Flow)

Distilled from conversion-focused templates (`landdding.com`, `wedoflow.com`, `modulify.ai`, `wonderlist.design`). Select and reorder only the modules that earn their place for the specific product:

| # | Module | Structural Pattern | Anti-Slop Filter |
|---|---|---|---|
| 1 | **Header / Nav** | Minimal sticky bar: logo mark left, 3–5 concise nav links, quiet secondary action + single primary CTA | Keep footprint slim; solid or subtle backdrop only when scrolling over content. No clutter or mega-menus for simple sites. |
| 2 | **Hero (Above the Fold)** | Open with the subject's most characteristic artifact (headline, live demo, product mockup, or visual moment). Clear value proposition + CTA cluster + optional real proof cue | Do NOT default to a tiny announcement pill + gradient H1 + "big number / small label" hero-metric template. |
| 3 | **Social Proof / Logo Cloud** | Quiet monochrome logo row or subtle marquee | Use only real supplied brands or clearly marked illustrative placeholders. Never fabricate logos or ratings. |
| 4 | **Core Feature Grid (Bento / Asymmetric)** | Asymmetric grid combining 1 flagship visual block with 2–4 supporting blocks or clean rows | Do NOT chop all content into identical icon+heading+text rounded cards. Never nest cards inside cards. |
| 5 | **Product Deep-Dive** | Alternating 2-column split (visual/text) or interactive tabbed showcase swapping live UI mockups | Tabs should reflect real user workflows; keyboard navigable, URL-synced where helpful. |
| 6 | **Proof / Real Metrics** | Full-width high-contrast band or crisp 3–4 column row with `tabular-nums` | Only include verified metrics; if none are supplied, replace with concrete product outcomes or skip this module. |
| 7 | **Testimonials** | Compact curated quotes or masonry layout with authentic attribution | Quality over volume; skip fake avatar stacks and generic "game-changer" copy. |
| 8 | **Pricing Tiers** | 2–3 clear columns (optional monthly/annual toggle), scannable feature matrix, distinct tier CTAs | Highlight the recommended tier through clear contrast/scale, not noisy badges or double border+shadow ghost cards. |
| 9 | **FAQ Accordion** | Single- or two-column expandable list addressing real objections (billing, migration, limits, support) | Accessible `<button aria-expanded>` disclosure; smooth height/opacity or instant crisp toggle respecting reduced motion. |
| 10 | **Final Conversion CTA** | Centered minimalist, split-screen, or inverted-surface contained banner leading into the footer | Match button copy & microcopy patterns in [icons-and-cta-copy.md](icons-and-cta-copy.md). |
| 11 | **Footer** | Clean multi-column sitemap (Product, Resources, Company, Legal) + copyright + optional theme toggle | Keep link groups logical; avoid padding with dead links. |

## 4. Industry & Multi-Page Adaptation

Drawing from modular multi-page systems (`modulify.ai/templates`, `wonderlist.design`), adapt module selection rather than shipping one universal SaaS skeleton:

- **SaaS / AI Tool (`Persuade`):** Header → Artifact/Demo Hero → Logo Proof → Asymmetric Feature Bento → Interactive Deep-Dive → Pricing → FAQ → Final CTA → Footer.
- **Agency / Creative Studio (`Persuade` + `Experience`):** Minimal Header → Editorial/Motion Hero → Selected Work Showcase (large imagery) → Capabilities List (proximity & rules, not card boxes) → Testimonials → Inquiry CTA → Footer.
- **Portfolio / Personal (`Experience`):** Ultra-light Header → Work-First Grid/Stage → Short Bio/Approach → Contact Link. Let work dominate viewport 1.
- **E-Commerce (`Persuade`):** Clear Category Header → Campaign/Product Hero → Filterable Collection Grid (real photography, clean specs) → Product Detail Deep-Dive → Trust/Shipping Info → Footer.
- **Web App / Dashboard / Settings (`Operate`):** Stable App Shell (sidebar or top nav) → Scannable Primary Workspace → Consistent Controls & Empty States. Skip marketing modules completely.
- **Documentation / Blog (`Read`):** Slim Nav + TOC Sidebar → Single-column `65–75ch` Prose → Clear Code/Callout Blocks → Prev/Next Navigation.

## 5. Spatial Thesis, Elevation & CSS Discipline

- **Squint test:** Blur the page mentally. Primary focal point, secondary group, and reading path must remain unmistakable.
- **Proximity before containers:** Group related items with tight gaps and separate unrelated groups with generous gaps before reaching for borders or background boxes.
- **Spacing scale:** Use a `4px`/`0.25rem` base scale so middle steps (`12px`, `20px`, `28px`) remain available alongside `8px` multiples. Use more space *above* a heading than *below* it.
- **Use `gap`** on flex/grid containers for sibling rhythm instead of ad-hoc child margins.
- **Declare elevation once:** Choose **either** a crisp `1px` border **or** a soft offset shadow (`offset + blur`). Never combine a `1px` border with a wide soft shadow ("ghost card"). Never use zero-offset colored neon halos as generic decoration.
- **Border radius hierarchy:** Keep cards at `12–16px` (or `0–4px` in crisp editorial/brutalist worlds); reserve full pills (`9999px`) for small controls, badges, and toggles—not giant panels.
- **No one-sided accent bars:** Do not put a thick colored stripe down the left/top edge of a rounded box (use a full subtle border, background tint, or leading icon/label instead).
- **Avoid glass/blur crutches:** Use `backdrop-filter: blur(...)` only for purposeful layered surfaces (e.g., sticky header over scrolling media), not as a default decoration on every panel.
- **Container & CSS specificity hygiene:**
  - Prefer container-aware responsive components when reused in narrow and wide slots.
  - Ensure DOM/focus order matches visual order across breakpoints.
  - Prevent selector collisions (e.g., `.section` padding overriding `.cta` button padding).
  - Structural devices (dividers, outlines, boxes) must encode real information—not decorate empty space.
- **No fake backgrounds:** Do not stamp `repeating-linear-gradient` stripes or two-axis grid overlays unless the surface actually represents a canvas, blueprint, map, or measuring tool.
