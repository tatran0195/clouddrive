# Design System — Tokens & Theming

## Philosophy

The design system mirrors Mantine v9's token structure but is implemented as pure CSS custom properties consumed by Tailwind v4's `@theme` directive. This means:

1. **Every token is a CSS variable** — accessible in JS via `getComputedStyle`, overridable in any scope
2. **Tailwind utilities auto-generated** — writing `bg-primary` works because `--color-primary` is in `@theme`
3. **Dark mode is a CSS variable swap** — no class proliferation, just `[data-theme="dark"] { --color-bg: ... }`
4. **Component-level overrides are clean** — a component can shadow any token without affecting the rest

---

## Token File

```css
/* packages/@clouddrive/tokens/src/tokens.css */

@theme {

  /* ═══════════════════════════════════════
     COLORS — OKLCH (perceptually uniform)
     ═══════════════════════════════════════ */

  /* Brand — Microsoft OneDrive Blue family */
  --color-brand-50:    oklch(0.97 0.02 255);
  --color-brand-100:   oklch(0.93 0.05 255);
  --color-brand-200:   oklch(0.87 0.09 255);
  --color-brand-300:   oklch(0.78 0.14 255);
  --color-brand-400:   oklch(0.68 0.19 255);
  --color-brand-500:   oklch(0.57 0.22 255);   /* primary */
  --color-brand-600:   oklch(0.49 0.22 255);
  --color-brand-700:   oklch(0.41 0.20 255);
  --color-brand-800:   oklch(0.33 0.16 255);
  --color-brand-900:   oklch(0.25 0.11 255);

  /* Semantic surface colors (light mode defaults) */
  --color-bg:          oklch(1.0 0 0);           /* page background */
  --color-surface:     oklch(0.98 0 0);          /* card, panel */
  --color-surface-2:   oklch(0.96 0.005 255);    /* slightly tinted surface */
  --color-surface-3:   oklch(0.93 0.008 255);    /* hover state bg */
  --color-overlay:     oklch(0 0 0 / 0.5);       /* modal backdrop */

  /* Borders */
  --color-border:      oklch(0.88 0.01 255);
  --color-border-2:    oklch(0.82 0.02 255);     /* stronger border */
  --color-border-focus: var(--color-brand-500);

  /* Text */
  --color-text:        oklch(0.15 0 0);          /* primary text */
  --color-text-2:      oklch(0.42 0.01 255);     /* secondary / dimmed */
  --color-text-3:      oklch(0.62 0.01 255);     /* placeholder, hint */
  --color-text-invert: oklch(0.98 0 0);          /* on dark bg */

  /* Primary interactive */
  --color-primary:     var(--color-brand-500);
  --color-primary-hover: var(--color-brand-600);
  --color-primary-active: var(--color-brand-700);
  --color-primary-subtle: var(--color-brand-50);
  --color-primary-text: var(--color-text-invert);

  /* Status */
  --color-success:     oklch(0.55 0.18 145);
  --color-success-subtle: oklch(0.95 0.05 145);
  --color-warning:     oklch(0.72 0.18 80);
  --color-warning-subtle: oklch(0.97 0.04 80);
  --color-error:       oklch(0.55 0.22 25);
  --color-error-subtle: oklch(0.96 0.04 25);
  --color-info:        var(--color-brand-500);
  --color-info-subtle: var(--color-brand-50);

  /* File type accent colors (OneDrive convention) */
  --color-file-word:   oklch(0.52 0.18 255);    /* Word blue */
  --color-file-excel:  oklch(0.50 0.18 145);    /* Excel green */
  --color-file-ppt:    oklch(0.57 0.22 30);     /* PowerPoint orange */
  --color-file-pdf:    oklch(0.52 0.22 25);     /* PDF red */
  --color-file-image:  oklch(0.62 0.14 290);    /* Image purple */
  --color-file-video:  oklch(0.52 0.18 25);     /* Video red */
  --color-file-audio:  oklch(0.55 0.18 340);    /* Audio pink */
  --color-file-zip:    oklch(0.55 0.12 55);     /* Archive gold */
  --color-file-code:   oklch(0.45 0.10 255);    /* Code teal */
  --color-file-generic: oklch(0.62 0.01 255);   /* Generic grey */

  /* Folder colors (user-selectable, OneDrive convention) */
  --color-folder-default: oklch(0.72 0.18 80);  /* amber */
  --color-folder-blue:   var(--color-brand-500);
  --color-folder-green:  var(--color-success);
  --color-folder-red:    var(--color-error);
  --color-folder-purple: oklch(0.52 0.22 290);
  --color-folder-teal:   oklch(0.55 0.14 195);
  --color-folder-pink:   oklch(0.68 0.18 340);
  --color-folder-gray:   oklch(0.55 0.01 255);

  /* ═══════════════════════════════════════
     SPACING — 4px base unit (Mantine-aligned)
     ═══════════════════════════════════════ */

  --spacing-1:    4px;
  --spacing-2:    8px;
  --spacing-3:    12px;
  --spacing-4:    16px;
  --spacing-5:    20px;
  --spacing-6:    24px;
  --spacing-7:    28px;
  --spacing-8:    32px;
  --spacing-9:    36px;
  --spacing-10:   40px;
  --spacing-12:   48px;
  --spacing-16:   64px;
  --spacing-20:   80px;
  --spacing-24:   96px;

  /* Semantic spacing aliases */
  --spacing-xs:   var(--spacing-2);    /* 8px */
  --spacing-sm:   var(--spacing-3);    /* 12px */
  --spacing-md:   var(--spacing-4);    /* 16px */
  --spacing-lg:   var(--spacing-6);    /* 24px */
  --spacing-xl:   var(--spacing-8);    /* 32px */

  /* ═══════════════════════════════════════
     BORDER RADIUS (Mantine-aligned names)
     ═══════════════════════════════════════ */

  --radius-xs:    2px;
  --radius-sm:    4px;
  --radius-md:    8px;
  --radius-lg:    12px;
  --radius-xl:    16px;
  --radius-2xl:   24px;
  --radius-full:  9999px;

  /* ═══════════════════════════════════════
     TYPOGRAPHY
     ═══════════════════════════════════════ */

  /* Font families */
  --font-sans:    'Segoe UI Variable', 'Segoe UI', system-ui, -apple-system, sans-serif;
  --font-mono:    'Cascadia Code', 'Cascadia Mono', 'Consolas', monospace;

  /* Font sizes */
  --text-xs:      11px;
  --text-sm:      12px;
  --text-md:      14px;    /* base */
  --text-lg:      16px;
  --text-xl:      18px;
  --text-2xl:     22px;
  --text-3xl:     28px;
  --text-4xl:     36px;

  /* Line heights */
  --leading-tight:  1.2;
  --leading-normal: 1.5;
  --leading-loose:  1.7;

  /* Font weights */
  --weight-normal:    400;
  --weight-medium:    500;
  --weight-semibold:  600;
  --weight-bold:      700;

  /* Letter spacing */
  --tracking-tight:   -0.025em;
  --tracking-normal:   0;
  --tracking-wide:     0.025em;

  /* ═══════════════════════════════════════
     SHADOWS (elevation system)
     ═══════════════════════════════════════ */

  --shadow-xs:    0 1px 2px oklch(0 0 0 / 0.05);
  --shadow-sm:    0 1px 3px oklch(0 0 0 / 0.08),
                  0 1px 2px oklch(0 0 0 / 0.06);
  --shadow-md:    0 4px 6px oklch(0 0 0 / 0.07),
                  0 2px 4px oklch(0 0 0 / 0.06);
  --shadow-lg:    0 10px 15px oklch(0 0 0 / 0.10),
                  0 4px 6px oklch(0 0 0 / 0.05);
  --shadow-xl:    0 20px 25px oklch(0 0 0 / 0.12),
                  0 10px 10px oklch(0 0 0 / 0.04);
  --shadow-2xl:   0 25px 50px oklch(0 0 0 / 0.20);
  --shadow-inset: inset 0 2px 4px oklch(0 0 0 / 0.06);

  /* Brand shadow (for focus rings, primary buttons) */
  --shadow-brand:  0 0 0 3px oklch(0.57 0.22 255 / 0.25);

  /* ═══════════════════════════════════════
     MOTION TOKENS
     ═══════════════════════════════════════ */

  --duration-instant:  50ms;
  --duration-fast:    100ms;
  --duration-normal:  200ms;
  --duration-slow:    300ms;
  --duration-slower:  500ms;

  --ease-default:   cubic-bezier(0.4, 0, 0.2, 1);    /* smooth */
  --ease-in:        cubic-bezier(0.4, 0, 1, 1);
  --ease-out:       cubic-bezier(0, 0, 0.2, 1);
  --ease-bounce:    cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-spring:    cubic-bezier(0.175, 0.885, 0.32, 1.275);

  /* ═══════════════════════════════════════
     LAYOUT
     ═══════════════════════════════════════ */

  --sidebar-width:      240px;
  --sidebar-collapsed:  56px;
  --topbar-height:      48px;
  --panel-width:        360px;   /* details/activity panel */
  --breakpoint-sm:      640px;
  --breakpoint-md:      768px;
  --breakpoint-lg:      1024px;
  --breakpoint-xl:      1280px;

  /* Z-index layers */
  --z-base:       0;
  --z-dropdown:   100;
  --z-sticky:     200;
  --z-overlay:    300;
  --z-modal:      400;
  --z-toast:      500;
  --z-tooltip:    600;
}
```

