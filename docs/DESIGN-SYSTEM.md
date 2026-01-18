# Foundational Design System

A comprehensive design system built with Chakra UI and Next.js.

## Table of Contents

- [Colors](#colors)
- [Typography](#typography)
- [Spacing](#spacing)
- [Border Radius](#border-radius)
- [Shadows](#shadows)
- [Chakra UI Theme](#chakra-ui-theme)

---

## Colors

### Brand Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `brand.primary` | `#0A090B` | Primary dark color, buttons, text |
| `brand.secondary` | `#7F7D83` | Secondary gray, muted text |
| `brand.tertiary` | `#F1F1F1` | Light gray backgrounds |

### Background Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `bg.main` | `#FFFFFF` | Main background |
| `bg.secondary` | `#F1F1F1` | Secondary backgrounds, hover states |
| `bg.tertiary` | `#FAFAFA` | Subtle backgrounds |
| `bg.warm` | `#F7F6F3` | Warm white for landing pages |

### Text Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `text.primary` | `#0A090B` | Primary text |
| `text.secondary` | `#707070` | Secondary/muted text |
| `text.tertiary` | `#B3B1B6` | Placeholder text, disabled |

### Border Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `border.default` | `#E5E5E5` | Default borders |
| `border.focus` | `#0A090B` | Focus state borders |

### Accent Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `accent.default` | `#6366F1` | Interactive elements (indigo) |
| `accent.hover` | `#4F46E5` | Hover state |
| `accent.light` | `#E0E7FF` | Light accent backgrounds |
| `accent.blue` | `#005EF4` | Highlights, tags |
| `accent.blueHover` | `#1751D0` | Blue buttons |

### Semantic Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `semantic.success` | `#10B981` | Success states |
| `semantic.danger` | `#EF4444` | Error states, destructive |
| `semantic.warning` | `#EA8901` | Warning states |

### Button-Specific Colors

```javascript
// Primary Button
bg: "#141414"
bgHover: "#2A2A2A"
bgActive: "#000000"
text: "#FFFFFF"

// Secondary Button
bg: "#F5F5F5"
bgHover: "#EBEBEB"
bgActive: "#E0E0E0"
text: "#141414"

// Destructive Button
bg: "#EF4444"
bgHover: "#DC2626"
bgActive: "#B91C1C"
text: "#FFFFFF"

// Disabled State
bg: "#E5E5E5"
text: "#7F7D83"
```

---

## Typography

### Font Family

```css
font-family: 'Basier Circle', sans-serif;
/* Fallback */
font-family: 'Inter', sans-serif;
```

### Font Sizes

| Token | Size | Usage |
|-------|------|-------|
| `xs` | 14px | Small text, captions |
| `sm` | 15px | Body small |
| `md` | 16px | Body default |
| `lg` | 18px | Large body |
| `xl` | 20px | Subheadings |
| `2xl` | 24px | H2 headings |
| `3xl` | 32px | H1 headings |

### Font Weights

| Token | Weight | Usage |
|-------|--------|-------|
| `normal` | 400 | Body text |
| `medium` | 500 | Labels, emphasis |
| `semibold` | 600 | Buttons, headings |
| `bold` | 700 | Strong emphasis |

### Text Styles

#### H1
```css
font-size: 28px;
line-height: 40px;
font-weight: 600;
letter-spacing: -0.576px;
```

#### H2
```css
font-size: 24px;
line-height: 32px;
font-weight: 600;
letter-spacing: -0.192px;
```

#### H3
```css
font-size: 20px;
line-height: 32px;
font-weight: 500;
letter-spacing: -0.192px;
```

#### Body
```css
font-size: 16px;
line-height: 24px;
font-weight: 400;
letter-spacing: 0.144px;
```

#### Body Small
```css
font-size: 14px;
line-height: 20px;
font-weight: 400;
letter-spacing: 0.196px;
```

#### Form Label
```css
font-size: 16px;
line-height: 24px;
font-weight: 500;
letter-spacing: -0.128px;
margin-bottom: 6px;
```

---

## Spacing

### Scale

| Token | Size |
|-------|------|
| `xs` | 4px |
| `sm` | 8px |
| `md` | 12px |
| `lg` | 16px |
| `xl` | 20px |
| `2xl` | 24px |
| `3xl` | 32px |
| `4xl` | 48px |
| `5xl` | 60px |

### Component Spacing

| Component | Property | Value |
|-----------|----------|-------|
| Button | padding-x | 24px (md), 32px (lg) |
| Button | height | 44px |
| Input | padding-x | 16px |
| Input | height | 48px |
| Card | padding | 16px |
| Modal | padding | 24px |
| Section | padding-y | 80px (py={20}) |
| Container | max-width | 1200px |

---

## Border Radius

| Token | Size | Usage |
|-------|------|-------|
| `sm` | 6px | Badges, small elements |
| `md` | 8px | Cards, menus |
| `lg` | 12px | Modals |
| `xl` | 16px | Inputs, large cards |
| `full` | 9999px | Buttons, pills |

### Component-Specific

| Component | Radius |
|-----------|--------|
| Button (pill) | 9999px |
| Button (square) | 8px |
| Input | 16px |
| Input (search) | 24px |
| Card | 8px |
| Modal | 12px |
| Badge | 6px |
| Avatar | 50% |

---

## Shadows

| Token | Value | Usage |
|-------|-------|-------|
| `xs` | `0 1px 2px 0 rgba(10, 9, 11, 0.05)` | Subtle elevation |
| `sm` | `0 1px 2px 0 rgba(10, 9, 11, 0.05)` | Cards |
| `md` | `0 4px 6px -1px rgba(10, 9, 11, 0.1), 0 2px 4px -1px rgba(10, 9, 11, 0.06)` | Hover states |
| `lg` | `0 10px 15px -3px rgba(10, 9, 11, 0.1), 0 4px 6px -2px rgba(10, 9, 11, 0.05)` | Dropdowns, modals |
| `xl` | `0 20px 25px -5px rgba(10, 9, 11, 0.1), 0 10px 10px -5px rgba(10, 9, 11, 0.04)` | Large modals |
| `focus` | `0 0 0 3px rgba(10, 9, 11, 0.1)` | Focus rings |

### Card Shadow

```css
box-shadow: 0px 1px 2px rgba(24, 24, 28, 0.06), 0px 0px 2px rgba(24, 24, 28, 0.03);
```

---

## Chakra UI Theme

### Complete Theme Configuration

```javascript
import { extendTheme } from "@chakra-ui/react";

const theme = extendTheme({
  colors: {
    brand: {
      primary: "#0A090B",
      secondary: "#7F7D83",
      tertiary: "#F1F1F1",
    },
    bg: {
      main: "#FFFFFF",
      secondary: "#F1F1F1",
      tertiary: "#FAFAFA",
    },
    border: {
      default: "#E5E5E5",
      focus: "#0A090B",
    },
    text: {
      primary: "#0A090B",
      secondary: "#707070",
      tertiary: "#B3B1B6",
    },
    accent: {
      default: "#6366F1",
      hover: "#4F46E5",
      light: "#E0E7FF",
    },
    semantic: {
      success: "#10B981",
      danger: "#EF4444",
      warning: "#EA8901",
    },
  },

  fonts: {
    heading: `'Basier Circle', sans-serif`,
    body: `'Basier Circle', sans-serif`,
  },

  fontSizes: {
    xs: "14px",
    sm: "15px",
    md: "16px",
    lg: "18px",
    xl: "20px",
    "2xl": "24px",
    "3xl": "32px",
  },

  fontWeights: {
    normal: 400,
    medium: 500,
    semibold: 600,
    bold: 700,
  },

  space: {
    xs: "4px",
    sm: "8px",
    md: "12px",
    lg: "16px",
    xl: "20px",
    "2xl": "24px",
    "3xl": "32px",
  },

  radii: {
    sm: "6px",
    md: "8px",
    lg: "12px",
    xl: "16px",
    full: "9999px",
  },

  shadows: {
    sm: "0 1px 2px 0 rgba(10, 9, 11, 0.05)",
    md: "0 4px 6px -1px rgba(10, 9, 11, 0.1), 0 2px 4px -1px rgba(10, 9, 11, 0.06)",
    lg: "0 10px 15px -3px rgba(10, 9, 11, 0.1), 0 4px 6px -2px rgba(10, 9, 11, 0.05)",
    focus: "0 0 0 3px rgba(10, 9, 11, 0.1)",
  },

  styles: {
    global: {
      "html, body": {
        fontFamily: "body",
        bg: "bg.main",
        color: "text.primary",
      },
    },
  },
});

export default theme;
```

---

## Transitions

Standard transition used throughout:

```css
transition: all 0.2s ease;
```

For buttons and links:
```css
transition: background-color 0.15s cubic-bezier(0, 0, 0.2, 1), color 0.15s cubic-bezier(0, 0, 0.2, 1);
```

---

## CSS Variables (Optional)

For use outside Chakra UI:

```css
:root {
  /* Colors */
  --color-primary: #0A090B;
  --color-secondary: #7F7D83;
  --color-tertiary: #F1F1F1;
  --color-bg-main: #FFFFFF;
  --color-bg-secondary: #F1F1F1;
  --color-bg-warm: #F7F6F3;
  --color-text-primary: #0A090B;
  --color-text-secondary: #707070;
  --color-border: #E5E5E5;
  --color-accent: #6366F1;
  --color-success: #10B981;
  --color-danger: #EF4444;
  --color-warning: #EA8901;

  /* Typography */
  --font-family: 'Basier Circle', sans-serif;
  --font-size-base: 16px;

  /* Spacing */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 12px;
  --space-lg: 16px;
  --space-xl: 20px;

  /* Border Radius */
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgba(10, 9, 11, 0.05);
  --shadow-md: 0 4px 6px -1px rgba(10, 9, 11, 0.1), 0 2px 4px -1px rgba(10, 9, 11, 0.06);
  --shadow-lg: 0 10px 15px -3px rgba(10, 9, 11, 0.1), 0 4px 6px -2px rgba(10, 9, 11, 0.05);
}
```
