# Getting Started with Foundational Design System

A step-by-step guide to implementing this design system in a new project.

## Prerequisites

- Node.js 18+
- Next.js 13+ (App Router recommended)

## Installation

### Step 1: Create a New Project

```bash
npx create-next-app@latest my-app
cd my-app
```

### Step 2: Install Dependencies

```bash
npm install @chakra-ui/react @emotion/react @emotion/styled framer-motion
npm install feather-icons-react
```

### Step 3: Set Up Fonts

1. Copy the font files from `assets/fonts/` to `public/fonts/` in your project
2. Create `src/app/fonts/fonts.css`:

```css
@font-face {
  font-family: 'Basier Circle';
  src: url('/fonts/basiercircle-regular-webfont.ttf') format('truetype');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'Basier Circle';
  src: url('/fonts/basiercircle-medium-webfont.ttf') format('truetype');
  font-weight: 500;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'Basier Circle';
  src: url('/fonts/basiercircle-semibold-webfont.ttf') format('truetype');
  font-weight: 600;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'Basier Circle';
  src: url('/fonts/basiercircle-bold-webfont.ttf') format('truetype');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
```

3. Import in `src/app/globals.css`:

```css
@import './fonts/fonts.css';

@tailwind base;
@tailwind components;
@tailwind utilities;
```

### Step 4: Create Theme File

Create `src/app/theme/index.js`:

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

  components: {
    Button: {
      baseStyle: {
        fontWeight: "semibold",
        borderRadius: "full",
        transition: "all 0.2s ease",
      },
      sizes: {
        md: {
          fontSize: "16px",
          px: "24px",
          h: "44px",
        },
      },
      variants: {
        primary: {
          bg: "#141414",
          color: "#FFFFFF",
          _hover: { bg: "#2A2A2A" },
          _disabled: { bg: "#E5E5E5", color: "#7F7D83", opacity: 1 },
        },
        secondary: {
          bg: "#F5F5F5",
          color: "#141414",
          _hover: { bg: "#EBEBEB" },
        },
        destructive: {
          bg: "#EF4444",
          color: "#FFFFFF",
          _hover: { bg: "#DC2626" },
        },
      },
      defaultProps: {
        variant: "primary",
        size: "md",
      },
    },

    Input: {
      variants: {
        outline: {
          field: {
            bg: "#F5F5F5",
            border: "2px solid transparent",
            borderRadius: "16px",
            h: "48px",
            _focus: { borderColor: "#141414", bg: "#F5F5F5" },
            _placeholder: { color: "#7F7D83" },
          },
        },
      },
      defaultProps: {
        variant: "outline",
      },
    },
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

### Step 5: Create Chakra Provider

Create `src/app/providers.js`:

```javascript
"use client";

import { ChakraProvider } from "@chakra-ui/react";
import theme from "@/app/theme";

export function Providers({ children }) {
  return <ChakraProvider theme={theme}>{children}</ChakraProvider>;
}
```

### Step 6: Update Layout

Update `src/app/layout.js`:

```javascript
import { Providers } from "./providers";
import "./globals.css";

export const metadata = {
  title: "My App",
  description: "Built with Foundational Design System",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

### Step 7: Test It Out

Update `src/app/page.js`:

```javascript
"use client";

import { Box, Button, Heading, Text, VStack, Input } from "@chakra-ui/react";

export default function Home() {
  return (
    <Box bg="#F7F6F3" minH="100vh" py={20}>
      <VStack spacing={8} maxW="400px" mx="auto">
        <Heading>Welcome</Heading>
        <Text color="text.secondary">
          This is using the Foundational Design System
        </Text>
        <Input placeholder="Enter your email" />
        <Button w="100%">Get Started</Button>
        <Button variant="secondary" w="100%">Learn More</Button>
      </VStack>
    </Box>
  );
}
```

## Using Components

Browse the [Components Documentation](/docs/COMPONENTS.md) for copy-paste ready code:

- Buttons (Primary, Secondary, Destructive, Ghost)
- Form Inputs (Text, Search, Textarea, Select)
- Modals (Standard, Feedback, Welcome)
- Navigation (TopNav, PublicNav, SettingsNav)
- Cards (Basic, Feature, Pricing)
- Feedback (Alerts, Badges, Progress, Toasts)

## Using Page Patterns

Browse the [Page Patterns Documentation](/docs/PAGE-PATTERNS.md) for full page templates:

- Landing Page
- Login / Signup Pages
- Privacy Policy / Terms of Service
- Dashboard Layout
- Settings Layout

## Design Tokens

Import JSON tokens for use in other tools:

```javascript
import colors from 'foundational-design-system/tokens/colors.json';
import typography from 'foundational-design-system/tokens/typography.json';
import spacing from 'foundational-design-system/tokens/spacing.json';
```

## Tips

1. **Always use theme tokens** — Instead of hardcoding colors like `#0A090B`, use `brand.primary`
2. **Use the Button variants** — `variant="primary"`, `variant="secondary"`, `variant="destructive"`
3. **Consistent spacing** — Use the spacing scale: `xs`, `sm`, `md`, `lg`, `xl`, `2xl`, `3xl`
4. **Typography** — Use `fontWeight="semibold"` for emphasis, not `bold`
5. **Border radius** — Use `borderRadius="full"` for pill buttons, `borderRadius="lg"` for cards