---

## Dark Mode Override

```css
/* Same file, after @theme block */

[data-theme="dark"] {
  --color-bg:          oklch(0.12 0.01 255);
  --color-surface:     oklch(0.16 0.01 255);
  --color-surface-2:   oklch(0.19 0.015 255);
  --color-surface-3:   oklch(0.22 0.02 255);
  --color-overlay:     oklch(0 0 0 / 0.7);

  --color-border:      oklch(0.28 0.02 255);
  --color-border-2:    oklch(0.35 0.02 255);

  --color-text:        oklch(0.96 0 0);
  --color-text-2:      oklch(0.72 0.01 255);
  --color-text-3:      oklch(0.52 0.01 255);

  --color-primary-subtle: oklch(0.22 0.06 255);

  --color-success-subtle: oklch(0.18 0.06 145);
  --color-warning-subtle: oklch(0.20 0.06 80);
  --color-error-subtle:   oklch(0.20 0.06 25);
  --color-info-subtle:    oklch(0.20 0.06 255);

  /* Shadows need to be stronger in dark mode */
  --shadow-sm:    0 1px 3px oklch(0 0 0 / 0.30);
  --shadow-md:    0 4px 6px oklch(0 0 0 / 0.35);
  --shadow-lg:    0 10px 15px oklch(0 0 0 / 0.40);
}
```

