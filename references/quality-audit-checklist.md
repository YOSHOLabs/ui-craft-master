# Quality Audit & Craft Floor Checklist

Synthesizes `impeccable/reference/craft-floor.md` and Vercel `web-design-guidelines`. Use as a pre-ship gate when building UI and as a structured checklist when auditing existing files.

## 1. Craft Floor & Visual Restraint

- [ ] **Contrast:** Body and placeholder text `≥ 4.5:1`; large text `≥ 3:1`. On colored surfaces, tint secondary text from that hue or foreground—never muddy grey.
- [ ] **Depth & elevation:** Declared **once** (crisp border OR offset soft shadow). No ghost cards combining `1px` border + wide soft shadow. No zero-offset colored neon halos.
- [ ] **Spacing rhythm:** Tight groups, generous separation, more space above a heading than below it. Consistent `4px`-base scale.
- [ ] **Typography:** Body measure `65–75ch`, display `≤ 6rem`, tracking `≥ -0.04em`, `text-wrap: balance`/`text-pretty` on headings, `tabular-nums` on numeric columns.
- [ ] **No banned defaults:** No kicker/eyebrow above headings; no section numbers (`01 / 02`) unless genuinely sequential; no gradient text; no one-sided colored accent bars on rounded boxes; no card-in-card nesting; no emoji/Unicode standing in for SVG icons.
- [ ] **Browser surfaces themed:** `::selection`, `caret-color`, custom scrollbars, `:focus-visible`, `text-underline-offset`, and `tabular-nums` match the palette.
- [ ] **Honest content:** Real or clearly marked illustrative copy; all brief requirements present and findable within seconds.

## 2. Accessibility & Semantics

- [ ] Semantic HTML first: `<button>` for actions, `<a>`/`<Link>` for navigation (never `<div onClick>` or `<span onClick>`).
- [ ] Icon-only buttons have descriptive `aria-label`; decorative icons have `aria-hidden="true"`.
- [ ] Images have meaningful `alt` (or `alt=""` if decorative).
- [ ] Form controls have clickable `<label>` (`htmlFor` or wrapping) or `aria-label`.
- [ ] Headings follow logical `<h1>`–`<h6>` order; include skip link for main content; add `scroll-margin-top` on heading anchors.
- [ ] Interactive custom widgets support keyboard (`onKeyDown`/`onKeyUp`, Escape/Arrow/Enter as appropriate).
- [ ] Async updates (toasts, form errors, status) use `aria-live="polite"`.
- [ ] Visible focus ring via `:focus-visible` (never `outline-none` without a clear replacement). Use `:focus-within` for compound controls.
- [ ] Sticky headers, footers, and overlays never obscure the currently focused element.

## 3. Forms & Input Ergonomics

- [ ] Inputs declare `name`, appropriate `type` (`email`, `tel`, `url`, `number`), `inputmode`, and `autocomplete` (`autocomplete="off"` on non-auth fields when password managers should stay quiet).
- [ ] Never block paste (`onPaste` + `preventDefault`).
- [ ] Disable spellcheck on emails, tokens, codes, and usernames (`spellCheck={false}`).
- [ ] Checkboxes and radios share a single hit target with their label (no dead gap).
- [ ] Submit button remains enabled until the request starts, then shows clear pending state (`"Saving…"`).
- [ ] Errors appear inline next to fields; focus moves to the first invalid field on submit.
- [ ] Warn before navigation if there are unsaved changes (`beforeunload` or router guard).

## 4. Animation, Media & Performance

- [ ] `@media (prefers-reduced-motion: reduce)` honored; muted decorative loops stop under reduced motion.
- [ ] Compositor-friendly `transform`/`opacity` preferred; **never** `transition: all` (list properties explicitly).
- [ ] Correct `transform-origin`; SVG animations wrap shapes in `<g>` with `transform-box: fill-box; transform-origin: center;`.
- [ ] Animations are interruptible; autoplay motion `> 5s` alongside content provides pause/stop/hide controls.
- [ ] Off-screen / hidden-tab loops pause cleanly (`IntersectionObserver`, `visibilityState`).
- [ ] Every `<img>` / `<video>` has explicit `width` and `height` (or `aspect-ratio`) to prevent CLS; `loading="lazy"` below the fold, `fetchpriority="high"` on critical hero imagery.
- [ ] Prefer `<video autoplay muted loop playsinline>` over animated GIF, with still fallback/poster.
- [ ] Large lists (`> 50` items) are virtualized or use `content-visibility: auto`.
- [ ] No layout reads (`getBoundingClientRect`, `offsetHeight`, `scrollTop`) inside render; batch DOM reads/writes.
- [ ] Critical fonts use `<link rel="preload" as="font">` with `font-display: swap`; add `<link rel="preconnect">` for external asset CDNs.

## 5. Layout, Touch, Safe Areas & Dark Mode

- [ ] Long/user-generated content handled cleanly: `truncate`, `line-clamp-*`, or `break-words`; flex children have `min-w-0`.
- [ ] Empty, short, average, and very long content states tested without overflow or unwanted horizontal scrollbars (`overflow-x-hidden` where appropriate, fix actual cause).
- [ ] `touch-action: manipulation` on interactive controls; intentional `-webkit-tap-highlight-color`.
- [ ] `overscroll-behavior: contain` inside modals, drawers, and bottom sheets.
- [ ] Full-bleed layouts account for `env(safe-area-inset-*)`.
- [ ] Drag/swipe/pinch gestures include tap/click and keyboard alternatives; disable text selection and apply `inert` on dragged elements as needed.
- [ ] `autoFocus` used sparingly (desktop only, single primary input; avoid on mobile).
- [ ] Dark themes set `color-scheme: dark` on `<html>`, match `<meta name="theme-color">`, and set explicit `background-color`/`color` on native `<select>` (Windows dark mode).

