# React Internationalization Best Practices 2024-2025

## Executive Summary

This comprehensive research compares react-i18next, next-intl, and FormatJS for React internationalization, based on production patterns from companies like Airbnb, Spotify, and Netflix.

## Library Comparison

| Feature | react-i18next | next-intl | react-intl (FormatJS) |
|---------|--------------|-----------|----------------------|
| Bundle Size | ~27KB | ~17KB | ~17KB |
| TypeScript Support | Excellent (v25+) | Excellent | Good |
| Server Components | Plugin needed | Native | Limited |
| Learning Curve | Moderate | Low | Moderate |
| Ecosystem | Largest | Next.js focused | Standards-based |

## Recommendation by Use Case

### Use react-i18next when:
- Maximum flexibility needed
- Non-Next.js React apps
- Existing i18next infrastructure
- Need for extensive plugins

### Use next-intl when:
- Next.js App Router
- Prioritizing simplicity
- Server components focus
- Minimal bundle size matters

### Use react-intl when:
- ICU Message Format required
- Standards compliance critical
- Declarative component patterns preferred

## TypeScript Setup (react-i18next)

```typescript
// src/i18n/config.ts
import i18n from "i18next";
import { initReactI18next } from "react-i18next";
import Backend from "i18next-http-backend";
import LanguageDetector from "i18next-browser-languagedetector";

i18n
  .use(Backend)
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    fallbackLng: "en",
    supportedLngs: ["en", "de", "fr"],
    ns: ["common", "auth", "dashboard"],
    defaultNS: "common",
    backend: {
      loadPath: "/locales/{{lng}}/{{ns}}.json",
    },
    interpolation: {
      escapeValue: false,
    },
  });

export default i18n;
```

### Type Declarations

```typescript
// src/types/i18n.d.ts
import "i18next";
import common from "../locales/en/common.json";
import auth from "../locales/en/auth.json";

declare module "i18next" {
  interface CustomTypeOptions {
    defaultNS: "common";
    resources: {
      common: typeof common;
      auth: typeof auth;
    };
  }
}
```

### Selector API (i18next v25+)

```typescript
// Full type safety with selectors
const { t } = useTranslation("common");
t($ => $.welcome.message); // Full autocomplete
```

## Translation File Organization

```
public/locales/
├── en/
│   ├── common.json      # Shared UI elements
│   ├── auth.json        # Authentication
│   ├── dashboard.json   # Dashboard features
│   └── validation.json  # Form validation
├── de/
│   ├── common.json
│   └── ...
```

### Namespace Strategy

1. **common**: Buttons, labels, errors used everywhere
2. **feature-specific**: One namespace per major feature
3. **validation**: All form validation messages
4. **glossary**: Business terms requiring consistent translation

## Performance Optimization

### Lazy Loading Namespaces

```typescript
// Load namespace on demand
const { t } = useTranslation("dashboard", { useSuspense: true });

// Or with React.lazy
const DashboardPage = React.lazy(() =>
  import("./pages/Dashboard").then(module => {
    // Preload translations
    i18n.loadNamespaces("dashboard");
    return module;
  })
);
```

### Bundle Splitting per Language

```typescript
// Dynamic import for language
const loadLanguage = async (lang: string) => {
  const resources = await import(`./locales/${lang}/index.ts`);
  i18n.addResourceBundle(lang, "translation", resources.default);
};
```

## Pluralization

```json
// en/common.json
{
  "items_count": "{{count}} item",
  "items_count_other": "{{count}} items"
}

// de/common.json (German uses same pattern)
{
  "items_count": "{{count}} Artikel",
  "items_count_other": "{{count}} Artikel"
}
```

```typescript
t("items_count", { count: 5 }); // "5 items"
```

## Date/Number Formatting

```typescript
// Use Intl API directly or with formatjs
const formatter = new Intl.NumberFormat("de-DE", {
  style: "currency",
  currency: "EUR",
});
formatter.format(1234.56); // "1.234,56 €"

const dateFormatter = new Intl.DateTimeFormat("de-DE", {
  dateStyle: "long",
});
dateFormatter.format(new Date()); // "24. Januar 2026"
```

## RTL Support

```typescript
// Detect RTL languages
const rtlLanguages = ["ar", "he", "fa", "ur"];
const isRTL = rtlLanguages.includes(i18n.language);

// Apply to document
document.documentElement.dir = isRTL ? "rtl" : "ltr";
document.documentElement.lang = i18n.language;
```

```css
/* Use logical properties */
.sidebar {
  padding-inline-start: 1rem;
  margin-inline-end: 2rem;
}
```

## Testing i18n

```typescript
// Mock for unit tests
jest.mock("react-i18next", () => ({
  useTranslation: () => ({
    t: (key: string) => key,
    i18n: { language: "en" },
  }),
  Trans: ({ children }: any) => children,
}));

// E2E test language switching
test("switches language to German", async ({ page }) => {
  await page.click('[data-testid="language-selector"]');
  await page.click('[data-testid="lang-de"]');
  await expect(page.locator("h1")).toContainText("Willkommen");
});
```

## Sources
- i18next documentation
- next-intl documentation
- FormatJS documentation
- Production patterns from Airbnb, Spotify, Netflix
