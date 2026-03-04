# Froniqo — Design Principles, Motion System & Quality Standards

> Froniqo's visual identity is: **precise, trustworthy, forward-moving**.
> Design decisions should feel like a expert consultant — confident, clear, never
> showy. Motion is purposeful. Depth is structural, not decorative.
> This file defines the specific values, easing curves, and quality standards
> that translate that identity into code.

---

## 1. Froniqo Brand Identity in Design Decisions

### The Brand Personality Test

Before any design choice, test it against these three:
- **Precise** — Is every element sized, spaced, and positioned deliberately?
- **Trustworthy** — Does this look like something a serious business would build?
- **Forward-moving** — Does the layout guide the eye with purpose?

If a design element fails any of these, reconsider it.

### What Froniqo Design Is NOT

- Playful, rounded, pastel, bubbly — that is not this brand
- Dark and neon — Froniqo's dark mode is deep navy, not black with glows
- Feature-heavy and complex — Froniqo communicates clarity, not feature density
- Generic SaaS — the AI-slop template of hero→features→testimonials→CTA is banned

---

## 2. Anti-AI-Slop Directive (Froniqo-Specific)

These patterns are incompatible with Froniqo's brand identity and are **banned**:

### Visual Patterns — Banned for Froniqo
- Purple or indigo as a substitute for Froniqo's navy — `--raw-navy-900` (#072A52) is the primary color
- Orange gradients (`--raw-orange-400`) used as backgrounds — it is an accent only
- Glassmorphism blur effects — inconsistent with Froniqo's clean surfaces
- Gradient text on headings — Froniqo text is solid `--color-foreground` or `--color-brand`
- Three-column "benefits" icon grids as the only section format
- Blob SVG shapes or mesh gradients as background texture
- Floating card stacks with identical shadows everywhere

### Typography Patterns — Banned for Froniqo
- Inter at random weights with no hierarchy (despite Inter being Froniqo's font,
  it must be used with deliberate weight contrast, not uniformly)
- Every heading at `font-weight: 700` — Froniqo uses `600` for most headings,
  `700` reserved for hero display text only
- Uppercase tracking used as personality substitute — use sparingly, headlines only

### Motion Patterns — Banned for Froniqo
- Playful spring/bounce animations — Froniqo uses crisp, professional motion
- Stagger animations on every page section
- Looping badge or counter animations
- `ease-in-out` as the default — use `--ease-crisp` or `--ease-standard`

### What Froniqo Design Looks Like Instead
- Navy surfaces with clean white or sky-blue accents
- Orange used exactly once per screen — for the primary CTA or key metric
- Aqua (`--raw-aqua-400`) used in dark mode as the brand indicator
- Generous white space with tight typographic hierarchy
- Motion that is crisp, fast, and goes unnoticed because it feels natural
- Cards with subtle navy-tinted shadows, not pure black drop shadows

---

## 3. Motion System — Froniqo Values

Froniqo's motion personality is **crisp and purposeful**. Animations are fast,
settle cleanly, and never bounce. This reflects the brand's precision and confidence.

### Motion Tokens

Add these to `references/tokens.md` `:root` block or define inline per component:

```css
:root {
  /* ---- FRONIQO MOTION SYSTEM ---- */

  /* Duration scale */
  --duration-instant:   80ms;   /* Toggle, checkbox, button press */
  --duration-fast:     120ms;   /* Tooltip, hover state, icon swap */
  --duration-standard: 200ms;   /* Drawer, dropdown, tab switch */
  --duration-emphasis: 280ms;   /* Modal open, sheet expand, notification */
  --duration-scene:    450ms;   /* Page transition, major layout reveal */

  /* Froniqo easing — crisp, professional, no bounce */
  --ease-froniqo-enter:    cubic-bezier(0.0, 0.0, 0.2, 1.0);
  --ease-froniqo-exit:     cubic-bezier(0.4, 0.0, 1.0, 1.0);
  --ease-froniqo-standard: cubic-bezier(0.4, 0.0, 0.2, 1.0);
  --ease-froniqo-crisp:    cubic-bezier(0.16, 1.0, 0.3, 1.0);

  /* 3D depth */
  --perspective-subtle:   1200px;
  --perspective-standard:  900px;
  --perspective-dramatic:  600px;
}
```

### Easing Usage

| Situation | Easing | Duration |
|---|---|---|
| Button hover/press | `--ease-froniqo-crisp` | 120ms |
| Dropdown/menu open | `--ease-froniqo-enter` | 200ms |
| Dropdown/menu close | `--ease-froniqo-exit` | 150ms |
| Modal open | `--ease-froniqo-crisp` | 280ms |
| Modal close | `--ease-froniqo-exit` | 180ms |
| Tab / page switch | `--ease-froniqo-standard` | 200ms |
| Notification enter | `--ease-froniqo-enter` | 280ms |
| Notification exit | `--ease-froniqo-exit` | 200ms |
| Skeleton to content | `--ease-froniqo-crisp` | 300ms |
| Card hover lift | `--ease-froniqo-crisp` | 160ms |

