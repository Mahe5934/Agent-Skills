# Design Principles — Motion, 3D, Transitions & Quality Standards

> This file applies to every brand. It defines how to move, how to add depth, and
> how to maintain multi-dollar quality. These are not suggestions — they are the
> difference between design that communicates and design that decorates.

---

## 1. Anti-AI-Slop: The Quality Floor

Before any design decision, ask: **"Is this choice a statistical average or an
intentional decision?"** If you cannot articulate *why* you made a choice, it
is probably the AI default. Default choices produce default-looking output.

### The AI Slop Signature (recognize and reject)

**Layout slop:**
- Hero → 3-col features → testimonials → CTA → footer (the cargo-cult template)
- Cards with identical structure, identical shadows, identical spacing
- Grids of three. Always three. Never two, never five.

**Visual slop:**
- Purple, indigo, or violet used as the primary brand color without brand mandate
- Gradient text on headings (`background-clip: text`) as personality
- Glassmorphism blurs as aesthetic rather than function
- Floating cards with `box-shadow: 0 4px 24px rgba(0,0,0,0.1)` everywhere
- Blob SVG shapes as background "texture"
- Neon glow effects on dark backgrounds as default dark mode treatment

**Motion slop:**
- `transition: all 0.3s ease` on every interactive element
- AOS (animate on scroll) entrance on every section
- Staggered fade-in on every list
- Perpetually looping animations on badges or stats

**Typography slop:**
- Inter at every weight with no considered hierarchy
- All headings bold, all body regular — no contrast, no rhythm
- Uppercase `letter-spacing: 0.1em` as substitute for design hierarchy
- Font pairings that are identical to every other SaaS site

### The Standard to Hit Instead

Great design products (Linear, Stripe, Vercel, Notion) share these qualities:
- Every element has a **reason to exist** and a **reason for its size**
- Motion communicates, it does not perform
- Color directs attention to one or two things per screen
- Typography creates hierarchy through **contrast** — size OR weight OR style,
  not all simultaneously
- Spacing is generous and creates breathing room, not claustrophobia
- The whole reads as a system, not assembled parts

---

## 2. Motion Philosophy

### The Fundamental Rule
**Motion must earn its place.** Before adding any animation, answer:
- What information does this motion communicate?
- What would be lost if this motion were removed?

If the answer is "nothing" — remove it. Decoration is noise.

### When Motion Is Justified
1. **State change** — an element changing from one state to another
   (button loading, toggle switching, panel expanding)
2. **Spatial context** — helping the user understand where something came from
   or went to (modal opening, drawer sliding, navigation transition)
3. **Feedback** — confirming that an action was received
   (button press, form submit, item delete)
4. **Emphasis** — drawing attention to something important, once
   (error notification, success toast, badge pulse — played once, not looped)

### What Motion Is NOT For
- Making the page "feel alive" with perpetual movement
- Masking loading time with distraction
- Demonstrating technical capability
- Adding personality to an otherwise personality-free design

---

## 3. The Motion System

### Duration Scale

| Name | Duration | Use |
|---|---|---|
| `--duration-instant` | 80ms | Micro-interactions: checkbox, toggle, button press |
| `--duration-fast` | 120ms | Tooltip show/hide, hover state changes |
| `--duration-standard` | 200ms | Most UI transitions: drawer, dropdown, tab |
| `--duration-emphasis` | 300ms | Modal open, sheet expand, notification enter |
| `--duration-scene` | 500ms | Page transitions, major layout shifts |
| `--duration-slow` | 700ms | Onboarding, empty-state illustration |

**Rule:** When in doubt, go faster. Slow animations feel sluggish in real use.
What feels elegant in isolation feels slow after the tenth interaction.

### Easing Catalog

Never use `ease-in-out` as a default. It is not a design decision — it is the
browser's default non-decision.

