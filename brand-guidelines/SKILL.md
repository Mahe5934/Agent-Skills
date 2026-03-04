---
name: brand-guidelines
description: >
  Generic brand system framework. Governs how to structure, token-ize, and apply
  any brand's design system to artifacts, components, and documents. Use this when
  no dedicated brand skill exists for the target brand. Covers token architecture,
  asset management, design principles, anti-AI-slop rules, motion, 3D, and transitions.
  Pair with frontend-design skill for spatial and layout direction.
license: Complete terms in LICENSE.txt
---

# Brand Guidelines — Generic Framework

> ⚠️ **Working on Froniqo?**
> Stop. Close this file. Load `froniqo-brand-guidelines` instead.
> That skill has all Froniqo tokens, assets, components, and design principles
> pre-filled and ready. This generic skill has no brand values and will produce
> placeholder output for Froniqo work.

---

## What This Skill Is

A **brand-agnostic architecture** for applying any brand's design system correctly.
It defines the rules, file structure, token system, and quality standards that apply
to every brand — regardless of their specific colors, fonts, or visual style.

Before using this skill, you must populate `references/tokens.md` with the target
brand's real values. The component specs and design principles work unchanged for
any brand once tokens are filled in.

---

## The One Rule That Overrides Everything Else

> **NEVER hardcode a color, spacing, radius, shadow, or typography value.**
>
> Every value traces back to `references/tokens.md`. That file is the single source
> of truth. Change it there, and the entire system updates automatically.
>
> **Forbidden everywhere except inside `tokens.md`:**
> - `color: #FF0000` → use `color: var(--color-accent)`
> - `border-radius: 8px` → use `border-radius: var(--radius-md)`
> - `padding: 16px` → use `padding: var(--space-4)`
> - `font-family: 'Helvetica'` inline → define in tokens, use `var(--font-sans)`

---

## Anti-AI-Slop Directive

> **Read this before producing any output. These are hard prohibitions, not suggestions.**

AI-generated design has a recognizable signature — a statistical average of every
Tailwind tutorial ever scraped from GitHub. It is instantly forgettable. Do not
produce it. The following patterns are **banned**:

### Banned Visual Patterns
- Purple or indigo gradients as a personality substitute — full stop
- Three-column icon grids as a feature section default
- Gradient text on every heading (or any heading, unless brand explicitly uses it)
- Glassmorphism `backdrop-filter: blur()` as decoration rather than function
- Floating cards with `box-shadow` stacked everywhere on the page
- Blob/mesh gradient backgrounds as a substitute for actual spatial thinking
- "Trusted by 1,000+ companies" logo rows as credibility theater
- Centered hero → CTA button → feature grid → testimonials → footer
  (the cargo-cult layout that every LLM defaults to)
- Rainbow gradients on borders, underlines, or buttons
- Neon glow on dark backgrounds unless the brand's identity specifically demands it

### Banned Motion Patterns
- Animation on every element as the page loads
- Perpetual looping animations on static UI (badges spinning, logos pulsing)
- `transition: all` — never, ever
- `ease-in-out` on everything as the default (it is not a design decision)
- Hover states that change layout (scale, padding, margins shifting)
- Animations that serve no informational purpose

### Banned Typography Patterns
- Inter everywhere with no typographic hierarchy (the AI default font)
- Every heading bolded at maximum weight
- Gradient text with `background-clip: text` on primary headings
- Uppercase tracking on everything (overused as a stand-in for design intent)

### What Good Looks Like Instead
- Brand tokens control all values; outputs feel cohesive, not assembled
- Motion has a job: it communicates state change, hierarchy, or spatial relationship
- One strong typographic decision (scale contrast, weight contrast, or style contrast)
  used deliberately — not all three simultaneously
- Depth created by light simulation (layered shadows, subtle gradients) not decoration
- Color used to direct attention to one or two focal points per screen
- Layouts break the expected grid deliberately, not accidentally

---

## Step 1 — Populate Tokens Before Anything Else

Open `references/tokens.md`. Every `[BRAND_*]` placeholder must be replaced with
real brand values before writing a single line of component code.

If brand values are not yet provided, ask for:
1. Primary and secondary brand colors (hex)
2. Accent / CTA color and its hover state
3. Background colors for light mode and dark mode
4. Font family (body and heading — may be the same)
5. Corner radius style (sharp / moderate / round)
6. Whether dark mode is required

**Do not invent values. Do not use purple as a default. Ask.**

---

## Step 2 — Load Reference Files on Demand

