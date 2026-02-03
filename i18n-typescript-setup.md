# react-i18next TypeScript Setup Guide

## Installation

```bash
npm install i18next react-i18next i18next-browser-languagedetector i18next-http-backend
npm install -D @types/i18next
```

## Configuration

### src/i18n/config.ts

```typescript
import i18n from "i18next";
import { initReactI18next } from "react-i18next";
import LanguageDetector from "i18next-browser-languagedetector";
import Backend from "i18next-http-backend";

// Define namespace types
type Namespaces = "common" | "auth" | "dashboard";

i18n
  .use(Backend)
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    debug: process.env.NODE_ENV === "development",
    fallbackLng: "en",
    supportedLngs: ["en", "de", "fr"],
    ns: ["common", "auth", "dashboard"] as Namespaces[],
    defaultNS: "common",
    backend: {
      loadPath: "/locales/{{lng}}/{{ns}}.json",
    },
    interpolation: {
      escapeValue: false, // React handles escaping
    },
    react: {
      useSuspense: true,
    },
  });

export default i18n;
```

### src/main.tsx

```typescript
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./i18n/config"; // Import config first

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <React.Suspense fallback={<div>Loading...</div>}>
      <App />
    </React.Suspense>
  </React.StrictMode>
);
```

## Type Declarations

### src/types/i18n.d.ts

```typescript
import "i18next";

// Import your translation files for type inference
import common from "../../public/locales/en/common.json";
import auth from "../../public/locales/en/auth.json";
import dashboard from "../../public/locales/en/dashboard.json";

declare module "i18next" {
  interface CustomTypeOptions {
    defaultNS: "common";
    resources: {
      common: typeof common;
      auth: typeof auth;
      dashboard: typeof dashboard;
    };
  }
}
```

## Usage in Components

### Basic Usage

```typescript
import { useTranslation } from "react-i18next";

function LoginForm() {
  const { t } = useTranslation("auth");

  return (
    <form>
      <label>{t("email_label")}</label>
      <input type="email" placeholder={t("email_placeholder")} />

      <label>{t("password_label")}</label>
      <input type="password" />

      <button type="submit">{t("login_button")}</button>
    </form>
  );
}
```

### Multiple Namespaces

```typescript
import { useTranslation } from "react-i18next";

function Header() {
  const { t } = useTranslation(["common", "auth"]);

  return (
    <header>
      <h1>{t("common:app_name")}</h1>
      <button>{t("auth:logout")}</button>
    </header>
  );
}
```

### Trans Component for Rich Text

```typescript
import { Trans, useTranslation } from "react-i18next";

function Welcome() {
  const { t } = useTranslation();

  return (
    <Trans i18nKey="welcome_message">
      Welcome to <strong>our app</strong>! Click <a href="/start">here</a> to begin.
    </Trans>
  );
}
```

### Selector API (i18next v25+)

```typescript
// Enable in config
i18n.init({
  // ...
  typescript: {
    enableSelector: true,
  },
});

// Usage - full type safety
function Dashboard() {
  const { t } = useTranslation("dashboard");

  // Selector syntax - IDE autocomplete on all paths
  return (
    <div>
      <h1>{t($ => $.stats.title)}</h1>
      <p>{t($ => $.stats.description)}</p>
    </div>
  );
}
```

## Translation Files Structure

```
public/
└── locales/
    ├── en/
    │   ├── common.json
    │   ├── auth.json
    │   └── dashboard.json
    └── de/
        ├── common.json
        ├── auth.json
        └── dashboard.json
```

### Example: public/locales/en/auth.json

```json
{
  "email_label": "Email Address",
  "email_placeholder": "Enter your email",
  "password_label": "Password",
  "login_button": "Log In",
  "logout": "Log Out",
  "welcome_back": "Welcome back, {{name}}!",
  "login_error": {
    "invalid_credentials": "Invalid email or password",
    "account_locked": "Account locked. Try again in {{minutes}} minutes."
  }
}
```

### Example: public/locales/de/auth.json

```json
{
  "email_label": "E-Mail-Adresse",
  "email_placeholder": "Geben Sie Ihre E-Mail ein",
  "password_label": "Passwort",
  "login_button": "Anmelden",
  "logout": "Abmelden",
  "welcome_back": "Willkommen zurück, {{name}}!",
  "login_error": {
    "invalid_credentials": "Ungültige E-Mail oder Passwort",
    "account_locked": "Konto gesperrt. Versuchen Sie es in {{minutes}} Minuten erneut."
  }
}
```

## Language Switching

```typescript
import { useTranslation } from "react-i18next";

function LanguageSelector() {
  const { i18n } = useTranslation();

  const languages = [
    { code: "en", label: "English" },
    { code: "de", label: "Deutsch" },
    { code: "fr", label: "Français" },
  ];

  return (
    <select
      value={i18n.language}
      onChange={(e) => i18n.changeLanguage(e.target.value)}
    >
      {languages.map((lang) => (
        <option key={lang.code} value={lang.code}>
          {lang.label}
        </option>
      ))}
    </select>
  );
}
```

## Pluralization

### Translation File

```json
{
  "items_count": "{{count}} item",
  "items_count_other": "{{count}} items",
  "days_remaining": "{{count}} day remaining",
  "days_remaining_other": "{{count}} days remaining"
}
```

### Usage

```typescript
t("items_count", { count: 1 });  // "1 item"
t("items_count", { count: 5 });  // "5 items"
t("items_count", { count: 0 });  // "0 items"
```

## Interpolation

```typescript
// Translation: "Hello, {{name}}! You have {{count}} messages."
t("greeting", { name: "John", count: 5 });
// Output: "Hello, John! You have 5 messages."
```

## Testing

### Mock Setup

```typescript
// src/test/i18n-mock.ts
import i18n from "i18next";
import { initReactI18next } from "react-i18next";

i18n.use(initReactI18next).init({
  lng: "en",
  fallbackLng: "en",
  ns: ["common"],
  defaultNS: "common",
  resources: {
    en: {
      common: {
        // Add minimal translations for tests
        submit: "Submit",
        cancel: "Cancel",
      },
    },
  },
});

export default i18n;
```

### Test File

```typescript
import { render, screen } from "@testing-library/react";
import { I18nextProvider } from "react-i18next";
import i18n from "./i18n-mock";
import MyComponent from "./MyComponent";

test("renders translated text", () => {
  render(
    <I18nextProvider i18n={i18n}>
      <MyComponent />
    </I18nextProvider>
  );

  expect(screen.getByText("Submit")).toBeInTheDocument();
});
```