```css
/* ENTER — elements appearing, expanding, opening */
--ease-enter:  cubic-bezier(0.0, 0.0, 0.2, 1.0);
/* Starts fast, decelerates to rest. Like catching something. */

/* EXIT — elements disappearing, collapsing, closing */
--ease-exit:   cubic-bezier(0.4, 0.0, 1.0, 1.0);
/* Starts slow, accelerates away. Like releasing something. */

/* STANDARD — elements moving from A to B in the same context */
--ease-standard: cubic-bezier(0.4, 0.0, 0.2, 1.0);
/* Material Design's "standard easing". Balanced, not neutral. */

/* SPRING — tactile, physical response to direct user input */
--ease-spring:  cubic-bezier(0.34, 1.56, 0.64, 1.0);
/* Slight overshoot then settles. Use for drag release, selection. */

/* CRISP — snappy, professional. No bounce, high confidence. */
--ease-crisp:   cubic-bezier(0.16, 1.0, 0.3, 1.0);
/* Fast start, smooth settle. Best for enterprise/professional brands. */

/* GENTLE — soft, unhurried. For onboarding, marketing, storytelling. */
--ease-gentle:  cubic-bezier(0.25, 0.46, 0.45, 0.94);
```

**Match easing to brand personality:**
- Enterprise / professional tool → `--ease-crisp` or `--ease-standard`
- Consumer / social / playful → `--ease-spring`
- Marketing / editorial → `--ease-gentle` with longer durations
- Data / dashboard / utility → `--ease-enter` / `--ease-exit` (enter/exit split)

### Physics-Based Motion (Spring System)

For JavaScript-driven animations (Framer Motion, Motion library), use spring
physics instead of duration + easing. Spring parameters:

```js
// Crisp / professional UI response
{ type: 'spring', stiffness: 400, damping: 40, mass: 1 }

// Standard UI — modals, drawers, panels
{ type: 'spring', stiffness: 280, damping: 32, mass: 1 }

// Gentle / onboarding
{ type: 'spring', stiffness: 180, damping: 24, mass: 1 }

// Bouncy / consumer / playful
{ type: 'spring', stiffness: 200, damping: 18, mass: 1 }

// Drag-release / card throw
{ type: 'spring', stiffness: 150, damping: 20, mass: 1 }
```

**Spring parameters explained:**
- **Stiffness**: How strongly the spring pulls back. Higher = snappier.
- **Damping**: How quickly oscillation fades. Higher = less bounce.
- **Mass**: Perceived weight of the element. Higher = more inertia.

### Choreography Rules

When multiple elements animate together:

1. **Never animate everything simultaneously** — stagger reveals to create hierarchy
2. **Stagger budget: 30–60ms between items** — more than 80ms feels broken
3. **Lead with the most important element** — it anchors the rest
4. **Maximum 4–6 animated items** in a sequence — more is chaos
5. **Exit animations should be faster** than entrance animations (~60% of enter duration)

```css
/* Example stagger */
.item:nth-child(1) { animation-delay: 0ms; }
.item:nth-child(2) { animation-delay: 40ms; }
.item:nth-child(3) { animation-delay: 80ms; }
.item:nth-child(4) { animation-delay: 120ms; }
/* Stop here. Four items is usually enough. */
```

---

## 4. Performance — Non-Negotiable

### GPU-Only Animation Rule

**Only animate `transform` and `opacity`.** Everything else causes reflow or repaint.

```css
/* ✅ GPU-accelerated — compositor only */
transform: translateX(), translateY(), translateZ()
transform: scale(), rotate()
opacity: 0 to 1

/* ❌ Causes reflow — never animate these */
width, height, padding, margin, top, left, right, bottom
font-size, line-height
border-width
```

### CSS Before JavaScript

Preference order for animation implementation:
1. **CSS transitions / keyframes** — zero JavaScript, composited by browser
2. **Web Animations API** — when you need JS control without a library
3. **Motion library** (`motion/react`) — when spring physics are required
4. **Never GSAP** for standard UI — overkill, heavy, unnecessary

### will-change Discipline

