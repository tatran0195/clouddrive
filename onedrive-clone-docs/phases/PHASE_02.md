# Phase 02 — Design System Core

**Duration:** 4–5 days  
**Goal:** Full token layer + 20 primitive components production-ready in `@clouddrive/ui`. All components visually aligned with OneDrive's design language.

---

## Checklist

### 2.1 — Token Layer (Complete)

Finalize `packages/tokens/src/tokens.css` with all tokens from DESIGN_TOKENS.md.

Utility helper for class merging (used in every component):
```typescript
// packages/ui/src/lib/cn.ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]): string {
  return twMerge(clsx(inputs))
}
```

### 2.2 — Button Component

```typescript
// packages/ui/src/primitives/Button.tsx
import { forwardRef, type ButtonHTMLAttributes, type ReactNode } from 'react'
import { cn } from '../lib/cn'

export type ButtonVariant = 'filled' | 'outline' | 'subtle' | 'ghost' | 'link'
export type ButtonSize = 'xs' | 'sm' | 'md' | 'lg'

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant
  size?: ButtonSize
  loading?: boolean
  leftIcon?: ReactNode
  rightIcon?: ReactNode
  fullWidth?: boolean
}

const variantStyles: Record<ButtonVariant, string> = {
  filled:  'bg-[--color-primary] text-[--color-primary-text] hover:bg-[--color-primary-hover] active:bg-[--color-primary-active] shadow-xs',
  outline: 'border border-[--color-border-2] bg-transparent text-[--color-text] hover:bg-[--color-surface-3]',
  subtle:  'bg-[--color-primary-subtle] text-[--color-primary] hover:bg-[--color-brand-100]',
  ghost:   'bg-transparent text-[--color-text-2] hover:bg-[--color-surface-3] hover:text-[--color-text]',
  link:    'bg-transparent text-[--color-primary] hover:underline p-0 h-auto',
}

const sizeStyles: Record<ButtonSize, string> = {
  xs: 'h-6  px-2   text-[--text-xs]  gap-1   rounded-[--radius-sm]',
  sm: 'h-7  px-2.5 text-[--text-sm]  gap-1.5 rounded-[--radius-sm]',
  md: 'h-8  px-3   text-[--text-md]  gap-1.5 rounded-[--radius-md]',
  lg: 'h-9  px-4   text-[--text-lg]  gap-2   rounded-[--radius-md]',
}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(({
  variant = 'filled',
  size = 'md',
  loading = false,
  leftIcon,
  rightIcon,
  fullWidth = false,
  disabled,
  className,
  children,
  ...props
}, ref) => {
  return (
    <button
      ref={ref}
      disabled={disabled || loading}
      className={cn(
        'inline-flex items-center justify-center font-[--weight-medium]',
        'transition-colors duration-[--duration-fast] ease-[--ease-default]',
        'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[--color-border-focus]',
        'disabled:opacity-50 disabled:cursor-not-allowed',
        'select-none cursor-pointer',
        variantStyles[variant],
        sizeStyles[size],
        fullWidth && 'w-full',
        className,
      )}
      {...props}
    >
      {loading ? <Spinner size="sm" /> : leftIcon}
      {children}
      {rightIcon}
    </button>
  )
})
Button.displayName = 'Button'
```

### 2.3 — IconButton

```typescript
// packages/ui/src/primitives/IconButton.tsx
interface IconButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  icon: ReactNode
  label: string  // required for aria-label
  variant?: ButtonVariant
  size?: ButtonSize
}

const iconSizeStyles: Record<ButtonSize, string> = {
  xs: 'size-6  rounded-[--radius-sm]',
  sm: 'size-7  rounded-[--radius-sm]',
  md: 'size-8  rounded-[--radius-md]',
  lg: 'size-9  rounded-[--radius-md]',
}
```

### 2.4 — Input / TextInput

