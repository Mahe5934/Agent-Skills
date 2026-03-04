# Froniqo Component Specs

> All values below use `var(--token-name)` exclusively.
> No hex, px, or rem values appear here — they live only in `tokens.md`.
> If a spec needs a value not yet in the token file, add it there first.

---

## Buttons

```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: var(--space-10);               /* 40px */
  padding: var(--space-2) var(--space-4);
  border-radius: var(--radius-md);
  font-family: var(--font-sans);
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  line-height: var(--leading-tight);
  border: 1px solid transparent;
  cursor: pointer;
  transition: background-color var(--transition-fast),
              box-shadow var(--transition-fast),
              color var(--transition-fast);
}

/* Primary — main CTA */
.btn-primary {
  background-color: var(--color-accent);
  color: var(--raw-white);              /* white stays white in both modes */
}
.btn-primary:hover { background-color: var(--color-accent-hover); }

/* Secondary */
.btn-secondary {
  background-color: var(--color-brand-secondary);
  color: var(--raw-white);
}
.btn-secondary:hover { background-color: var(--color-brand); }

/* Outline */
.btn-outline {
  background-color: transparent;
  color: var(--color-brand);
  border-color: var(--color-border);
}
.btn-outline:hover { background-color: var(--color-background-secondary); }

/* Ghost */
.btn-ghost {
  background-color: transparent;
  color: var(--color-brand);
  border-color: transparent;
}
.btn-ghost:hover { background-color: var(--color-background-secondary); }

/* Destructive */
.btn-destructive {
  background-color: var(--color-destructive);
  color: var(--raw-white);
}
.btn-destructive:hover { background-color: var(--color-destructive-dark); }

/* Focus state — applies to all variants */
.btn:focus-visible {
  outline: none;
  box-shadow: var(--shadow-focus);
}
```

---

## Inputs & Form Fields

```css
.input {
  height: var(--space-10);              /* 40px */
  padding: var(--space-3) var(--space-4);
  border-radius: var(--radius-md);
  border: 1px solid var(--color-input);
  background-color: var(--color-background);
  color: var(--color-foreground);
  font-family: var(--font-sans);
  font-size: var(--text-sm);
  line-height: var(--leading-normal);
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast);
  width: 100%;
}

.input::placeholder { color: var(--color-foreground-tertiary); }

.input:focus {
  outline: none;
  border-color: var(--color-ring);
  box-shadow: var(--shadow-focus);
}

.input:disabled {
  background-color: var(--color-background-muted);
  color: var(--color-foreground-tertiary);
  cursor: not-allowed;
}

.input[aria-invalid="true"] {
  border-color: var(--color-destructive);
}

.form-label {
  display: block;
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  color: var(--color-foreground);
  margin-bottom: var(--space-2);
}

.form-hint {
  font-size: var(--text-xs);
  color: var(--color-foreground-secondary);
  margin-top: var(--space-1);
}
```

---

## Cards

```css
.card {
  background-color: var(--color-background);
  border: 1px solid var(--color-background-muted);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  padding: var(--space-6);
  transition: box-shadow var(--transition-fast), border-color var(--transition-fast);
}

.card:hover {
  border-color: var(--color-border);
  box-shadow: var(--shadow-md);
}

.card-header {
  padding-bottom: var(--space-4);
  border-bottom: 1px solid var(--color-background-muted);
  margin-bottom: var(--space-4);
}

.card-title {
  font-size: var(--text-lg);
  font-weight: var(--font-semibold);
  color: var(--color-foreground);
  letter-spacing: var(--tracking-snug);
}

.card-description {
  font-size: var(--text-sm);
  color: var(--color-foreground-secondary);
  margin-top: var(--space-1);
}

.card-footer {
  padding-top: var(--space-4);
  border-top: 1px solid var(--color-background-muted);
  margin-top: var(--space-4);
  display: flex;
  justify-content: flex-end;
  gap: var(--space-3);
}
```

---

## Tabs

