# Foundational Design System

A comprehensive design system built for Chakra UI and Next.js applications.

## Overview

This design system provides:
- **Design Tokens** — Colors, typography, spacing, shadows, and border radius in JSON format
- **Component Library** — Copy-paste ready component code with Chakra UI
- **Page Patterns** — Complete page layout templates
- **Font Assets** — Basier Circle font files with CSS declarations

## Quick Start

### 1. Install Dependencies

```bash
npm install @chakra-ui/react @emotion/react @emotion/styled framer-motion feather-icons-react
```

### 2. Copy Theme Configuration

Copy the theme from `docs/DESIGN-SYSTEM.md` and create your theme file:

```javascript
// src/theme/index.js
import { extendTheme } from "@chakra-ui/react";

const theme = extendTheme({
  // Paste theme configuration here
});

export default theme;
```

### 3. Set Up Fonts

Copy the font files from `assets/fonts/` to your `public/fonts/` directory, then import the CSS:

```css
/* In your global CSS */
@import './fonts/fonts.css';
```

### 4. Wrap Your App

```jsx
// src/app/layout.js
import { ChakraProvider } from "@chakra-ui/react";
import theme from "@/theme";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <ChakraProvider theme={theme}>
          {children}
        </ChakraProvider>
      </body>
    </html>
  );
}
```

## Directory Structure

```
foundational-design-system/
├── README.md                    # This file
├── tokens/                      # JSON design tokens
│   ├── colors.json             # Color palette
│   ├── typography.json         # Font configuration
│   ├── spacing.json            # Spacing scale
│   ├── shadows.json            # Box shadows
│   ├── radii.json              # Border radius
│   └── index.json              # Combined tokens
├── docs/
│   ├── DESIGN-SYSTEM.md        # Full design system documentation
│   ├── COMPONENTS.md           # Component library with code
│   └── PAGE-PATTERNS.md        # Page layout templates
└── assets/
    └── fonts/                  # Basier Circle font files
        └── fonts.css           # @font-face declarations
```

## Key Design Tokens

### Colors

| Token | Hex | Usage |
|-------|-----|-------|
| Primary | `#0A090B` | Buttons, text, icons |
| Secondary | `#7F7D83` | Muted text |
| Background | `#F7F6F3` | Page backgrounds |
| Border | `#E5E5E5` | Dividers, borders |
| Accent | `#6366F1` | Interactive elements |
| Success | `#10B981` | Success states |
| Danger | `#EF4444` | Error states |

### Typography

- **Font Family:** Basier Circle (fallback: Inter, sans-serif)
- **Base Size:** 16px
- **Weights:** 400, 500, 600, 700

### Component Sizes

| Component | Height |
|-----------|--------|
| Button (md) | 44px |
| Input | 48px |
| Large Button | 56px |

## Documentation

- [Design System](/docs/DESIGN-SYSTEM.md) — Complete token reference
- [Components](/docs/COMPONENTS.md) — Component library with code
- [Page Patterns](/docs/PAGE-PATTERNS.md) — Page layout templates

## Tech Stack

- **Framework:** Next.js 15+
- **UI Library:** Chakra UI v2
- **Icons:** Feather Icons (via feather-icons-react)
- **Animations:** Framer Motion

## License

Usage is permitted for personal and commercial projects.