### Spring Parameters (for Motion/Framer Motion)

```js
// Froniqo standard — all UI transitions
const froniqoSpring = { type: 'spring', stiffness: 380, damping: 38, mass: 1 };

// Froniqo emphasis — modal, sheet, large panel
const froniqoEmphasis = { type: 'spring', stiffness: 280, damping: 30, mass: 1 };

// Froniqo micro — button, toggle, badge
const froniqoMicro = { type: 'spring', stiffness: 500, damping: 48, mass: 0.8 };
```

---

## 4. Froniqo Motion Patterns

### Card Hover

Froniqo cards lift subtly on hover — no dramatic pop, no rotation. The shadow
deepens to simulate rising off the surface.

```css
.card {
  transform: translateY(0) translateZ(0);
  box-shadow: var(--shadow-sm);
  transition:
    transform   160ms var(--ease-froniqo-crisp),
    box-shadow  160ms var(--ease-froniqo-crisp);
}

.card:hover {
  transform: translateY(-3px) translateZ(0);
  box-shadow: var(--shadow-md);
}

@media (prefers-reduced-motion: reduce) {
  .card { transition: box-shadow 160ms var(--ease-froniqo-crisp); }
  .card:hover { transform: none; box-shadow: var(--shadow-md); }
}
```

### Button States

```css
.btn-primary {
  background-color: var(--color-brand);
  transition:
    background-color 120ms var(--ease-froniqo-crisp),
    box-shadow       120ms var(--ease-froniqo-crisp),
    transform         80ms var(--ease-froniqo-crisp);
}

.btn-primary:hover  { background-color: var(--color-brand-secondary); }
.btn-primary:active { transform: scale(0.98); }
.btn-primary:focus-visible { box-shadow: var(--shadow-focus); }

@media (prefers-reduced-motion: reduce) {
  .btn-primary { transition: background-color 120ms var(--ease-froniqo-crisp); }
  .btn-primary:active { transform: none; }
}
```

### Notification / Toast Entry

Froniqo notifications slide in from the right and drop into position. They do
not bounce.

```css
@keyframes froniqo-toast-enter {
  from {
    opacity: 0;
    transform: translateX(24px) translateY(0);
  }
  to {
    opacity: 1;
    transform: translateX(0) translateY(0);
  }
}

@keyframes froniqo-toast-exit {
  from { opacity: 1; transform: translateX(0); }
  to   { opacity: 0; transform: translateX(24px); }
}

.toast-enter {
  animation: froniqo-toast-enter 280ms var(--ease-froniqo-enter) forwards;
}
.toast-exit {
  animation: froniqo-toast-exit 200ms var(--ease-froniqo-exit) forwards;
}

@media (prefers-reduced-motion: reduce) {
  .toast-enter { animation: none; opacity: 1; }
  .toast-exit  { animation: none; opacity: 0; }
}
```

### Page / Section Reveal

One coordinated entrance per section, not individual element animations.

```css
@keyframes froniqo-reveal {
  from { opacity: 0; transform: translateY(12px); }
  to   { opacity: 1; transform: translateY(0); }
}

.section-content {
  animation: froniqo-reveal 450ms var(--ease-froniqo-enter) both;
}

/* Staggered children — max 4 items, 50ms apart */
.stat-item:nth-child(1) { animation-delay: 0ms; }
.stat-item:nth-child(2) { animation-delay: 50ms; }
.stat-item:nth-child(3) { animation-delay: 100ms; }
.stat-item:nth-child(4) { animation-delay: 150ms; }

@media (prefers-reduced-motion: reduce) {
  .section-content, .stat-item { animation: none; }
}
```

---

## 5. Froniqo 3D Depth System

Froniqo uses 3D to suggest the physical weight and solidity of its product —
particularly on marketing pages and product screenshots. It is never gimmicky.

### Perspective Values for Froniqo

```css
/* Product screenshots / hero images — standard Froniqo treatment */
.product-screenshot {
  transform: perspective(var(--perspective-standard)) rotateX(6deg) rotateY(-2deg);
  box-shadow:
    0 32px 64px -16px rgba(7, 42, 82, 0.20),   /* Navy-tinted ambient */
    0 8px  24px  -8px rgba(7, 42, 82, 0.14);    /* Sharper directional */
  border-radius: var(--radius-lg);
  transition: transform 400ms var(--ease-froniqo-crisp),
              box-shadow 400ms var(--ease-froniqo-crisp);
}

.product-screenshot:hover {
  transform: perspective(var(--perspective-standard)) rotateX(2deg) rotateY(-1deg) translateZ(8px);
  box-shadow:
    0 48px 80px -20px rgba(7, 42, 82, 0.24),
    0 12px 32px -8px  rgba(7, 42, 82, 0.18);
}
```

### Froniqo Card Tilt (Interactive 3D)