```css
.tabs-list {
  display: inline-flex;
  background-color: var(--color-background-muted);
  border-radius: var(--radius-md);
  padding: var(--space-1);
  gap: var(--space-1);
}

.tabs-trigger {
  padding: var(--space-2) var(--space-4);
  border-radius: var(--radius-sm);
  font-family: var(--font-sans);
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  color: var(--color-foreground-secondary);
  background-color: transparent;
  border: none;
  cursor: pointer;
  transition: background-color var(--transition-fast),
              color var(--transition-fast),
              box-shadow var(--transition-fast);
}

.tabs-trigger[data-state="active"] {
  background-color: var(--color-background);
  color: var(--color-foreground);
  box-shadow: var(--shadow-sm);
}

.tabs-trigger:focus-visible {
  outline: none;
  box-shadow: var(--shadow-focus);
}

.tabs-content {
  margin-top: var(--space-4);
}
```

---

## Badges

```css
.badge {
  display: inline-flex;
  align-items: center;
  padding: var(--space-1) var(--space-3);
  border-radius: var(--radius-full);
  font-size: var(--text-xs);
  font-weight: var(--font-medium);
  line-height: var(--leading-tight);
}

.badge-default {
  background-color: var(--color-background-muted);
  color: var(--color-foreground);
}

.badge-brand {
  background-color: var(--color-brand);
  color: var(--raw-white);
}

.badge-accent {
  background-color: var(--color-accent);
  color: var(--raw-white);
}

.badge-pulse {
  animation: pulse-glow 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}
```

---

## Dialogs / Modals

```css
.dialog-overlay {
  position: fixed;
  inset: 0;
  background-color: rgba(7, 42, 82, 0.5);  /* light overlay — no token for rgba composites */
  z-index: 50;
}

.dark .dialog-overlay {
  background-color: rgba(0, 0, 0, 0.6);    /* dark overlay */
}

.dialog-content {
  background-color: var(--color-background);
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow-lg);
  padding: var(--space-6);
  max-width: 32rem;
  width: 100%;
}

.dialog-title {
  font-size: var(--text-lg);
  font-weight: var(--font-semibold);
  color: var(--color-foreground);
  letter-spacing: var(--tracking-snug);
  margin-bottom: var(--space-2);
}

.dialog-description {
  font-size: var(--text-sm);
  color: var(--color-foreground-secondary);
  margin-bottom: var(--space-6);
}

.dialog-footer {
  display: flex;
  justify-content: flex-end;
  gap: var(--space-3);
  margin-top: var(--space-6);
}
```

---

## Tooltips

```css
.tooltip {
  background-color: var(--color-foreground);   /* inverts against surface */
  color: var(--color-background);
  font-size: var(--text-xs);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  max-width: 16rem;
  line-height: var(--leading-normal);
  box-shadow: var(--shadow-md);
}
```

---

## Alerts / Callouts

```css
.alert {
  padding: var(--space-4);
  border-radius: var(--radius-lg);
  border-left: 4px solid;
  font-size: var(--text-sm);
  line-height: var(--leading-normal);
}

/* Variant border and text colors are the only non-brand values permitted
   here because info/success/warning/error are universal semantic states
   outside Froniqo's palette. Keep them consistent and do not substitute. */
.alert-info        { border-color: var(--color-brand);    background-color: var(--color-background-secondary); color: var(--color-foreground); }
.alert-accent      { border-color: var(--color-accent);   background-color: var(--color-background-secondary); color: var(--color-foreground); }
.alert-success     { border-color: var(--color-success);     background-color: var(--color-success-bg);     color: var(--color-success-text); }
.alert-warning     { border-color: var(--color-warning);     background-color: var(--color-warning-bg);     color: var(--color-warning-text); }
.alert-destructive { border-color: var(--color-destructive); background-color: var(--color-destructive-bg); color: var(--color-destructive-text); }
```

---

## Skeleton / Shimmer Loader

```css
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
    transparent,
    rgba(255, 255, 255, 0.15),
    transparent
  );
  animation: shimmer 2s infinite linear;
}
```

---

## Custom Scrollbar

Apply the `.custom-scrollbar` class (defined in `tokens.md`) to any scrollable container. No additional CSS needed — it references token vars directly from the base block.
