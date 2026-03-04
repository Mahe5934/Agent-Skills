# Froniqo × shadcn/ui Integration

> The token values are defined once in `tokens.md`.
> This file wires those tokens into shadcn/ui's HSL variable system.
> Do not repeat hex values here — reference `var(--raw-*)` or `var(--color-*)`.

---

## Why Two Variable Systems

shadcn/ui requires HSL-format CSS variables (`--background: 0 0% 100%`).
Froniqo uses hex-based CSS custom properties in `tokens.md`.

The bridge: define the shadcn variables *alongside* the Froniqo tokens in the same `:root` / `.dark` block. The Froniqo `--color-*` aliases handle component logic; the shadcn `--background` etc. handle shadcn component theming. Both live in one place.

---

## Add to globals.css (append inside the same `:root` / `.dark` blocks from tokens.md)

```css
/* ============================================================
   SHADCN/UI VARIABLE BRIDGE
   Append these inside the :root and .dark blocks from tokens.md.
   HSL values are computed from the Froniqo raw palette.
   Each line is annotated with its --color-* alias for traceability.
   ============================================================ */

:root {
  /* Mapped from --color-background           (#FFFFFF)  */ --background:              0 0% 100%;
  /* Mapped from --color-background           (#FFFFFF)  */ --card:                    0 0% 100%;
  /* Mapped from --color-background           (#FFFFFF)  */ --popover:                 0 0% 100%;

  /* Mapped from --color-foreground           (#072A52)  */ --foreground:              213 76% 18%;
  /* Mapped from --color-foreground           (#072A52)  */ --card-foreground:         213 76% 18%;
  /* Mapped from --color-foreground           (#072A52)  */ --popover-foreground:      213 76% 18%;

  /* Mapped from --color-brand                (#072A52)  */ --primary:                 213 76% 18%;
  /* Mapped from --raw-white                  (#FFFFFF)  */ --primary-foreground:      0 0% 100%;

  /* Mapped from --color-brand-secondary      (#0F3E7A)  */ --secondary:               213 72% 27%;
  /* Mapped from --raw-white                  (#FFFFFF)  */ --secondary-foreground:    0 0% 100%;

  /* Mapped from --color-background-muted     (#C9D6E8)  */ --muted:                   214 38% 91%;
  /* Mapped from --color-foreground-secondary (#4A5568)  */ --muted-foreground:        215 14% 35%;

  /* Mapped from --color-accent               (#FF8A3D)  */ --accent:                  22 100% 62%;
  /* Mapped from --raw-white                  (#FFFFFF)  */ --accent-foreground:       0 0% 100%;

  --destructive:                0 72% 51%;
  --destructive-foreground:     0 0% 100%;

  /* Mapped from --color-border               (#9BA6B2)  */ --border:                  214 17% 65%;
  /* Mapped from --color-input                (#9BA6B2)  */ --input:                   214 17% 65%;
  /* Mapped from --color-ring                 (#FF8A3D)  */ --ring:                    22 100% 62%;

  /* Mapped from --radius-lg                             */ --radius:                  0.625rem;
}

.dark {
  /* Mapped from --color-background           (#020617)  */ --background:              222 91% 3%;
  /* Mapped from --color-background-secondary (#0F172A)  */ --card:                    222 59% 10%;
  /* Mapped from --color-background-secondary (#0F172A)  */ --popover:                 222 59% 10%;

  /* Mapped from --color-foreground           (#FFFFFF)  */ --foreground:              0 0% 100%;
  /* Mapped from --color-foreground           (#FFFFFF)  */ --card-foreground:         0 0% 100%;
  /* Mapped from --color-foreground           (#FFFFFF)  */ --popover-foreground:      0 0% 100%;

  /* Mapped from --color-brand                (#27A7D7)  */ --primary:                 199 68% 50%;
  /* Mapped from --color-background           (#020617)  */ --primary-foreground:      222 91% 3%;

  /* Mapped from --color-brand-secondary      (#0F172A)  */ --secondary:               222 59% 10%;
  /* Mapped from --raw-white                  (#FFFFFF)  */ --secondary-foreground:    0 0% 100%;

  /* Mapped from --color-background-muted     (#0F3E7A)  */ --muted:                   213 72% 27%;
  /* Mapped from --color-foreground-secondary (#9BA6B2)  */ --muted-foreground:        214 17% 65%;

  /* Mapped from --color-accent               (#FF8A3D)  */ --accent:                  22 100% 62%;
  /* Mapped from --raw-white                  (#FFFFFF)  */ --accent-foreground:       0 0% 100%;

  --destructive:                0 63% 31%;
  --destructive-foreground:     0 0% 100%;

  /* Mapped from --color-border               (#0F3E7A)  */ --border:                  213 72% 27%;
  /* Mapped from --color-input                (#0F3E7A)  */ --input:                   213 72% 27%;
  /* Mapped from --color-ring                 (#27A7D7)  */ --ring:                    199 68% 50%;
}
```

---

## tailwind.config.ts