```css
/* Parent establishes the 3D scene */
.card-scene {
  perspective: var(--perspective-subtle); /* 1200px — very subtle */
  perspective-origin: 50% 40%;
}

.card-3d {
  transform-style: preserve-3d;
  backface-visibility: hidden;
  transition: transform 200ms var(--ease-froniqo-crisp);
  /* JS will set --tilt-x and --tilt-y via CSS custom properties */
}

/* JS-driven tilt via CSS variables — max 8 degrees */
.card-3d[data-tilt] {
  transform: perspective(900px)
             rotateX(calc(var(--tilt-x, 0) * 1deg))
             rotateY(calc(var(--tilt-y, 0) * 1deg))
             translateZ(4px);
}
```

### Froniqo Shadow Palette (Navy-Tinted)

All Froniqo shadows use the brand navy (`#072A52`) as the shadow color,
not pure black. This makes shadows feel integrated rather than pasted on.

```css
/* These are already defined in tokens.md — reference them only */
--shadow-sm:    0 1px 2px rgba(7, 42, 82, 0.06);
--shadow-md:    0 4px 12px rgba(7, 42, 82, 0.10);
--shadow-lg:    0 8px 24px rgba(7, 42, 82, 0.14);

/* Extended: two-layer for elevated components */
--shadow-elevated:
  0 8px 32px -8px  rgba(7, 42, 82, 0.16),
  0 2px 8px  -2px  rgba(7, 42, 82, 0.10);

/* Focus ring — orange in light, aqua in dark */
--shadow-focus: 0 0 0 3px var(--color-ring);
```

---

## 6. Typography Motion

Froniqo text does not animate character by character. It does not have
typewriter effects. Body text does not animate at all. These rules:

- **Hero headings** may have a single fade-in entrance on page load — once, not looped
- **Data values / counters** may count up on first appearance — once, not looped
- **Body text** does not animate — ever
- **Navigation** never animates text; only the container moves

```css
/* ✅ Acceptable: hero heading entrance */
.hero-heading {
  animation: froniqo-reveal 500ms var(--ease-froniqo-enter) both;
}

/* ❌ Never for Froniqo */
/* Typewriter effect on any text */
/* Letter-by-letter animation */
/* Text gradient animation (shifting colors) */
/* Hover color change on body text */
```

---

## 7. Froniqo Dark Mode Motion

Dark mode uses `--raw-aqua-400` as the brand color and ring color.
Motion values do not change between light and dark mode — same durations,
same easing. Only color values change (handled by token aliases automatically).

The one exception: shadows in dark mode use pure black tints, not navy.
This is already handled in `tokens.md`.

---

## 8. Performance Standards

### Compositor-Only — Mandatory

Every Froniqo animation must be compositor-only:

```css
/* ✅ Froniqo-approved animated properties */
transform: translate*, scale*, rotate*, perspective*
opacity

/* ❌ Never animate for Froniqo */
width, height, top, left, right, bottom — triggers layout
background-color of complex elements — prefer opacity overlay
box-shadow on very frequent interactions — use transform instead
```

### Loading Skeleton Standard

Froniqo skeletons use a shimmer animation that is subtle and professional,
not a harsh pulsing glow.

```css
@keyframes froniqo-shimmer {
  0%   { transform: translateX(-100%); }
  100% { transform: translateX(200%); }
}

.skeleton {
  background-color: var(--color-background-muted);
  border-radius: var(--radius-md);
  overflow: hidden;
  position: relative;
}

.skeleton::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(
    90deg,
    transparent 0%,
    rgba(255,255,255,0.15) 50%,
    transparent 100%
  );
  animation: froniqo-shimmer 1.6s ease infinite;
}

@media (prefers-reduced-motion: reduce) {
  .skeleton::after { animation: none; }
}
```

---

## 9. Design Quality Checklist — Froniqo

Before shipping any Froniqo output:

**Brand Identity:**
- [ ] Navy (`--color-brand`) is the dominant brand color — not orange, not purple
- [ ] Orange (`--color-accent`) appears at most once per screen as a CTA or key metric
- [ ] Aqua appears only in dark mode contexts or as secondary indicator
- [ ] Font is Inter — no decorative or display typefaces
- [ ] Heading hierarchy uses weight and size contrast, not color variation

**Anti-Slop:**
- [ ] No purple/indigo anywhere
- [ ] No gradient text on headings
- [ ] No glassmorphism
- [ ] No three-column icon grids as the only feature format
- [ ] No looping animations

**Motion:**
- [ ] All transitions use Froniqo easing tokens (`--ease-froniqo-*`)
- [ ] No bounce in any animation — stiffness ≥ 280, damping ≥ 30
- [ ] `prefers-reduced-motion` handled for every animation
- [ ] Only `transform` and `opacity` animated

**3D & Shadows:**
- [ ] Perspective ≥ 600px — no distortion
- [ ] Max tilt angle ≤ 10 degrees
- [ ] Shadows use navy tint in light mode, black tint in dark mode
- [ ] `backface-visibility: hidden` on all flip animations

**Tokens:**
- [ ] Zero hardcoded values — everything is `var(--token-name)`
- [ ] No `raw-*` tokens used in components (semantic layer only)
