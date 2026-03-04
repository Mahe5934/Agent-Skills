# Froniqo Design Tokens — Single Source of Truth

> This file is the **only place** raw values (hex, rem, px) are defined.
> All components, styles, and configurations must consume these via `var(--token-name)`.
> To change any value system-wide, change it here and nowhere else.

---

## Emit This Block Once Per Output

Place this in `:root` / `.dark` at the top of every CSS file, `globals.css`, or `<style>` block.
Do not repeat or redefine any property elsewhere in the output.

```css
/* ============================================================
   FRONIQO DESIGN TOKENS
   Single source of truth — edit here, nowhere else.
   ============================================================ */

:root {

  /* ----------------------------------------------------------
     RAW PALETTE
     Never reference these directly in components.
     They exist so semantic tokens have a traceable origin.
     ---------------------------------------------------------- */
  --raw-navy-950:   #020617;
  --raw-navy-900:   #072A52;
  --raw-navy-800:   #0F172A;
  --raw-navy-700:   #0F3E7A;
  --raw-orange-400: #FF8A3D;
  --raw-orange-300: #FFB17A;
  --raw-aqua-400:   #27A7D7;
  --raw-mist-200:   #C9D6E8;
  --raw-sky-100:    #E8F4FF;
  --raw-white:      #FFFFFF;
  --raw-gray-400:   #9BA6B2;
  --raw-gray-600:   #4A5568;

  /* ----------------------------------------------------------
     SEMANTIC TOKENS — LIGHT MODE
     Use these in all components and styles.
     ---------------------------------------------------------- */

  /* Backgrounds */
  --light-primary-background:    var(--raw-white);
  --light-secondary-background:  var(--raw-sky-100);
  --light-muted-background:      var(--raw-mist-200);

  /* Foregrounds */
  --light-primary-foreground:    var(--raw-navy-900);
  --light-secondary-foreground:  var(--raw-gray-600);
  --light-tertiary-foreground:   var(--raw-gray-400);

  /* Brand */
  --light-primary-brand:         var(--raw-navy-900);
  --light-secondary-brand:       var(--raw-navy-700);

  /* Accent */
  --light-accent:                var(--raw-orange-400);
  --light-accent-hover:          var(--raw-orange-300);

  /* Borders & Controls */
  --light-border:                var(--raw-gray-400);
  --light-input:                 var(--raw-gray-400);
  --light-ring:                  var(--raw-orange-400);

  /* Selection */
  --light-selection-background:  var(--raw-aqua-400);
  --light-selection-foreground:  var(--raw-navy-900);

  /* ----------------------------------------------------------
     ACTIVE ALIASES
     Components reference these — they point to light-* by default.
     The .dark block below re-points them to dark-* tokens.
     This means components only ever write var(--color-background),
     never var(--light-primary-background) or var(--dark-primary-background).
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
     ---------------------------------------------------------- */
  --font-sans:          'Inter', system-ui, sans-serif;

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
     SPACING  (4px base unit)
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
     ---------------------------------------------------------- */
  --radius-none: 0;
  --radius-sm:   0.25rem;   /* tags, chips */
  --radius-md:   0.375rem;  /* inputs, buttons */
  --radius-lg:   0.625rem;  /* cards, panels */
  --radius-xl:   1rem;      /* modals, sheets */
  --radius-full: 9999px;    /* pills, avatars */

  /* ----------------------------------------------------------
     ELEVATION / SHADOWS
     ---------------------------------------------------------- */
  --shadow-sm:    0 1px 2px rgba(7, 42, 82, 0.06);
  --shadow-md:    0 4px 12px rgba(7, 42, 82, 0.10);
  --shadow-lg:    0 8px 24px rgba(7, 42, 82, 0.14);
  --shadow-focus: 0 0 0 2px var(--color-ring);

  /* ----------------------------------------------------------
     SEMANTIC STATE COLORS
     Non-brand but standardised — defined once here.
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
   ============================================================ */
.dark {

  /* Dark semantic token definitions */
  --dark-primary-background:    var(--raw-navy-950);
  --dark-secondary-background:  var(--raw-navy-800);
  --dark-muted-background:      var(--raw-navy-700);

  --dark-primary-foreground:    var(--raw-white);
  --dark-secondary-foreground:  var(--raw-gray-400);
  --dark-tertiary-foreground:   var(--raw-gray-600);

  --dark-primary-brand:         var(--raw-aqua-400);
  --dark-secondary-brand:       var(--raw-navy-800);

  --dark-accent:                var(--raw-orange-400);
  --dark-accent-hover:          var(--raw-orange-300);

  --dark-border:                var(--raw-navy-700);
  --dark-input:                 var(--raw-navy-700);
  --dark-ring:                  var(--raw-aqua-400);

  --dark-selection-background:  var(--raw-orange-400);
  --dark-selection-foreground:  var(--raw-white);

  /* Re-point active aliases to dark tokens */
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

  /* Shadows use black tint in dark mode */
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

html {
  scroll-behavior: smooth;
}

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
.custom-scrollbar::-webkit-scrollbar              { width: 6px; }
.custom-scrollbar::-webkit-scrollbar-track        { background: var(--color-background); }
.custom-scrollbar::-webkit-scrollbar-thumb        { background: var(--color-border); border-radius: var(--radius-full); }
.custom-scrollbar::-webkit-scrollbar-thumb:hover  { background: var(--color-foreground-secondary); }
```

---

## Token Reference Table

This table is for human readability only. Components must always use `var(--token-name)`, not these resolved values.

| Active Alias                   | Light resolves to | Dark resolves to  |
|-------------------------------|-------------------|-------------------|
| `--color-background`          | `#FFFFFF`         | `#020617`         |
| `--color-background-secondary`| `#E8F4FF`         | `#0F172A`         |
| `--color-background-muted`    | `#C9D6E8`         | `#0F3E7A`         |
| `--color-foreground`          | `#072A52`         | `#FFFFFF`         |
| `--color-foreground-secondary`| `#4A5568`         | `#9BA6B2`         |
| `--color-foreground-tertiary` | `#9BA6B2`         | `#4A5568`         |
| `--color-brand`               | `#072A52`         | `#27A7D7`         |
| `--color-brand-secondary`     | `#0F3E7A`         | `#0F172A`         |
| `--color-accent`              | `#FF8A3D`         | `#FF8A3D`         |
| `--color-accent-hover`        | `#FFB17A`         | `#FFB17A`         |
| `--color-border`              | `#9BA6B2`         | `#0F3E7A`         |
| `--color-input`               | `#9BA6B2`         | `#0F3E7A`         |
| `--color-ring`                | `#FF8A3D`         | `#27A7D7`         |
| `--color-selection-bg`        | `#27A7D7`         | `#FF8A3D`         |
| `--color-selection-fg`        | `#072A52`         | `#FFFFFF`         |
