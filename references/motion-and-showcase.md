# Motion & Product Showcase Reference

Synthesizes physics/cursor-driven motion (`motionin.design`, `godly.website`), screenshot/UI mockup showcase framing (`shotreel.app`), and performance/accessibility rules (`impeccable`, `web-design-guidelines`).

## 1. Motion Budget & Principles

- **One authored moment over scattered effects.** One orchestrated page-load reveal or one signature interactive stage lands far better than applying identical fade-and-slide-up entrances to every section and bounce hovers to every card.
- **Motion answers action.** Animations for opening, expanding, switching tabs, reordering, and confirming should clarify *what changed* and *where it went*.
- **Already-visible default.** Start critical hero content readable; use exponential ease-out (`cubic-bezier(0.22, 1, 0.36, 1)` or spring physics) rather than sluggish linear or bouncy overshoot eases.
- **Interruptible by design.** If a user hovers out, clicks another tab, or scrolls rapidly mid-transition, the animation must retarget smoothly without locking input.
- **Reach carefully past transform/opacity.** Prefer compositor-friendly `transform` and `opacity`. Use `clip-path`, `mask`, `filter`/`blur`, or `backdrop-filter` only for deliberate focal moments and verify they remain 60fps smooth.

## 2. Physics & Cursor-Responsive Patterns

Adapted from `motionin.design` and `godly.website` interaction patterns:

| Pattern | Mechanism | Best Use | Guardrail |
|---|---|---|---|
| **Spring / Velocity Settling** | Elements settle with mass, stiffness, damping rather than rigid fixed curves | Drawers, tab indicators, draggable cards, reorderable lists | Keep damping near-critical so UI feels crisp, not rubbery |
| **Magnetic Target Attraction** | Small offset pull toward pointer within a tight radius on desktop fine pointers | Primary hero button or signature interactive handle | Gate behind `@media (hover: hover) and (pointer: fine)`; cap displacement (`4–12px`) |
| **Cursor Spotlight / Field** | Subtle radial light or border highlight tracking pointer coordinates via CSS vars | Dark atmospheric hero, focal interactive surface | Pause when pointer leaves or off-screen; never reduce text contrast |
| **Parting / Void Gallery** | Neighboring gallery items gently shift away from hovered/active item | Portfolio wall or visual showcase (`Experience`) | Provide identical clear `:focus-visible` state for keyboard users |
| **Hover Media Preview** | Crisp floating or docked thumbnail reveals when hovering index rows | Case-study list, archive index, editorial directory | Offer direct navigation via `<a href>` with tap/click parity on touch |
| **Kinetic / Split-Line Type** | Headline lines reveal via masked `clip-path` / `translateY` on load or scroll | Flagship hero title (1 moment max) | Never break screen-reader text (`aria-label` or clean word nodes); settle fast |
| **Scrollytelling Stage** | Sticky visual stage transforms smoothly against scroll progress (`scroll-timeline` or throttled `rAF`) | Product walkthrough, architectural explainer | Avoid hijacking native scroll; degrade gracefully to stacked static sections |

### Engineering Guardrails for Motion
1. **Explicit transition properties:** Never write `transition: all`. List exact properties (`transition: transform 200ms ease-out, opacity 200ms ease-out;`).
2. **SVG transforms:** Apply transforms on a `<g>` wrapper with `transform-box: fill-box; transform-origin: center;`.
3. **Pause off-screen & hidden loops:** Stop `requestAnimationFrame` physics/canvas/WebGL loops when scrolled out of view (`IntersectionObserver`) or when `document.visibilityState === "hidden"`.
4. **Reduced motion is mandatory:** Wrap non-essential motion in `@media (prefers-reduced-motion: reduce)` and provide a clean static or instant-fade alternative. Muted decorative loops must stop under reduced motion.
5. **Autoplay controls:** Any non-essential autoplay motion lasting >5 seconds alongside other content needs pause, stop, or hide controls.
6. **Zero layout thrashing:** Never read `getBoundingClientRect()`, `offsetHeight`, or `scrollTop` inside animation/render hot loops. Batch reads before writes.

## 3. Product Screenshot & UI Mockup Showcase

Adapted from `shotreel.app`'s showcase framing families for presenting static screenshots, live DOM mockups, or short demo clips with studio polish:

### 11 Framing Families

| Family | Visual Effect | Best For |
|---|---|---|
| **3D / Perspective** | Subtle angled plane with crisp horizon shadow | Flagship desktop hero mockup |
| **Isometric** | Stacked parallel-angle layers revealing system depth | Multi-screen workflows, architecture |
| **Orbit** | Gentle continuous spatial arc around a core object | Hardware, design system tokens, visual assets |
| **Carousel** | Smooth horizontal strip of equal-framed captures | Multi-feature tour, theme gallery |
| **Flow** | Sequential connected frames showing step A → B → C | Onboarding, automation, pipeline demos |
| **Grid** | Balanced multi-shot matrix with tight consistent gutter | Template gallery, output variations |
| **Spotlight** | Dimmed periphery drawing focus to one cropped UI region | Feature detail callout |
| **Reveal** | Masked wipe or zoom settling into full context | Launch announcement, hero entrance |
| **Wipe (Before / After)** | Interactive split slider comparing two states | Redesigns, editors, image/color processing |
| **Stack** | Layered cards fanning or cycling cleanly in depth | Version history, mobile screens, templates |
| **Scatter** | Controlled editorial spread with breathing room | Creative moodboards, portfolio collages |

### Aspect-Ratio Guide
- **`16:9`** — Desktop hero frames, landscape product demos, landing embeds.
- **`4:3`** — Feature deep-dive panels, balanced dashboard crops.
- **`1:1`** — Bento grid visual tiles, icon/component showcases, social cards.
- **`4:5` / `3:4`** — Editorial vertical showcases, portrait previews.
- **`9:16`** — Mobile app flows, step-by-step reels, vertical walkthroughs.

### Delivery, Assets & Craft Floor
- **Video over GIF:** For looping UI demos, prefer `<video autoplay muted loop playsinline>` (compressed MP4/WebM) instead of heavy animated GIFs. Always provide a `poster` / still fallback and pause/hide decorative loops under `prefers-reduced-motion`.
- **Prevent CLS:** Set explicit `width` and `height` (or `aspect-ratio`) on every `<img>`, `<video>`, and mockup frame. Use `fetchpriority="high"` on above-the-fold hero media and `loading="lazy"` below the fold.
- **Seamless framing:** Keep consistent corner radius, padding, and backdrop tone across screenshots in the same sequence. Do not clutter mockups with fake browser chrome unless the framing actually benefits from it.
- **Real media or crisp geometry:** Use real product screenshots, live interactive HTML/CSS mockups, crisp vector diagrams, or shaders.
  - **Refuse** sketch/doodle SVG scenes attempting to imitate illustrations, `feTurbulence` fake grain crutches, and crude geometric masks (circle/polygon/radial cutout) approximating organic photo edges—use real alpha mattes or clean rectangular/rounded crops instead.