```typescript
// packages/ui/src/primitives/Input.tsx
interface InputProps extends InputHTMLAttributes<HTMLInputElement> {
  label?: string
  error?: string
  hint?: string
  leftSection?: ReactNode
  rightSection?: ReactNode
  required?: boolean
}

// Core styles
const inputBase = cn(
  'w-full bg-[--color-bg] border border-[--color-border] rounded-[--radius-md]',
  'text-[--text-md] text-[--color-text] placeholder:text-[--color-text-3]',
  'px-3 h-8 transition-colors duration-[--duration-fast]',
  'focus:outline-none focus:border-[--color-border-focus] focus:ring-2 focus:ring-[--color-brand-500]/20',
  'disabled:opacity-50 disabled:cursor-not-allowed disabled:bg-[--color-surface-2]',
  'aria-[invalid=true]:border-[--color-error] aria-[invalid=true]:ring-[--color-error]/20',
)
```

### 2.5 — Checkbox, Radio, Switch

All follow the same pattern: custom-styled using `appearance-none` + pseudo-elements via Tailwind.

```typescript
// Switch — OneDrive-style pill toggle
interface SwitchProps {
  checked: boolean
  onChange: (checked: boolean) => void
  label?: string
  disabled?: boolean
  size?: 'sm' | 'md'
}
// Pill: w-9 h-5 (sm), w-11 h-6 (md)
// Thumb: translate-x on checked
```

### 2.6 — Badge / Chip

```typescript
type BadgeVariant = 'filled' | 'outline' | 'dot'
type BadgeColor = 'brand' | 'success' | 'warning' | 'error' | 'gray'
type BadgeSize = 'xs' | 'sm' | 'md'

// dot variant: small colored circle before label
// filled: colored background
// outline: colored border + text
```

### 2.7 — Spinner

```typescript
// SVG-based spinning ring, no keyframes library needed
const spinnerSizes = { xs: 12, sm: 16, md: 20, lg: 28 }
// Uses CSS animation: @keyframes spin via Tailwind's animate-spin
```

### 2.8 — Avatar

```typescript
interface AvatarProps {
  src?: string | null
  name: string             // For initials fallback
  size?: 'xs' | 'sm' | 'md' | 'lg' | 'xl'
}

const avatarSizes = { xs: 24, sm: 32, md: 40, lg: 48, xl: 64 }

// Initials: take first char of first + last word
function getInitials(name: string): string {
  const parts = name.trim().split(/\s+/)
  if (parts.length === 1) return parts[0]!.slice(0, 2).toUpperCase()
  return (parts[0]![0]! + parts[parts.length - 1]![0]!).toUpperCase()
}

// Background color: deterministic from name hash
function getAvatarColor(name: string): string {
  const colors = ['--color-brand-500', '--color-success', '--color-file-purple',
                  '--color-file-ppt', '--color-folder-teal', '--color-file-pink']
  const idx = name.split('').reduce((a, c) => a + c.charCodeAt(0), 0) % colors.length
  return `var(${colors[idx]})`
}
```

### 2.9 — Tooltip

```typescript
// Uses @floating-ui/react for positioning
// Props: content, delay=400, placement='top'
// Max width: 240px, small arrow, dark fill
```

### 2.10 — Popover (base for menus, dropdowns)

```typescript
// Uses @floating-ui/react: useFloating + autoUpdate + flip + shift
// Animated with framer-motion: scale + opacity
```

### 2.11 — ContextMenu

```typescript
// Triggered by onContextMenu event
// Uses Popover base
// Items: ContextMenuItem, ContextMenuSeparator, ContextMenuSub

interface ContextMenuItemProps {
  label: string
  icon?: ReactNode
  shortcut?: string    // e.g. "F2", "Del"
  onClick?: () => void
  disabled?: boolean
  danger?: boolean     // Red color for delete items
}
```

### 2.12 — Modal / Dialog

```typescript
// focus-trap-react for focus management
// framer-motion: scale(0.97) → scale(1) + opacity 0→1
// Portal via ReactDOM.createPortal to document.body
// ESC to close, click outside to close (configurable)

interface ModalProps {
  open: boolean
  onClose: () => void
  title: string
  description?: string
  size?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  children: ReactNode
  footer?: ReactNode
}

const modalSizes = {
  sm:   'max-w-sm',
  md:   'max-w-md',
  lg:   'max-w-lg',
  xl:   'max-w-xl',
  full: 'max-w-4xl',
}
```

### 2.13 — Toast System