## 6. Navigation, State, i18n & Hydration

- [ ] Filters, tabs, pagination, and expanded panels reflect in URL query params where deep-linking matters (**never** store tokens, secrets, emails, or PII in URL query params).
- [ ] Links use real `<a>`/`<Link>` so middle-click and Cmd/Ctrl+click work.
- [ ] Destructive actions provide confirmation or Undo window—never fire irreversibly on a single accidental click.
- [ ] Dates, times, and numbers use `Intl.DateTimeFormat` / `Intl.NumberFormat` (no hardcoded formats); guard client/server hydration mismatches.
- [ ] Controlled inputs have `onChange` (or use `defaultValue`). Avoid unnecessary `suppressHydrationWarning`.
- [ ] Brand names, code tokens, and identifiers wrapped with `translate="no"`.
- [ ] All interactive elements display clear `hover:`, `active:`, and `focus-visible:` contrast increases.

## 7. Frontend Security & Secret Hygiene

- [ ] **XSS & HTML injection:** Avoid `dangerouslySetInnerHTML`, `innerHTML`, `outerHTML`, and `document.write`; if rich HTML is unavoidable, sanitize strictly with an allowlist sanitizer (e.g., DOMPurify) before rendering.
- [ ] **Untrusted SVG safety:** Never render unsanitized user-supplied inline SVG (strip `<script>`, `on*` event handlers, `<foreignObject>`, and external `href` references, or render via `<img src>` with safe headers).
- [ ] **URL scheme validation:** Validate dynamic `href`/`src` URLs against an explicit protocol allowlist (`https:`, `http:`, `mailto:`, relative paths); reject `javascript:`, `vbscript:`, and `data:text/html`.
- [ ] **External links:** Every `target="_blank"` link includes `rel="noopener noreferrer"`.
- [ ] **Client-side secret hygiene:** Never hardcode API keys, private tokens, or credentials in frontend bundles, `NEXT_PUBLIC_*`/`VITE_*` public env vars, DOM attributes, or logs. Keep auth tokens in `HttpOnly; Secure; SameSite` cookies rather than `localStorage` where applicable.
- [ ] **No PII or secrets in URLs:** Never pass auth tokens, session IDs, passwords, or sensitive PII in URL query parameters or hash fragments (they leak via browser history, server logs, and `Referer` headers).
- [ ] **Auth form integrity:** Keep `type="password"` and proper `autocomplete` (`username`, `current-password`, `new-password`) on real authentication forms; use `autocomplete="off"` only on non-auth fields.
- [ ] **Third-party assets:** Self-host critical fonts/assets when possible; when loading third-party scripts/styles from CDNs, pin versions and use Subresource Integrity (`integrity` + `crossorigin`) and CSP-compatible patterns (avoid inline event handlers like `onclick="..."`).

## 8. Hard Anti-Patterns (Flag Immediately)

| Anti-Pattern | Fix |
|---|---|
| `user-scalable=no` or `maximum-scale=1` | Remove zoom lock |
| `onPaste` calling `preventDefault()` | Allow paste |
| `transition: all` | List explicit properties |
| `outline-none` with no replacement | Add visible `:focus-visible` ring |
| `<div onClick>` / `<span onClick>` | Replace with `<button>` or `<a>` |
| `<img>` without dimensions | Add explicit `width`/`height` or `aspect-ratio` |
| Icon-only button without `aria-label` | Add descriptive `aria-label` |
| Input without `<label>` | Add visible `<label htmlFor>` |
| Large array `.map()` unvirtualized (`> 50`) | Virtualize or add `content-visibility: auto` |
| `...` in UI copy or loading states | Replace with `…` |
| Animated GIF for UI loop | Replace with compressed MP4/WebM + poster |
| Hardcoded date/number format | Use `Intl.DateTimeFormat` / `Intl.NumberFormat` |
| Gesture-only control | Add click/tap and keyboard alternative |
| `dangerouslySetInnerHTML` / `innerHTML` with untrusted data | Render as text or sanitize strictly with allowlist |
| Unvalidated dynamic `href`/`src` (`javascript:` URI) | Allowlist `https:`, `http:`, `mailto:`, or relative paths |
| `target="_blank"` missing `rel="noopener noreferrer"` | Add `rel="noopener noreferrer"` |
| Unsanitized user-supplied inline `<svg>` | Sanitize SVG or render safely as image asset |
| Secrets, API keys, or PII in client code or URL query params | Move secrets server-side; omit sensitive data from URLs |

## 9. Audit Output Format (Code Reviews)

When reviewing existing files, group by file using clickable `file:line` references. Terse, high signal-to-noise, no preamble:

```text
## src/Button.tsx

src/Button.tsx:42 - icon button missing aria-label
src/Button.tsx:55 - animation missing prefers-reduced-motion
src/Button.tsx:67 - transition: all -> list explicit properties

## src/Modal.tsx

src/Modal.tsx:12 - missing overscroll-behavior: contain
src/Modal.tsx:34 - "..." -> "…"

## src/Card.tsx

pass
```