| Task | Files to read |
|---|---|
| Colors, spacing, radius, typography | `references/tokens.md` first, always |
| Building or styling a component | `references/components.md` |
| shadcn/ui project setup | `references/shadcn.md` |
| Motion, animation, 3D | `references/design-principles.md` |
| Full interface | All four |

---

## Step 3 — Bootstrap Every Output

Emit the complete `:root { }` / `.dark { }` token block from `references/tokens.md`
**once** at the top of every output. In CSS/HTML, in `:root`. In React/Next.js,
in `globals.css`. In an artifact, in a `<style>` tag.

After that block exists, every value in the output uses `var(--token-name)`. No exceptions.

---

## Step 4 — Motion, 3D, and Transitions

Read `references/design-principles.md` before adding any animation, transition,
or 3D effect. The key rules:

- Only animate `transform` and `opacity` — never layout properties
- Use physics-based spring curves, not `ease-in-out` defaults
- Every animation must have a purpose: state change, spatial context, or feedback
- `prefers-reduced-motion` support is mandatory, not optional
- 3D perspective is for **depth suggestion**, not spectacle
- Perspective values 800–1200px for UI, never below 400px
- Maximum tilt in interactive 3D: 10–12 degrees

---

## Step 5 — Asset Management Standards

When a brand provides logo and icon files, manage them under `assets/` using
these standards.

### Required Asset Set (every brand)

| File | Format | Size | Purpose |
|---|---|---|---|
| `logo.png` | PNG, RGBA | 1200px+ on long edge | Print / high-res |
| `logo-400.png` | PNG, RGBA | 400×400 | Standard web |
| `logo-80.png` | PNG, RGBA | 80×80 | Nav / inline |
| `favicon-96.png` | PNG, RGBA | 96×96 | Browser tab |
| `favicon.ico` | ICO | 48px + 32px | Legacy browsers |
| `apple-touch-icon.png` | PNG, RGB | 180×180 | iOS home screen |
| `icon-192.png` | PNG, RGBA | 192×192 | PWA (Android) |
| `icon-512.png` | PNG, RGBA | 512×512 | PWA splash |
| `og-image.png` | PNG, RGB | 1200×630 | Open Graph / social |

### File Format Rules

**PNG must be true PNG, not JPEG renamed .png.**
Run `file logo.png` — if it says `JPEG image data` it is broken and must be
re-exported or converted with Pillow: `img.save('logo.png', 'PNG')`.

**Circular logos on dark/colored backgrounds must have transparent backgrounds.**
A circular logo on a black square is not ready for web use. Strip the background:
```python
from PIL import Image, ImageDraw
img = Image.open('logo.png').convert('RGBA')
mask = Image.new('L', img.size, 0)
draw = ImageDraw.Draw(mask)
draw.ellipse((0, 0, *img.size), fill=255)
img.putalpha(mask)
img.save('logo-transparent.png', 'PNG')
```

**og-image must be RGB (not RGBA)** — social platforms do not support transparency.

### Optimization Targets

| File | Max size |
|---|---|
| `logo.png` (full res) | 400 KB |
| `logo-400.png` | 80 KB |
| `logo-80.png` | 15 KB |
| `favicon-96.png` | 20 KB |
| `icon-512.png` | 150 KB |
| `og-image.png` | 200 KB |

If sizes exceed these, use `optipng`, `pngquant`, or Pillow `optimize=True`.

### Logo Usage Rules (universal)
- Never recolor, stretch, skew, or add effects to the logo
- Maintain clear space of at least half the logo width on all four sides
- Never place on a surface where contrast is insufficient
- Never use the low-resolution variant where the high-res one fits

---

## Step 6 — Pair with frontend-design Skill

This skill governs *what values* to use.
`frontend-design` governs *how to compose* — layout, spatial rhythm, visual hierarchy.
Load both for full interfaces.

---

## Adapting for a New Brand

1. Duplicate this folder → rename `[brand-name]-brand-guidelines`
2. Replace all `[BRAND_*]` in `references/tokens.md`
3. Collect and process logo/icon assets into `assets/` per Step 5
4. Update `references/shadcn.md` HSL values for the new palette
5. Update `name` and `description` in this file's YAML frontmatter
6. Delete this "Adapting" section
7. Keep `references/design-principles.md` — it applies to every brand

---

## File Structure

```
brand-guidelines/
├── SKILL.md                         ← you are here
├── LICENSE.txt
└── references/
    ├── tokens.md                    ← single source of truth — populate [BRAND_*] first
    ├── components.md                ← component specs — brand-agnostic, var() only
    ├── shadcn.md                    ← shadcn/ui globals.css + tailwind config mapping
    └── design-principles.md         ← motion, 3D, transitions, anti-AI-slop
```