```typescript
// packages/ui/src/notifications/Toast.tsx

// Zustand store for toast queue (in ui package)
interface ToastItem {
  id: string
  type: 'success' | 'error' | 'warning' | 'info' | 'loading'
  title: string
  description?: string
  duration?: number  // ms, default 4000, 0 = persistent
  action?: { label: string; onClick: () => void }
}

// ToastStack: fixed bottom-right, stacks with AnimatePresence
// Loading toast: spinner icon, replaced by success/error on resolve

// Usage:
export const toast = {
  success: (title: string, opts?: Partial<ToastItem>) => void,
  error:   (title: string, opts?: Partial<ToastItem>) => void,
  warning: (title: string, opts?: Partial<ToastItem>) => void,
  loading: (title: string) => string,  // returns id
  resolve: (id: string, type: 'success' | 'error', title: string) => void,
  dismiss: (id: string) => void,
}
```

### 2.14 — Kbd (Keyboard Shortcut Display)

```tsx
<Kbd>Ctrl</Kbd><Kbd>F</Kbd>
// Renders: pill-shaped monospace labels
```

### 2.15 — StorageMeter

```typescript
interface StorageMeterProps {
  used: number    // bytes
  total: number   // bytes
  className?: string
}

// Color logic:
// < 70% → success green
// 70–90% → warning yellow
// > 90% → error red
// Label: "2.3 GB of 5 GB used"
// formatBytes(bytes): "2.3 GB", "450 MB", etc.
```

### 2.16 — SelectAll Checkbox

Indeterminate state when some (not all) items selected.

### 2.17 — Skeleton Loaders

```typescript
// Animated shimmer placeholders for:
// FileRow skeleton
// FileCard skeleton
// BreadcrumbSkeleton
// AvatarSkeleton

// Base Skeleton component:
<div className="animate-pulse bg-[--color-surface-3] rounded-[--radius-sm]" />
```

### 2.18 — ScrollArea

Custom scrollbar using CSS `::-webkit-scrollbar` styled to match theme.  
Thin (6px), only visible on hover, rounded thumb.

### 2.19 — Separator / Divider

```tsx
<Separator orientation="horizontal" />  // hr equivalent
<Separator orientation="vertical" />    // for toolbars
```

### 2.20 — EmptyState

```typescript
// Used in empty folders, empty search, empty trash
interface EmptyStateProps {
  icon: ReactNode
  title: string
  description?: string
  action?: ReactNode  // Button to create first item
}
```

---

## Testing Setup

```typescript
// packages/ui/src/__tests__/Button.test.tsx
import { describe, it, expect } from 'vitest'
import { render, screen, fireEvent } from '@testing-library/react'
import { Button } from '../primitives/Button'

describe('Button', () => {
  it('renders with label', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByRole('button', { name: 'Click me' })).toBeDefined()
  })

  it('disables when loading', () => {
    render(<Button loading>Save</Button>)
    expect(screen.getByRole('button')).toBeDisabled()
  })

  it('applies variant classes', () => {
    render(<Button variant="outline">Outline</Button>)
    // Check border class applied
  })
})
```

---

## Deliverables

- [ ] All 20 primitive components implemented + exported from `@clouddrive/ui`
- [ ] Full token CSS (`tokens.css` + `mantine-compat.css`) published via package
- [ ] Unit tests for Button, Input, Modal, Toast (coverage > 80%)
- [ ] All components render correctly in `apps/web` dev server
- [ ] Light mode + dark mode toggle works (toggle `data-theme` on `<html>`)
- [ ] No TypeScript errors in `@clouddrive/ui`

---

## Visual Reference

OneDrive design traits to replicate:
- **Buttons:** Slightly rounded (8px), medium weight labels, no uppercase
- **Inputs:** Subtle border, focus ring with brand color glow
- **Modals:** Centered, white/dark, gentle shadow, padded header + body + footer sections
- **Toasts:** Bottom-right stack, colored left border (not full background)
- **Font:** Segoe UI Variable (falls back to system-ui on non-Windows — acceptable)
- **Spacing rhythm:** Everything lands on 4px multiples
- **Motion:** Fast (100–200ms), ease-out curves. No bounce on utility UI.