`will-change: transform` promotes an element to its own GPU layer. Use it
**only immediately before** an animation, and remove it immediately after.

```css
/* ✅ Applied only when needed */
.modal { transition: transform 200ms var(--ease-enter); }
.modal.is-opening { will-change: transform; }

/* ❌ Applied everywhere as a "performance boost" — it backfires */
* { will-change: transform; } /* DO NOT DO THIS */
```

### Never `transition: all`

```css
/* ❌ Animates every changing property — causes layout jank */
.button { transition: all 0.2s ease; }

/* ✅ Explicit properties only */
.button { transition: background-color 120ms var(--ease-standard),
                      box-shadow 120ms var(--ease-standard),
                      transform 80ms var(--ease-crisp); }
```

---

## 5. Accessibility — Mandatory

### prefers-reduced-motion

Every animation and transition must have a reduced-motion variant.
This is not optional. It is a legal and ethical requirement in many contexts.

```css
/* Base animation */
.card {
  transition: transform 200ms var(--ease-crisp);
}
.card:hover {
  transform: translateY(-4px);
}

/* Reduced motion — preserve functional feedback, remove decoration */
@media (prefers-reduced-motion: reduce) {
  .card {
    transition: none;
  }
  .card:hover {
    transform: none;
    /* If hover state matters, show it differently: */
    box-shadow: var(--shadow-md);
  }
}
```

**Rule:** For purely decorative motion (entrance fades, scroll parallax,
ambient loops), disable entirely. For functional motion (loading states,
state change confirmation), keep it but remove the spatial movement.

### Interruptible Animations

Every animation triggered by user input must be immediately cancellable
by further user input. Do not lock the UI during animations.

```css
/* ✅ CSS transitions are interruptible by default */
.menu { transition: opacity 200ms var(--ease-exit); }

/* ❌ JavaScript animations that block interaction */
/* Never use setTimeout to re-enable buttons after animations */
```

---

## 6. Three-Dimensional Depth

### When to Use 3D

3D CSS transforms serve one purpose in UI: **suggesting depth and physicality**
to make interfaces feel grounded rather than flat. They are not spectacle.

**Appropriate uses:**
- Subtle card tilt on hover (max 8–10 degrees) to simulate real-world objects
- Product showcase / hero screenshots at perspective angle
- Flip transition between card faces (front/back content states)
- Scroll-driven parallax (shallow, max 20px depth difference)

**Inappropriate uses:**
- Rotating cubes as loading states
- Spinning logos
- Any 3D effect that takes focus away from content
- 3D effects on primary navigation or key CTAs

### Perspective Values

```css
/* Subtle depth — product screenshots, hero images, cards */
perspective: 1200px;  /* Barely perceptible depth, feels grounded */

/* Standard UI depth — modals popping forward, drawers */
perspective: 800px;   /* Visible depth, not dramatic */

/* Dramatic — marketing hero, product reveals */
perspective: 500px;   /* Strong depth effect, use sparingly */

/* Rule: Never below 400px for UI elements — it looks distorted */
```

### 3D System Setup

```css
/* Parent establishes the 3D space */
.scene {
  perspective: 1000px;
  perspective-origin: 50% 50%; /* Adjust for asymmetric layouts */
}

/* Children operate in 3D space */
.card {
  transform-style: preserve-3d;
  backface-visibility: hidden; /* Prevents back-face flicker */
  transition: transform 300ms var(--ease-crisp);
  will-change: transform; /* Applied only while animating */
}

/* Interactive tilt — subtle, max 10 degrees */
.card:hover {
  transform: perspective(1000px) rotateX(-4deg) rotateY(6deg) translateZ(8px);
}
```

### Layered Shadow — Simulating Real Light

Real objects cast two shadows: a soft ambient shadow (environmental light) and
a sharper directional shadow (point light source). Simulate both:

