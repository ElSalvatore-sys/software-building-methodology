# RTL (Right-to-Left) Support Implementation Guide

## Overview

RTL support is required for languages like Arabic, Hebrew, Persian, and Urdu. Modern CSS logical properties make implementation cleaner than traditional approaches.

## CSS Logical Properties (Recommended Approach)

### Physical vs Logical Properties

| Physical (LTR-only) | Logical (RTL-aware) |
|---------------------|---------------------|
| `margin-left` | `margin-inline-start` |
| `margin-right` | `margin-inline-end` |
| `padding-left` | `padding-inline-start` |
| `padding-right` | `padding-inline-end` |
| `left` | `inset-inline-start` |
| `right` | `inset-inline-end` |
| `text-align: left` | `text-align: start` |
| `text-align: right` | `text-align: end` |
| `border-left` | `border-inline-start` |
| `float: left` | `float: inline-start` |

## Tailwind CSS RTL Setup

### Option 1: Built-in Logical Utilities (Tailwind v3.3+)

```html
<!-- Use 'start' and 'end' instead of 'left' and 'right' -->
<div class="ms-4 me-2 ps-6 pe-4">
  <!-- ms = margin-inline-start, me = margin-inline-end -->
  <!-- ps = padding-inline-start, pe = padding-inline-end -->
</div>

<!-- Positioning -->
<div class="start-0 end-4">
  <!-- start = inset-inline-start, end = inset-inline-end -->
</div>
```

### Option 2: RTL/LTR Modifiers

```html
<!-- Explicit LTR/RTL variants -->
<div class="ltr:ml-4 rtl:mr-4">
  Content
</div>
```

### Option 3: tailwindcss-vanilla-rtl Plugin

```bash
npm install tailwindcss-vanilla-rtl
```

```javascript
// tailwind.config.js
module.exports = {
  plugins: [
    require('tailwindcss-vanilla-rtl'),
  ],
}
```

This plugin automatically converts standard utilities to logical properties:
- `ml-4` becomes `margin-inline-start: 1rem`
- `pr-2` becomes `padding-inline-end: 0.5rem`

### Option 4: tailwindcss-rtl Plugin

```bash
npm install tailwindcss-rtl
```

```javascript
// tailwind.config.js
module.exports = {
  plugins: [
    require('tailwindcss-rtl'),
  ],
}
```

Usage:
```html
<div class="ps-6 pe-4">
  <!-- ps = padding-start, pe = padding-end -->
</div>
```

## HTML Setup

```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
  <head>
    <meta charset="UTF-8" />
  </head>
  <body>
    <!-- Content automatically flows RTL -->
  </body>
</html>
```

## React Implementation

### Language Direction Context

```typescript
// src/context/DirectionContext.tsx
import { createContext, useContext, useEffect, useState } from "react";

const RTL_LANGUAGES = ["ar", "he", "fa", "ur"];

interface DirectionContextType {
  direction: "ltr" | "rtl";
  isRTL: boolean;
}

const DirectionContext = createContext<DirectionContextType>({
  direction: "ltr",
  isRTL: false,
});

export function DirectionProvider({
  language,
  children,
}: {
  language: string;
  children: React.ReactNode;
}) {
  const isRTL = RTL_LANGUAGES.includes(language);
  const direction = isRTL ? "rtl" : "ltr";

  useEffect(() => {
    document.documentElement.dir = direction;
    document.documentElement.lang = language;
  }, [direction, language]);

  return (
    <DirectionContext.Provider value={{ direction, isRTL }}>
      {children}
    </DirectionContext.Provider>
  );
}

export function useDirection() {
  return useContext(DirectionContext);
}
```

### Conditional Styles Based on Direction

```typescript
import { useDirection } from "@/context/DirectionContext";

function Sidebar() {
  const { isRTL } = useDirection();

  return (
    <aside
      className={`
        fixed top-0 h-full w-64 bg-white shadow-lg
        ${isRTL ? "right-0" : "left-0"}
      `}
    >
      {/* Sidebar content */}
    </aside>
  );
}
```

## Component Mirroring

### Icons That Need Flipping

Some icons have directional meaning and should be mirrored in RTL:
- Arrows (→ should become ←)
- Navigation icons (back, forward)
- List/menu icons
- Progress indicators

```tsx
function DirectionalIcon({ icon: Icon, className }: Props) {
  const { isRTL } = useDirection();

  return (
    <Icon
      className={`${className} ${isRTL ? "transform scale-x-[-1]" : ""}`}
    />
  );
}
```

### Icons That Should NOT Flip

- Checkmarks
- Plus/minus signs
- Universal symbols
- Brand logos

## Bidirectional Text Handling

```css
/* Isolate bidirectional text */
.user-content {
  unicode-bidi: isolate;
}

/* Embed with explicit direction */
.ltr-embed {
  unicode-bidi: embed;
  direction: ltr;
}
```

```tsx
// Phone numbers, code, etc. should stay LTR
<span dir="ltr" className="unicode-bidi-embed">
  +1 (555) 123-4567
</span>
```

## Testing RTL Layouts

### Playwright E2E Tests

```typescript
import { test, expect } from "@playwright/test";

test.describe("RTL Layout", () => {
  test.beforeEach(async ({ page }) => {
    await page.goto("/");
    await page.click('[data-testid="language-selector"]');
    await page.click('[data-testid="lang-ar"]');
  });

  test("sidebar appears on right side in RTL", async ({ page }) => {
    const sidebar = page.locator('[data-testid="sidebar"]');
    const box = await sidebar.boundingBox();
    expect(box?.x).toBeGreaterThan(page.viewportSize()!.width / 2);
  });

  test("text aligns to right in RTL", async ({ page }) => {
    const heading = page.locator("h1");
    const styles = await heading.evaluate((el) =>
      window.getComputedStyle(el).textAlign
    );
    expect(styles).toBe("right");
  });
});
```

## Common RTL Issues Checklist

- [ ] Sidebar/navigation position flipped
- [ ] Text alignment correct
- [ ] Icons with direction meaning are mirrored
- [ ] Form labels align correctly with inputs
- [ ] Dropdowns open in correct direction
- [ ] Scrollbars on correct side
- [ ] Progress bars fill from right
- [ ] Breadcrumbs order reversed
- [ ] Pagination arrows mirrored
- [ ] Tables scroll correctly

## Resources

- [Flowbite RTL Guide](https://flowbite.com/docs/customize/rtl/)
- [tailwindcss-vanilla-rtl](https://github.com/thibaudcolas/tailwindcss-vanilla-rtl)
- [tailwindcss-rtl](https://github.com/20lives/tailwindcss-rtl)
- [MDN: CSS Logical Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Logical_Properties)
