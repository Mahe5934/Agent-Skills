# Brand Design Tokens — Single Source of Truth

> This file is the **only place** raw values (hex, rem, px) are defined.
> Replace every `[BRAND_*]` placeholder with actual brand values before use.
> All components and configurations consume values via `var(--token-name)` only.
> To change any value system-wide, change it here and nowhere else.

---

## Emit This Block Once Per Output

Place this in `:root` / `.dark` at the top of every CSS file, `globals.css`, or `<style>` block.
Do not repeat or redefine any property elsewhere in the output.

```css
/* ============================================================
   [BRAND_NAME] DESIGN TOKENS
   Single source of truth — edit here, nowhere else.
   ============================================================ */

:root {

  /* ----------------------------------------------------------
     RAW PALETTE
     Never reference these directly in components.
     They exist so semantic tokens have a traceable origin.
     Add or remove entries to match the brand's palette.
     ---------------------------------------------------------- */
  --raw-primary-900:   [BRAND_PRIMARY_DARKEST];   /* e.g. #0A1628 */
  --raw-primary-700:   [BRAND_PRIMARY_DARK];      /* e.g. #1A3A6B */
  --raw-primary-500:   [BRAND_PRIMARY_MID];       /* e.g. #2E5FA3 — optional */
  --raw-accent-400:    [BRAND_ACCENT];            /* e.g. #FF6B35 */
  --raw-accent-300:    [BRAND_ACCENT_LIGHT];      /* e.g. #FF9A72 — hover state */
  --raw-secondary-400: [BRAND_SECONDARY];         /* e.g. #38B2AC — optional */
  --raw-neutral-50:    [BRAND_LIGHTEST_BG];       /* e.g. #F9FAFB */
  --raw-neutral-100:   [BRAND_LIGHT_BG];          /* e.g. #EFF2F6 */
  --raw-neutral-400:   [BRAND_MID_GRAY];          /* e.g. #9CA3AF */
  --raw-neutral-600:   [BRAND_DARK_GRAY];         /* e.g. #4B5563 */
  --raw-neutral-950:   [BRAND_DARKEST_BG];        /* e.g. #030712 — dark mode bg */
  --raw-neutral-900:   [BRAND_DARK_BG];           /* e.g. #111827 — dark mode surface */
  --raw-neutral-800:   [BRAND_DARK_SURFACE];      /* e.g. #1F2937 — dark mode muted */
  --raw-white:         #FFFFFF;
  --raw-black:         #000000;

  /* ----------------------------------------------------------
     SEMANTIC TOKENS — LIGHT MODE
     Use these in all components and styles.
     ---------------------------------------------------------- */

  /* Backgrounds */
  --light-primary-background:    var(--raw-white);
  --light-secondary-background:  var(--raw-neutral-50);
  --light-muted-background:      var(--raw-neutral-100);

  /* Foregrounds */
  --light-primary-foreground:    var(--raw-primary-900);
  --light-secondary-foreground:  var(--raw-neutral-600);
  --light-tertiary-foreground:   var(--raw-neutral-400);

  /* Brand */
  --light-primary-brand:         var(--raw-primary-900);
  --light-secondary-brand:       var(--raw-primary-700);

  /* Accent */
  --light-accent:                var(--raw-accent-400);
  --light-accent-hover:          var(--raw-accent-300);

  /* Borders & Controls */
  --light-border:                var(--raw-neutral-400);
  --light-input:                 var(--raw-neutral-400);
  --light-ring:                  var(--raw-accent-400);

  /* Selection */
  --light-selection-background:  var(--raw-secondary-400);
  --light-selection-foreground:  var(--raw-primary-900);

  /* ----------------------------------------------------------
     ACTIVE ALIASES
     Components reference these only.
     The .dark block re-points them to dark-* tokens automatically.
     ---------------------------------------------------------- */

  --color-background:           var(--light-primary-background);
  --color-background-secondary: var(--light-secondary-background);
  --color-background-muted:     var(--light-muted-background);

  --color-foreground:           var(--light-primary-foreground);
  --color-foreground-secondary: var(--light-secondary-foreground);
  --color-foreground-tertiary:  var(--light-tertiary-foreground);

  --color-brand:                var(--light-primary-brand);
  --color-brand-secondary:      var(--light-secondary-brand);

  --color-accent:               var(--light-accent);
  --color-accent-hover:         var(--light-accent-hover);

  --color-border:               var(--light-border);
  --color-input:                var(--light-input);
  --color-ring:                 var(--light-ring);

  --color-selection-bg:         var(--light-selection-background);
  --color-selection-fg:         var(--light-selection-foreground);

  /* ----------------------------------------------------------
     TYPOGRAPHY
     Replace [BRAND_FONT_*] with the brand's font names.
     ---------------------------------------------------------- */
  --font-sans:          '[BRAND_FONT_BODY]', system-ui, sans-serif;
  --font-heading:       '[BRAND_FONT_HEADING]', system-ui, sans-serif;
  /* If brand uses one font for everything, set both to the same value. */

  --text-xs:            0.75rem;    /* 12px */
  --text-sm:            0.875rem;   /* 14px */
  --text-base:          1rem;       /* 16px */
  --text-lg:            1.125rem;   /* 18px */
  --text-xl:            1.25rem;    /* 20px */
  --text-2xl:           1.5rem;     /* 24px */
  --text-3xl:           1.875rem;   /* 30px */
  --text-4xl:           2.25rem;    /* 36px */

  --leading-tight:      1.2;
  --leading-snug:       1.3;
  --leading-normal:     1.5;

  --tracking-tight:     -0.02em;
  --tracking-snug:      -0.01em;
  --tracking-normal:    0em;
  --tracking-wide:      0.01em;

  --font-normal:        400;
  --font-medium:        500;
  --font-semibold:      600;
  --font-bold:          700;

  /* ----------------------------------------------------------
     SPACING  (4px base unit — do not change the scale)
     ---------------------------------------------------------- */
  --space-1:  0.25rem;   /*  4px */
  --space-2:  0.5rem;    /*  8px */
  --space-3:  0.75rem;   /* 12px */
  --space-4:  1rem;      /* 16px */
  --space-5:  1.25rem;   /* 20px */
  --space-6:  1.5rem;    /* 24px */
  --space-8:  2rem;      /* 32px */
  --space-10: 2.5rem;    /* 40px */
  --space-12: 3rem;      /* 48px */
  --space-16: 4rem;      /* 64px */
  --space-20: 5rem;      /* 80px */
  --space-24: 6rem;      /* 96px */

  /* ----------------------------------------------------------
     BORDER RADIUS
     Adjust values to match brand's corner style.
     Sharper brand = smaller values. Rounder brand = larger values.
     ---------------------------------------------------------- */
  --radius-none: 0;
  --radius-sm:   [BRAND_RADIUS_SM];   /* e.g. 0.25rem — tags, chips */
  --radius-md:   [BRAND_RADIUS_MD];   /* e.g. 0.375rem — inputs, buttons */
  --radius-lg:   [BRAND_RADIUS_LG];   /* e.g. 0.625rem — cards, panels */
  --radius-xl:   [BRAND_RADIUS_XL];   /* e.g. 1rem — modals, sheets */
  --radius-full: 9999px;              /* pills, avatars — never changes */

  /* ----------------------------------------------------------
     ELEVATION / SHADOWS
     Replace rgba values with brand's primary dark color.
     ---------------------------------------------------------- */
  --shadow-sm:    0 1px 2px rgba([BRAND_SHADOW_RGB], 0.06);
  --shadow-md:    0 4px 12px rgba([BRAND_SHADOW_RGB], 0.10);
  --shadow-lg:    0 8px 24px rgba([BRAND_SHADOW_RGB], 0.14);
  --shadow-focus: 0 0 0 2px var(--color-ring);

  /* ----------------------------------------------------------
     SEMANTIC STATE COLORS
     Universal — same for all brands unless brand overrides.
     ---------------------------------------------------------- */
  --color-success:          #16A34A;
  --color-success-bg:       #F0FDF4;
  --color-success-text:     #166534;
  --color-warning:          #D97706;
  --color-warning-bg:       #FFFBEB;
  --color-warning-text:     #92400E;
  --color-destructive:      #DC2626;
  --color-destructive-dark: #B91C1C;
  --color-destructive-bg:   #FEF2F2;
  --color-destructive-text: #991B1B;

  /* ----------------------------------------------------------
     TRANSITIONS
     ---------------------------------------------------------- */
  --transition-fast:   150ms ease;
  --transition-normal: 200ms ease;
  --transition-slow:   300ms ease;
}

/* ============================================================
   DARK MODE OVERRIDES
   Re-points active aliases to dark-* semantic tokens.
   Components need zero changes — var(--color-*) resolves
   correctly in both modes automatically.
   Remove this block entirely if the brand has no dark mode.
   ============================================================ */
.dark {

  --dark-primary-background:    var(--raw-neutral-950);
  --dark-secondary-background:  var(--raw-neutral-900);
  --dark-muted-background:      var(--raw-neutral-800);

  --dark-primary-foreground:    var(--raw-white);
  --dark-secondary-foreground:  var(--raw-neutral-400);
  --dark-tertiary-foreground:   var(--raw-neutral-600);

  --dark-primary-brand:         var(--raw-secondary-400);
  --dark-secondary-brand:       var(--raw-neutral-900);

  --dark-accent:                var(--raw-accent-400);
  --dark-accent-hover:          var(--raw-accent-300);

  --dark-border:                var(--raw-neutral-800);
  --dark-input:                 var(--raw-neutral-800);
  --dark-ring:                  var(--raw-secondary-400);

  --dark-selection-background:  var(--raw-accent-400);
  --dark-selection-foreground:  var(--raw-white);

  /* Re-point active aliases */
  --color-background:           var(--dark-primary-background);
  --color-background-secondary: var(--dark-secondary-background);
  --color-background-muted:     var(--dark-muted-background);

  --color-foreground:           var(--dark-primary-foreground);
  --color-foreground-secondary: var(--dark-secondary-foreground);
  --color-foreground-tertiary:  var(--dark-tertiary-foreground);

  --color-brand:                var(--dark-primary-brand);
  --color-brand-secondary:      var(--dark-secondary-brand);

  --color-accent:               var(--dark-accent);
  --color-accent-hover:         var(--dark-accent-hover);

  --color-border:               var(--dark-border);
  --color-input:                var(--dark-input);
  --color-ring:                 var(--dark-ring);

  --color-selection-bg:         var(--dark-selection-background);
  --color-selection-fg:         var(--dark-selection-foreground);

  --shadow-sm:    0 1px 2px rgba(0, 0, 0, 0.20);
  --shadow-md:    0 4px 12px rgba(0, 0, 0, 0.30);
  --shadow-lg:    0 8px 24px rgba(0, 0, 0, 0.40);
}

/* ============================================================
   GLOBAL BASE STYLES
   ============================================================ */
*, *::before, *::after {
  box-sizing: border-box;
  border-color: var(--color-border);
}

html { scroll-behavior: smooth; }

body {
  font-family: var(--font-sans);
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  background-color: var(--color-background);
  color: var(--color-foreground);
  transition: background-color var(--transition-slow), color var(--transition-slow);
}

*:focus-visible {
  outline: 2px solid var(--color-ring);
  outline-offset: 2px;
}

::selection {
  background-color: var(--color-selection-bg);
  color: var(--color-selection-fg);
}

/* ============================================================
   ANIMATIONS
   ============================================================ */
@keyframes shimmer {
  0%   { transform: translateX(-100%); }
  100% { transform: translateX(200%); }
}

@keyframes pulse-glow {
  0%, 100% { opacity: 0.5; transform: scale(1); }
  50%       { opacity: 0.8; transform: scale(1.05); }
}

/* ============================================================
   CUSTOM SCROLLBAR
   ============================================================ */
.custom-scrollbar::-webkit-scrollbar             { width: 6px; }
.custom-scrollbar::-webkit-scrollbar-track       { background: var(--color-background); }
.custom-scrollbar::-webkit-scrollbar-thumb       { background: var(--color-border); border-radius: var(--radius-full); }
.custom-scrollbar::-webkit-scrollbar-thumb:hover { background: var(--color-foreground-secondary); }
```