---

## TypeScript Token Export

```typescript
// packages/@clouddrive/tokens/src/index.ts
// Typed token map for use in JS contexts (e.g., Canvas, charting libs)

export const tokens = {
  color: {
    brand: {
      500: 'oklch(0.57 0.22 255)',
    },
    primary: 'var(--color-primary)',
    // ... auto-generated from CSS file via style-dictionary or manual mirror
  },
  spacing: {
    xs: 8, sm: 12, md: 16, lg: 24, xl: 32,
  },
  radius: {
    xs: 2, sm: 4, md: 8, lg: 12, xl: 16, full: 9999,
  },
  font: {
    sans: "'Segoe UI Variable', 'Segoe UI', system-ui, sans-serif",
    mono: "'Cascadia Code', 'Consolas', monospace",
  },
  duration: {
    fast: 100, normal: 200, slow: 300,
  },
} as const satisfies Record<string, unknown>

export type TokenPath = keyof typeof tokens
```

---

## Mantine Compatibility Layer

If any package in the monorepo uses Mantine v9 components (e.g., for a rich editor), add this adapter:

```css
/* packages/@clouddrive/tokens/src/mantine-compat.css
   Maps Mantine's CSS variable names to our tokens */

:root {
  --mantine-color-blue-6:   var(--color-brand-500);
  --mantine-color-blue-7:   var(--color-brand-600);
  --mantine-color-blue-0:   var(--color-brand-50);

  --mantine-font-family:    var(--font-sans);
  --mantine-font-family-monospace: var(--font-mono);

  --mantine-spacing-xs:     var(--spacing-xs);
  --mantine-spacing-sm:     var(--spacing-sm);
  --mantine-spacing-md:     var(--spacing-md);
  --mantine-spacing-lg:     var(--spacing-lg);
  --mantine-spacing-xl:     var(--spacing-xl);

  --mantine-radius-xs:      var(--radius-xs);
  --mantine-radius-sm:      var(--radius-sm);
  --mantine-radius-md:      var(--radius-md);
  --mantine-radius-lg:      var(--radius-lg);
  --mantine-radius-xl:      var(--radius-xl);

  --mantine-shadow-xs:      var(--shadow-xs);
  --mantine-shadow-sm:      var(--shadow-sm);
  --mantine-shadow-md:      var(--shadow-md);
  --mantine-shadow-lg:      var(--shadow-lg);
  --mantine-shadow-xl:      var(--shadow-xl);
}
```

This lets you use `<MantineProvider>` alongside the custom component library without visual inconsistency.
