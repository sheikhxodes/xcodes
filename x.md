# Concise rules for building accessible, fast, delightful UIs

Use MUST/SHOULD/NEVER to guide decisions.

## Interactions

- MUST: Full keyboard support per [WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/)
- MUST: Visible focus rings (`:focus-visible`; group with `:focus-within`)
- MUST: Manage focus (trap, move, and return) per APG patterns
- MUST: Hit target ≥24px (mobile ≥44px); if visual <24px, expand hit area
- MUST: Mobile `<input>` font-size ≥16px or set viewport meta
- NEVER: Disable browser zoom
- MUST: `touch-action: manipulation`; set `-webkit-tap-highlight-color`
- MUST: Hydration-safe inputs (no lost focus/value)
- NEVER: Block paste in `<input>/<textarea>`
- MUST: Loading buttons show spinner and keep original label
- MUST: Enter submits focused text input; in `<textarea>`, ⌘/Ctrl+Enter submits
- MUST: Keep submit enabled until request starts; then disable, show spinner, use idempotency key
- MUST: Don’t block typing; accept free text, validate after
- MUST: Allow submitting incomplete forms to surface validation; errors inline, focus first error
- MUST: `autocomplete` + meaningful `name`; correct `type`/`inputmode`; disable spellcheck when appropriate
- MUST: Warn on unsaved changes before navigation
- MUST: Compatible with password managers & 2FA; allow pasting one-time codes
- MUST: Trim values to handle text expansion trailing spaces
- MUST: No dead zones on checkboxes/radios; label+control share one generous hit target

## State & navigation

- MUST: URL reflects state (filters/tabs/pagination/expanded panels)
- MUST: Back/Forward restores scroll
- MUST: Links are links—use `<a>/<Link>` for navigation

## Feedback

- SHOULD: Optimistic UI; reconcile on response; on failure show error and rollback or offer Undo
- MUST: Confirm destructive actions or provide Undo window
- MUST: Use polite `aria-live` for toasts/inline validation
- SHOULD: Ellipsis (`…`) for options that open follow-ups

## Touch/drag/scroll

- MUST: Forgiving interactions; clear affordances
- MUST: Delay first tooltip in a group; subsequent peers no delay
- MUST: `overscroll-behavior: contain` in modals/drawers
- MUST: During drag, disable text selection and set `inert` on dragged elements/containers
- MUST: No “dead-looking” interactive zones—if it looks clickable, it is

## Autofocus

- SHOULD: Autofocus on desktop for single primary input; rarely on mobile

## Animation

- MUST: Honor `prefers-reduced-motion`
- SHOULD: Prefer CSS > Web Animations API > JS libs
- MUST: Animate `transform`/`opacity`; avoid layout/repaint props
- SHOULD: Animate to clarify cause/effect or add deliberate delight
- SHOULD: Choose easing to match the change
- MUST: Animations are interruptible and input-driven
- MUST: Correct `transform-origin`

## Layout

- SHOULD: Optical alignment; adjust by ±1px when perception beats geometry
- MUST: Deliberate alignment to grid/baseline/edges/optical centers
- SHOULD: Balance icon/text lockups
- MUST: Verify mobile, laptop, ultra-wide (simulate ultra-wide at 50% zoom)
- MUST: Respect safe areas (`env(safe-area-inset-*)`)
- MUST: Avoid unwanted scrollbars; fix overflows

## Content & accessibility

- SHOULD: Inline help first; tooltips last resort
- MUST: Skeletons mirror final content to avoid layout shift
- MUST: `<title>` matches current context
- MUST: No dead ends; always offer next step/recovery
- MUST: Design empty/sparse/dense/error states
- SHOULD: Curly quotes (“ ”); avoid widows/orphans
- MUST: Tabular numbers for comparisons (`font-variant-numeric: tabular-nums`)
- MUST: Redundant status cues; icons have text labels
- MUST: Don’t ship the schema—visuals may omit labels but accessible names exist
- MUST: Use the ellipsis character `…`
- MUST: `scroll-margin-top` on headings; “Skip to content”; hierarchical `<h1–h6>`
- MUST: Resilient to user-generated content (short/avg/very long)
- MUST: Locale-aware dates/times/numbers/currency
- MUST: Accurate names (`aria-label`), decorative `aria-hidden`, verify in Accessibility Tree
- MUST: Icon-only buttons have descriptive `aria-label`
- MUST: Prefer native semantics before ARIA
- SHOULD: Right-clicking the nav logo surfaces brand assets
- MUST: Use non-breaking spaces: `10\u00A0MB`, `⌘\u00A0+\u00A0K`, `Vercel\u00A0SDK`

## Performance

- SHOULD: Test iOS Low Power Mode and Safari
- MUST: Measure reliably; profile with CPU/network throttling
- MUST: Track and minimize re-renders; batch layout reads/writes
- MUST: Mutations <500 ms; virtualize large lists
- MUST: Preload above-the-fold images; lazy-load the rest
- MUST: Prevent CLS from images (explicit dimensions or reserved space)

## Design

- SHOULD: Layered shadows (ambient + direct); crisp edges via semi-transparent borders
- SHOULD: Nested radii: child ≤ parent; concentric
- SHOULD: Hue consistency: tint borders/shadows/text toward bg hue
- MUST: Accessible charts; meet contrast (prefer APCA)
- MUST: Increase contrast on `:hover/:active/:focus`
- SHOULD: Match browser UI to bg; avoid gradient banding