---

## Placeholders Checklist

Before building anything, confirm every `[BRAND_*]` has been replaced:

- [ ] `[BRAND_NAME]` — brand name for the comment header
- [ ] `[BRAND_PRIMARY_DARKEST]` — darkest primary color hex
- [ ] `[BRAND_PRIMARY_DARK]` — dark primary color hex
- [ ] `[BRAND_PRIMARY_MID]` — mid primary (optional, can remove)
- [ ] `[BRAND_ACCENT]` — CTA / accent color hex
- [ ] `[BRAND_ACCENT_LIGHT]` — accent hover hex
- [ ] `[BRAND_SECONDARY]` — secondary brand color (optional)
- [ ] `[BRAND_LIGHTEST_BG]` — lightest background hex
- [ ] `[BRAND_LIGHT_BG]` — light section background hex
- [ ] `[BRAND_MID_GRAY]` — mid gray hex
- [ ] `[BRAND_DARK_GRAY]` — dark gray hex
- [ ] `[BRAND_DARKEST_BG]` — darkest dark mode bg hex
- [ ] `[BRAND_DARK_BG]` — dark mode surface hex
- [ ] `[BRAND_DARK_SURFACE]` — dark mode muted surface hex
- [ ] `[BRAND_FONT_BODY]` — body font name
- [ ] `[BRAND_FONT_HEADING]` — heading font name (or same as body)
- [ ] `[BRAND_RADIUS_SM]` — small radius value
- [ ] `[BRAND_RADIUS_MD]` — medium radius value
- [ ] `[BRAND_RADIUS_LG]` — large radius value
- [ ] `[BRAND_RADIUS_XL]` — xl radius value
- [ ] `[BRAND_SHADOW_RGB]` — RGB values for shadow color (e.g. `7, 42, 82`)