Tailwind reads from the same CSS variable names. No values are inlined — everything is a `hsl(var(...))` reference.

```ts
import type { Config } from 'tailwindcss'

export default {
  darkMode: 'class',
  content: ['./src/**/*.{ts,tsx}', './index.html'],
  theme: {
    extend: {
      colors: {
        /* shadcn/ui semantic tokens — all driven by CSS vars, no hardcoded values */
        background:  'hsl(var(--background))',
        foreground:  'hsl(var(--foreground))',
        card: {
          DEFAULT:    'hsl(var(--card))',
          foreground: 'hsl(var(--card-foreground))',
        },
        popover: {
          DEFAULT:    'hsl(var(--popover))',
          foreground: 'hsl(var(--popover-foreground))',
        },
        primary: {
          DEFAULT:    'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
        },
        secondary: {
          DEFAULT:    'hsl(var(--secondary))',
          foreground: 'hsl(var(--secondary-foreground))',
        },
        muted: {
          DEFAULT:    'hsl(var(--muted))',
          foreground: 'hsl(var(--muted-foreground))',
        },
        accent: {
          DEFAULT:    'hsl(var(--accent))',
          foreground: 'hsl(var(--accent-foreground))',
        },
        destructive: {
          DEFAULT:    'hsl(var(--destructive))',
          foreground: 'hsl(var(--destructive-foreground))',
        },
        border: 'hsl(var(--border))',
        input:  'hsl(var(--input))',
        ring:   'hsl(var(--ring))',
      },
      borderRadius: {
        /* Sourced from --radius-* tokens in tokens.md */
        none: 'var(--radius-none)',
        sm:   'var(--radius-sm)',
        md:   'var(--radius-md)',
        lg:   'var(--radius-lg)',
        xl:   'var(--radius-xl)',
        full: 'var(--radius-full)',
      },
      spacing: {
        /* Sourced from --space-* tokens in tokens.md */
        '1':  'var(--space-1)',
        '2':  'var(--space-2)',
        '3':  'var(--space-3)',
        '4':  'var(--space-4)',
        '5':  'var(--space-5)',
        '6':  'var(--space-6)',
        '8':  'var(--space-8)',
        '10': 'var(--space-10)',
        '12': 'var(--space-12)',
        '16': 'var(--space-16)',
        '20': 'var(--space-20)',
        '24': 'var(--space-24)',
      },
      fontFamily: {
        sans: ['var(--font-sans)'],
      },
      fontSize: {
        xs:   ['var(--text-xs)',   { lineHeight: 'var(--leading-tight)' }],
        sm:   ['var(--text-sm)',   { lineHeight: 'var(--leading-normal)' }],
        base: ['var(--text-base)', { lineHeight: 'var(--leading-normal)' }],
        lg:   ['var(--text-lg)',   { lineHeight: 'var(--leading-snug)' }],
        xl:   ['var(--text-xl)',   { lineHeight: 'var(--leading-snug)' }],
        '2xl':['var(--text-2xl)', { lineHeight: 'var(--leading-tight)' }],
        '3xl':['var(--text-3xl)', { lineHeight: 'var(--leading-tight)' }],
        '4xl':['var(--text-4xl)', { lineHeight: 'var(--leading-tight)' }],
      },
      boxShadow: {
        sm:    'var(--shadow-sm)',
        md:    'var(--shadow-md)',
        lg:    'var(--shadow-lg)',
        focus: 'var(--shadow-focus)',
      },
      keyframes: {
        shimmer: {
          '0%':   { transform: 'translateX(-100%)' },
          '100%': { transform: 'translateX(200%)' },
        },
        'pulse-glow': {
          '0%, 100%': { opacity: '0.5', transform: 'scale(1)' },
          '50%':      { opacity: '0.8', transform: 'scale(1.05)' },
        },
      },
      animation: {
        shimmer:      'shimmer 2s infinite linear',
        'pulse-glow': 'pulse-glow 2s cubic-bezier(0.4, 0, 0.6, 1) infinite',
      },
    },
  },
} satisfies Config
```

---

## Token → shadcn Traceability

| shadcn var          | Froniqo active alias            | Light hex | Dark hex  |
|---------------------|---------------------------------|-----------|-----------|
| `--background`      | `--color-background`            | `#FFFFFF` | `#020617` |
| `--card`            | `--color-background-secondary`  | `#FFFFFF` | `#0F172A` |
| `--foreground`      | `--color-foreground`            | `#072A52` | `#FFFFFF` |
| `--primary`         | `--color-brand`                 | `#072A52` | `#27A7D7` |
| `--secondary`       | `--color-brand-secondary`       | `#0F3E7A` | `#0F172A` |
| `--muted`           | `--color-background-muted`      | `#C9D6E8` | `#0F3E7A` |
| `--accent`          | `--color-accent`                | `#FF8A3D` | `#FF8A3D` |
| `--border`          | `--color-border`                | `#9BA6B2` | `#0F3E7A` |
| `--ring`            | `--color-ring`                  | `#FF8A3D` | `#27A7D7` |
