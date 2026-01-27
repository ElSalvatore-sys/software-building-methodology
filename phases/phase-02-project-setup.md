# Phase 2: Project Setup

**Scaffolding, Tooling, and CI/CD Configuration**

---

## Overview

Initialize the project with proper tooling, deploy to production infrastructure, and establish CI/CD pipeline. Goal: Production deployment within Day 1.

---

## Prerequisites

- [ ] Phase 1 (Planning) completed
- [ ] Tech stack decisions documented
- [ ] Conventions established
- [ ] GitHub account ready
- [ ] Vercel account ready
- [ ] Supabase account ready

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 3, Section 3.1

**Key Principles:**
- "Ship to production within Week 1"
- "Continuous deployment from the start"
- "TypeScript strict mode always"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Repository creation | github | - | `npx @modelcontextprotocol/server-github` |
| File operations | filesystem | - | `npx @modelcontextprotocol/server-filesystem` |
| Deployment | vercel | - | `npx vercel-mcp` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| Vite setup | "Vite React TypeScript configuration" | 22832de63c03f570 |
| Next.js setup | "Next.js app router setup" | bfc6571e30a39cec |
| Tailwind setup | "Tailwind CSS installation" | 310b3e71be09852d |
| shadcn/ui | "shadcn init setup" | ec33815e5a584d70 |
| GitHub Actions | "GitHub Actions workflow" | 322d314481009e44 |

---

## Step-by-Step Execution

### Step 1: Initialize Project

**For React + Vite (SPA):**
```bash
npm create vite@latest my-saas -- --template react-ts
cd my-saas
npm install
```

**For Next.js:**
```bash
npx create-next-app@latest my-saas --typescript --tailwind --eslint --app
cd my-saas
```

**MCP:** github
```bash
# Create repository
gh repo create my-saas --public --source=. --push
```

**Verification:**
- [ ] Project initialized
- [ ] Git repository created
- [ ] Initial commit pushed

---

### Step 2: Configure TypeScript Strict Mode

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="TypeScript strict configuration",
    source_id="22832de63c03f570"  # Vite
)
```

Update `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,

    /* Bundler mode */
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",

    /* Strict mode - NON-NEGOTIABLE */
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,

    /* Path aliases */
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

**Verification:**
- [ ] Strict mode enabled
- [ ] No TypeScript errors
- [ ] Path aliases configured

---

### Step 3: Set Up TailwindCSS

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="Tailwind CSS Vite setup",
    source_id="310b3e71be09852d"  # Tailwind CSS
)
```

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

Update `tailwind.config.js`:

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  darkMode: ["class"],
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        secondary: {
          DEFAULT: "hsl(var(--secondary))",
          foreground: "hsl(var(--secondary-foreground))",
        },
        muted: {
          DEFAULT: "hsl(var(--muted))",
          foreground: "hsl(var(--muted-foreground))",
        },
        accent: {
          DEFAULT: "hsl(var(--accent))",
          foreground: "hsl(var(--accent-foreground))",
        },
      },
    },
  },
  plugins: [],
}
```

Update `src/index.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --primary: 262.1 83.3% 57.8%;
    --primary-foreground: 210 40% 98%;
    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;
    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;
    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;
    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 262.1 83.3% 57.8%;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;
    --primary: 262.1 83.3% 57.8%;
    --primary-foreground: 210 40% 98%;
    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;
    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;
    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;
    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 262.1 83.3% 57.8%;
  }
}
```

**Verification:**
- [ ] Tailwind configured
- [ ] CSS variables set
- [ ] Dark mode ready

---

### Step 4: Set Up shadcn/ui

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="shadcn init configuration",
    source_id="ec33815e5a584d70"  # shadcn/ui
)
```

```bash
npx shadcn@latest init
```

Configuration choices:
- Style: Default
- Base color: Zinc or Slate
- CSS variables: Yes
- Components path: `src/components/ui`

Install essential components:

```bash
npx shadcn@latest add button
npx shadcn@latest add input
npx shadcn@latest add card
npx shadcn@latest add dialog
npx shadcn@latest add dropdown-menu
npx shadcn@latest add toast
npx shadcn@latest add form
npx shadcn@latest add label
```

**Verification:**
- [ ] shadcn initialized
- [ ] Essential components installed
- [ ] Components render correctly

---

### Step 5: Create Folder Structure

```bash
mkdir -p src/{components/{ui,layout,features},pages,services,hooks,context,types,lib,styles}
```

Create structure:

```
src/
├── components/
│   ├── ui/              # shadcn/ui components (auto-generated)
│   ├── layout/          # Header, Footer, Sidebar, Layout
│   └── features/        # Feature-specific components
├── pages/               # Route pages
├── services/            # API service layer
├── hooks/               # Custom React hooks
├── context/             # React context providers
├── types/               # TypeScript type definitions
├── lib/                 # Utility functions
│   └── utils.ts         # shadcn utils (auto-generated)
└── styles/              # Additional global styles
```

Create `src/lib/utils.ts` if not created:

```typescript
import { type ClassValue, clsx } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

**Verification:**
- [ ] Folder structure created
- [ ] Utils file exists

---

### Step 6: Configure Environment Variables

Create `.env.example`:

```env
# Supabase
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGc...

# App
VITE_APP_URL=http://localhost:5173

# Optional (add when needed)
# VITE_STRIPE_PUBLISHABLE_KEY=pk_test_...
# VITE_SENTRY_DSN=https://...
```

Create `.env.local` (gitignored):

