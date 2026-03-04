---
name: froniqo-brand-guidelines
description: >
  Applies Froniqo's complete design system to any artifact, component, or document.
  Use this skill whenever anything involves Froniqo's visual identity — React components,
  HTML/CSS layouts, shadcn/ui theming, presentations, marketing pages, or any UI output.
  Contains all Froniqo tokens, brand assets, motion system, design principles, and
  anti-AI-slop standards. Pair with frontend-design skill for layout and spatial direction.
---

# Froniqo Brand Guidelines

> ✅ **This is the correct skill for all Froniqo work.**
> If you arrived here from `brand-guidelines` — you are now in the right place.
> `brand-guidelines` is the generic template; this file contains Froniqo's actual values.

---

## Froniqo's Design Identity

**Precise. Trustworthy. Forward-moving.**

Every decision — color, spacing, motion, type weight — must pass this test:
does it reinforce a professional, capable, reliable product? If it feels playful,
generic, experimental, or decorative without purpose, it is wrong for Froniqo.

The tagline is *"Your Partner for Business Growth."* The design must feel like
a partner — substantive, confident, and focused on outcomes, not aesthetics.

---

## The One Rule That Overrides Everything Else

> **NEVER hardcode a color, spacing, radius, shadow, or typography value.**
>
> Every value traces back to `references/tokens.md`. That is the single source of truth.
>
> **Forbidden everywhere except inside `tokens.md`:**
> - `color: #072A52` → use `color: var(--color-brand)`
> - `color: #FF8A3D` → use `color: var(--color-accent)`
> - `border-radius: 0.625rem` → use `border-radius: var(--radius-lg)`
> - `padding: 16px` → use `padding: var(--space-4)`
> - `font-family: 'Inter'` inline → use `var(--font-sans)`

---

## Anti-AI-Slop Directive

> These patterns are incompatible with Froniqo's brand and are **hard-banned**.

**Never produce for Froniqo:**
- Purple, indigo, or violet — Froniqo's primary is navy (`#072A52`), not purple
- Orange gradients as backgrounds — `--color-accent` is a CTA/highlight only
- Gradient text on headings — Froniqo headings are solid `--color-foreground` or `--color-brand`
- Glassmorphism blur effects (`backdrop-filter: blur`) as decoration
- Three-column icon grids as the only section format
- Blob/mesh gradient backgrounds as personality substitute
- Floating cards with identical shadows scattered everywhere
- `transition: all` — never
- `ease-in-out` as the default easing — use Froniqo easing tokens
- Bounce or spring animations — Froniqo motion is crisp, not playful
- Looping animations on badges, stats, or counters
- Stagger entrance animations on every section

Read `references/design-principles.md` for the complete catalogue and what to do instead.

---

## Step 1 — Read Reference Files

Froniqo's tokens are pre-populated. Read the relevant files before starting:

| Task | Read |
|---|---|
| Any color, spacing, radius, typography | `references/tokens.md` first, always |
| Building or styling a component | `references/components.md` |
| shadcn/ui project setup | `references/shadcn.md` |
| Any animation, motion, or 3D | `references/design-principles.md` |
| Full interface build | All four |

---

## Step 2 — Bootstrap Every Output

Emit the complete `:root { }` / `.dark { }` token block from `references/tokens.md`
**once** at the top of every output:

- CSS/HTML → in `:root { }`
- React/Next.js → in `globals.css`
- Artifact → in a `<style>` tag
- Tailwind project → via `tailwind.config.ts` from `references/shadcn.md`

After that block exists, every value uses `var(--token-name)`. Zero exceptions.

---

## Step 3 — Token Architecture

Froniqo's token system has three layers. Always consume from the outermost layer:

```
Layer 1 — Raw palette (hex values, defined once)
  --raw-navy-900: #072A52
  --raw-orange-400: #FF8A3D
  → Never referenced in components

Layer 2 — Semantic tokens (light-* / dark-*)
  --light-primary-brand: var(--raw-navy-900)
  --dark-primary-brand: var(--raw-aqua-400)
  → Never referenced in components

Layer 3 — Active aliases (what components use)
  --color-brand: var(--light-primary-brand)   ← points to layer 2
  .dark --color-brand: var(--dark-primary-brand) ← auto-switches in dark mode
  → ✅ Use these. Always. Only.
```

Dark mode works automatically — components written once using `var(--color-*)` tokens
render correctly in both modes without any changes.

---

## Step 4 — Froniqo Color Usage Rules

| Token | Light mode | Dark mode | When to use |
|---|---|---|---|
| `--color-brand` | Navy `#072A52` | Aqua `#27A7D7` | Primary brand text, headings, logo |
| `--color-accent` | Orange `#FF8A3D` | Orange `#FF8A3D` | Primary CTA, one key metric per screen |
| `--color-background` | White | Deep navy | Page / card background |
| `--color-foreground` | Navy | White | Body text |
| `--color-ring` | Orange | Aqua | Focus rings |