```css
/* Two-layer shadow system */
.card {
  box-shadow:
    /* Ambient: soft, large, low opacity */
    0 8px 32px -8px rgba(0, 0, 0, 0.12),
    /* Directional: sharper, smaller, medium opacity */
    0 2px 8px -2px rgba(0, 0, 0, 0.16);
}

/* Elevated state (hover / active) */
.card:hover {
  box-shadow:
    0 16px 48px -12px rgba(0, 0, 0, 0.18),
    0 4px 16px -4px rgba(0, 0, 0, 0.20);
}
```

**Rule:** Shadow color should pick up the surface's dominant hue.
On a navy surface, tint shadows navy. On white, use near-black.
Pure `rgba(0,0,0,x)` on saturated surfaces looks disconnected.

### CSS 3D Transform Order Matters

```css
/* Transform functions apply right to left */
/* This rotates first, THEN translates — different result than reversed */
transform: translateZ(20px) rotateY(10deg);

/* For interactive tilt on mouse move, always rotate on X and Y */
/* Use small angles — 8deg max for UI, 12deg max for marketing */
transform: perspective(1000px) rotateX(var(--tilt-x)) rotateY(var(--tilt-y));
```

### Cross-Browser SVG 3D Transforms

Safari historically has bugs with `transform-origin` on SVG elements.

```css
/* ✅ Correct pattern for SVG 3D animation */
svg g.animated-group {
  transform-box: fill-box;
  transform-origin: center;
  /* Apply transforms/animations here, not on <path> directly */
}
```

---

## 7. Transition Patterns — Component Level

### Presence Transitions (Enter / Exit)

```css
/* Element appearing */
@keyframes enter-up {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Element disappearing */
@keyframes exit-down {
  from { opacity: 1; transform: translateY(0); }
  to   { opacity: 0; transform: translateY(8px); }
}

/* Rule: Enter moves toward the user's focus (up, toward center)
         Exit moves away (down, away from center) */
```

### Directional Transitions (Spatial Awareness)

When an element slides in from one side, it should come from the direction
that makes spatial sense:

```css
/* Navigation going deeper → new content from right */
/* Navigating back → new content from left */
/* Opening a drawer → drawer from the edge it's associated with */
/* Tooltip → appears near the triggering element, not from center */
```

### Scale Transitions (Origin Matters)

```css
/* ✅ Modal scales from where it was triggered (or from center) */
.modal {
  transform-origin: center top; /* If triggered from top of screen */
  transform: scale(0.96);
  opacity: 0;
  transition: transform 200ms var(--ease-enter),
              opacity 200ms var(--ease-enter);
}

/* ❌ Never scale from corners — feels disconnected */
.modal { transform-origin: 0 0; } /* Do not do this */
```

---

## 8. Design Quality Checklist

Before shipping any designed artifact, verify:

**Visual:**
- [ ] No hardcoded values — everything is `var(--token-name)`
- [ ] Color is used to direct attention, not decorate
- [ ] Typography has contrast — not every heading at the same weight
- [ ] Spacing is deliberate — every gap has a reason from the spacing scale
- [ ] No AI slop patterns from the prohibited list

**Motion:**
- [ ] Every animation has a stated purpose
- [ ] Only `transform` and `opacity` are animated
- [ ] No `transition: all` anywhere
- [ ] `prefers-reduced-motion` variant exists for every animation
- [ ] Animations are interruptible

**3D:**
- [ ] Perspective value is ≥ 400px
- [ ] `backface-visibility: hidden` on all flip transitions
- [ ] Maximum tilt is ≤ 12 degrees
- [ ] `transform-style: preserve-3d` on parent containers

**Performance:**
- [ ] `will-change` is applied only immediately before animation, removed after
- [ ] No JS-driven layout animations (no animating width/height in JS)
- [ ] Stagger sequences have no more than 6 items and 40–60ms gaps

**Accessibility:**
- [ ] Focus rings are visible on all interactive elements
- [ ] Color alone is never the sole indicator of state
- [ ] Touch targets ≥ 44px on mobile