```env
VITE_SUPABASE_URL=your-actual-url
VITE_SUPABASE_ANON_KEY=your-actual-key
VITE_APP_URL=http://localhost:5173
```

Update `.gitignore`:

```
# Environment
.env
.env.local
.env.*.local

# Dependencies
node_modules

# Build
dist

# IDE
.idea
.vscode

# OS
.DS_Store
```

**Verification:**
- [ ] `.env.example` created
- [ ] `.env.local` created with real values
- [ ] `.gitignore` updated

---

### Step 7: Set Up ESLint and Prettier

```bash
npm install -D eslint @typescript-eslint/eslint-plugin @typescript-eslint/parser
npm install -D prettier eslint-config-prettier eslint-plugin-prettier
npm install -D eslint-plugin-react eslint-plugin-react-hooks
```

Create `.eslintrc.cjs`:

```javascript
module.exports = {
  root: true,
  env: { browser: true, es2020: true },
  extends: [
    'eslint:recommended',
    '@typescript-eslint/recommended',
    'plugin:react-hooks/recommended',
    'prettier',
  ],
  ignorePatterns: ['dist', '.eslintrc.cjs'],
  parser: '@typescript-eslint/parser',
  plugins: ['react-refresh'],
  rules: {
    'react-refresh/only-export-components': [
      'warn',
      { allowConstantExport: true },
    ],
    '@typescript-eslint/no-unused-vars': 'error',
    '@typescript-eslint/no-explicit-any': 'warn',
  },
}
```

Create `.prettierrc`:

```json
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100
}
```

Add scripts to `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "format": "prettier --write \"src/**/*.{ts,tsx,css,json}\"",
    "preview": "vite preview"
  }
}
```

**Verification:**
- [ ] ESLint configured
- [ ] Prettier configured
- [ ] `npm run lint` passes
- [ ] `npm run format` works

---

### Step 8: Deploy to Production

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="Vercel deployment configuration",
    source_id="1ec5cc80b7b3d933"  # Vercel
)
```

**MCP:** vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel

# Set environment variables
vercel env add VITE_SUPABASE_URL
vercel env add VITE_SUPABASE_ANON_KEY
vercel env add VITE_APP_URL

# Deploy to production
vercel --prod
```

**Verification:**
- [ ] Vercel project connected
- [ ] Environment variables set
- [ ] Production URL accessible
- [ ] HTTPS working

---

### Step 9: Set Up GitHub Actions CI

**Archon Search:**
```python
mcp__archon__rag_search_knowledge_base(
    query="GitHub Actions CI workflow",
    source_id="322d314481009e44"  # GitHub Actions
)
```

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint-and-build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Type check
        run: npx tsc --noEmit

      - name: Build
        run: npm run build
        env:
          VITE_SUPABASE_URL: ${{ secrets.VITE_SUPABASE_URL }}
          VITE_SUPABASE_ANON_KEY: ${{ secrets.VITE_SUPABASE_ANON_KEY }}
          VITE_APP_URL: https://your-app.vercel.app
```

Add secrets to GitHub repository:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

**Verification:**
- [ ] GitHub Actions workflow created
- [ ] Secrets configured
- [ ] CI passes on push

---

### Step 10: Set Up Error Tracking (Sentry)

```bash
npm install @sentry/react
```

Create `src/lib/sentry.ts`:

```typescript
import * as Sentry from '@sentry/react'

export function initSentry() {
  if (import.meta.env.VITE_SENTRY_DSN) {
    Sentry.init({
      dsn: import.meta.env.VITE_SENTRY_DSN,
      environment: import.meta.env.MODE,
      integrations: [
        Sentry.browserTracingIntegration(),
        Sentry.replayIntegration(),
      ],
      tracesSampleRate: 1.0,
      replaysSessionSampleRate: 0.1,
      replaysOnErrorSampleRate: 1.0,
    })
  }
}
```

Update `src/main.tsx`:

```typescript
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App'
import { initSentry } from './lib/sentry'
import './index.css'

initSentry()

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
```

**Verification:**
- [ ] Sentry installed
- [ ] Error tracking working
- [ ] Test error logged

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Project initialized with TypeScript strict mode
- [ ] TailwindCSS configured
- [ ] shadcn/ui installed with essential components
- [ ] Folder structure created
- [ ] Environment variables configured
- [ ] ESLint and Prettier working
- [ ] Production deployment live
- [ ] CI pipeline passing
- [ ] Error tracking configured

### Automated Checks

```bash
# All these should pass
npm run lint
npm run build
npx tsc --noEmit

# Verify deployment
curl -I https://your-app.vercel.app
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| TypeScript errors on build | Strict mode catching issues | Fix errors, don't disable strict |
| Tailwind not working | Missing content paths | Check tailwind.config.js content array |
| shadcn components unstyled | CSS not imported | Ensure index.css is imported |
| Vercel build fails | Missing env vars | Add all VITE_* vars to Vercel |
| GitHub Actions fails | Secrets not set | Add secrets in repo settings |

---

## Files Created/Modified

- `package.json` - Dependencies and scripts
- `tsconfig.json` - TypeScript configuration
- `tailwind.config.js` - Tailwind configuration
- `src/index.css` - Global styles
- `.env.example` - Environment template
- `.eslintrc.cjs` - ESLint configuration
- `.prettierrc` - Prettier configuration
- `.github/workflows/ci.yml` - CI pipeline
- `src/lib/sentry.ts` - Error tracking
- `src/components/ui/*` - shadcn components

---

## Next Phase

→ [Phase 3: Database Design](./phase-03-database-design.md)

---

*Phase 2 establishes the foundation for all future development.*