**Orange rule:** Use `--color-accent` at most **once** as a dominant element per screen.
It is Froniqo's attention-directing color — diluting it by using it everywhere destroys
its function. The orange dot on the logo is one element. Keep that discipline.

---

## Step 5 — Typography Rules

Froniqo uses **Inter exclusively**. No other typeface.

The hierarchy is created through **weight and size contrast**, not color variation:

```
Display / Hero heading: var(--text-4xl), var(--font-bold) [700]
Section heading (H2):   var(--text-3xl), var(--font-semibold) [600]
Subheading (H3):        var(--text-xl),  var(--font-semibold) [600]
Body:                   var(--text-base),var(--font-normal)   [400]
Caption / label:        var(--text-sm),  var(--font-medium)   [500]
Overline / badge:       var(--text-xs),  var(--font-medium)   [500], uppercase
```

**Forbidden:**
- `font-weight: 700` on H2 and below (reserved for display only)
- Gradient text on any heading
- More than two weights in a single component
- Any font other than Inter

---

## Step 6 — Motion & Animation

Read `references/design-principles.md` section 3–5 for complete Froniqo motion tokens
and patterns. Key rules:

- Froniqo motion is **crisp** — `--ease-froniqo-crisp: cubic-bezier(0.16, 1.0, 0.3, 1.0)`
- No bounce, no spring overshoot — stiffness ≥ 280, damping ≥ 30 if using JS springs
- Only `transform` and `opacity` may be animated
- `prefers-reduced-motion` is mandatory for every animation
- Card hover: `translateY(-3px)` — subtle lift, not dramatic pop
- Notifications: slide from right, settle cleanly, no bounce

---

## Step 7 — 3D & Depth

Read `references/design-principles.md` section 5 for complete 3D patterns.

- Product screenshots: `perspective(900px) rotateX(6deg) rotateY(-2deg)`
- Interactive card tilt: max 8 degrees, perspective 1200px
- Shadows: always navy-tinted (`rgba(7, 42, 82, x)`) in light mode, black-tinted in dark mode
- Two-layer shadow system: ambient + directional
- `backface-visibility: hidden` on all flip animations

---

## Step 8 — Logo Assets

All logo files are in `assets/`. Use them as-is — never recolor, stretch, crop, or modify.

| File | Size | Use case |
|---|---|---|
| `assets/logo.png` | 1600×1600, RGBA | Print, high-res exports |
| `assets/logo-400.png` | 400×400, RGBA | Standard web hero, cards |
| `assets/logo-80.png` | 80×80, RGBA | Navbar, inline UI |
| `assets/favicon-96.png` | 96×96, RGBA | Browser favicon |
| `assets/apple-touch-icon.png` | 180×180, RGBA | iOS home screen |
| `assets/icon-192.png` | 192×192, RGBA | Android PWA |
| `assets/icon-512.png` | 512×512, RGBA | PWA splash |
| `assets/favicon.ico` | 48+32px | Legacy browsers |
| `assets/og-image.png` | 799×250, RGB | Open Graph / social |

All PNGs are RGBA with transparent backgrounds. The circular logo sits cleanly on any
surface — light or dark — without a bounding box artifact.

**Logo placement rules:**
- Clear space: minimum half the logo width on all sides
- Permitted backgrounds: `--color-background` (light or dark)
- Never on `--color-accent` (orange) — insufficient contrast
- Never invert, add glow, or modify in any way

---

## Step 9 — shadcn/ui Projects

For shadcn/ui integration, read `references/shadcn.md` in full. It contains:
- Complete `globals.css` with HSL values mapped from Froniqo's hex palette
- Full `tailwind.config.ts` extending all Froniqo tokens
- Traceability table mapping every shadcn variable to its Froniqo token

---

## Step 10 — Pair with frontend-design Skill

This skill governs **what values** to use.
`frontend-design` governs **how to compose** — layout, spatial rhythm, visual hierarchy,
grid-breaking, asymmetry, generous negative space.

Load both for any full interface. Let them reinforce each other:
- `froniqo-brand-guidelines` provides the token system and quality standards
- `frontend-design` provides the compositional and spatial intelligence

---

## File Structure

```
froniqo-brand-guidelines/
├── SKILL.md                         ← you are here
├── LICENSE.txt
├── assets/
│   ├── logo.png                     ← 1600×1600, RGBA (print)
│   ├── logo-400.png                 ← 400×400, RGBA (web)
│   ├── logo-80.png                  ← 80×80, RGBA (nav)
│   ├── favicon-96.png               ← 96×96, RGBA
│   ├── favicon.ico                  ← legacy .ico
│   ├── apple-touch-icon.png         ← 180×180, RGBA
│   ├── icon-192.png                 ← 192×192, RGBA
│   ├── icon-512.png                 ← 512×512, RGBA
│   └── og-image.png                 ← 799×250, RGB
└── references/
    ├── tokens.md                    ← single source of truth (all Froniqo values pre-filled)
    ├── components.md                ← Froniqo component specs (var() only)
    ├── shadcn.md                    ← complete shadcn/ui + tailwind integration
    └── design-principles.md        ← motion system, 3D, anti-slop, quality checklist
```
