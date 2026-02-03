# Existing Project Analyzer

> **Purpose**: Analyze any existing codebase to identify gaps, generate improvement roadmaps, and safely upgrade projects to 100% completion WITHOUT breaking production.

---

## Quick Start

```bash
# Paste this into Claude Code for any existing project:
"Analyze my project at [PATH] using the EXISTING-PROJECT-ANALYZER.md methodology. 
Create a test environment first, then generate a complete health report."
```

---

## Phase 0: Safety First - Test Environment Setup

**CRITICAL: NEVER modify production code directly. Always work in isolation.**

### Step 0.1: Create Analysis Branch

```bash
cd [PROJECT_PATH]
git checkout -b analysis/health-check-$(date +%Y%m%d)
git push -u origin analysis/health-check-$(date +%Y%m%d)
```

### Step 0.2: Verification

```bash
# Confirm you're on analysis branch
git branch --show-current  # Should show: analysis/health-check-*
```

---

## Phase 1: Codebase Structure Analysis

### 1.1 Project Overview Scan

```markdown
## Project Structure Report

### Files Analysis
- [ ] Total files: ___
- [ ] TypeScript files: ___
- [ ] Test files: ___
- [ ] Component files: ___

### Directory Structure
- [ ] src/ organization matches standards?
- [ ] components/ follows atomic or feature-based design?
- [ ] hooks/ properly organized?
- [ ] services/ or api/ layer exists?
- [ ] types/ centralized?

### Configuration Files
- [ ] tsconfig.json - strict mode enabled?
- [ ] vite.config.ts or next.config.js - optimized?
- [ ] tailwind.config.js - properly extended?
- [ ] .eslintrc - rules enforced?
```

### 1.2 Dependency Health Check

```bash
# Check for outdated packages
npm outdated

# Check for security vulnerabilities
npm audit

# Check for unused dependencies
npx depcheck
```

---

## Phase 2: Database Analysis

### 2.1 Schema Health Check

```sql
-- Get all tables and their row counts
SELECT 
  schemaname,
  relname as table_name,
  n_live_tup as row_count
FROM pg_stat_user_tables
ORDER BY n_live_tup DESC;

-- Check for tables without primary keys
SELECT table_name 
FROM information_schema.tables t
WHERE table_schema = 'public'
AND NOT EXISTS (
  SELECT 1 FROM information_schema.table_constraints tc
  WHERE tc.table_name = t.table_name
  AND tc.constraint_type = 'PRIMARY KEY'
);
```

### 2.2 Column Naming Check (Critical - learned from Bloghead)

```sql
-- Check for any remaining German column names or camelCase
SELECT table_name, column_name 
FROM information_schema.columns 
WHERE table_schema = 'public'
AND (column_name LIKE '%ä%' OR column_name LIKE '%ö%' OR column_name LIKE '%ü%' 
     OR column_name ~ '[A-Z]');
```

### 2.3 RLS Policy Audit

```sql
-- List all tables and their RLS status
SELECT 
  tablename,
  rowsecurity
FROM pg_tables
WHERE schemaname = 'public';

-- Get all RLS policies
SELECT 
  tablename,
  policyname,
  cmd
FROM pg_policies
WHERE schemaname = 'public'
ORDER BY tablename;
```

---

## Phase 3: API Layer Analysis

### 3.1 API Endpoint Inventory

```markdown
| Method | Path | Auth Required? | Validation? | Error Handling? |
|--------|------|----------------|-------------|-----------------|
| | | | | |
```

### 3.2 Error Handling Audit

```markdown
## Error Handling Analysis

### Global Error Handling
- [ ] Error boundary component exists?
- [ ] API error interceptor configured?
- [ ] Error tracking integrated?

### Per-Feature Error Handling
| Feature | Try/Catch? | User Feedback? | Logging? |
|---------|------------|----------------|----------|
| | | | |
```

---

## Phase 4: Frontend Analysis

### 4.1 Component Health Check

```markdown
| Component | Props Typed? | Tests? | Accessible? | Responsive? |
|-----------|--------------|--------|-------------|-------------|
| | | | | |
```

### 4.2 TypeScript Quality

```bash
# Find any 'any' types (should be zero)
grep -r ": any" --include="*.ts" --include="*.tsx" src/
```

---

## Phase 5: Testing Analysis

### 5.1 Test Coverage Report

```bash
# Run coverage report
npm run test:coverage

# Run E2E tests
npm run test:e2e
```

### 5.2 Coverage Template

```markdown
| Category | Current | Target | Gap |
|----------|---------|--------|-----|
| Statements | ___% | 80% | |
| Branches | ___% | 75% | |
| Functions | ___% | 80% | |
| Lines | ___% | 80% | |
```

---

## Phase 6: Security Analysis

### 6.1 Security Checklist

```markdown
### Authentication
- [ ] Password hashing secure?
- [ ] Session management correct?
- [ ] OAuth implementation correct?

### Data Protection
- [ ] Input sanitization?
- [ ] SQL injection prevention?
- [ ] XSS prevention?

### Secrets Management
- [ ] No hardcoded secrets in code?
- [ ] Environment variables used?
- [ ] .env files gitignored?

### GDPR/DSGVO (German Market)
- [ ] Privacy policy page?
- [ ] Cookie consent (opt-in)?
- [ ] Data export capability?
- [ ] Data deletion capability?
- [ ] Impressum page?
```

---

## Phase 7: Performance Analysis

### 7.1 Performance Metrics

```markdown
### Lighthouse Scores
| Metric | Score | Target | Status |
|--------|-------|--------|--------|
| Performance | | 90+ | |
| Accessibility | | 90+ | |
| Best Practices | | 90+ | |
| SEO | | 90+ | |

### Core Web Vitals
| Metric | Current | Target | Status |
|--------|---------|--------|--------|
| LCP | | <2.5s | |
| FID | | <100ms | |
| CLS | | <0.1 | |
```

---

## Phase 8: Gap Analysis Summary

After completing all phases, generate this summary:

```markdown
# PROJECT HEALTH REPORT: [Project Name]
Generated: [Date]

## Overall Health Score: ___/100

### Category Scores
| Category | Score | Weight | Weighted |
|----------|-------|--------|----------|
| Codebase Structure | /10 | 10% | |
| Database Design | /10 | 15% | |
| API Layer | /10 | 15% | |
| Frontend | /10 | 15% | |
| Testing | /10 | 15% | |
| Security | /10 | 15% | |
| Performance | /10 | 10% | |
| Documentation | /10 | 5% | |
| **TOTAL** | | | **/100** |

## Critical Issues (Fix Immediately)
1. 
2. 
3. 

## High Priority Issues (Fix This Week)
1. 
2. 
3. 

## Medium Priority Issues (Fix This Month)
1. 
2. 
3. 

## Improvement Roadmap

### Week 1: Critical Fixes
- [ ] Task - Est: X hours
- [ ] Task - Est: X hours

### Week 2-3: High Priority
- [ ] Task - Est: X hours
- [ ] Task - Est: X hours

### Month 1: Medium Priority
- [ ] Task - Est: X hours
- [ ] Task - Est: X hours

## Total Effort to 100%
| Category | Hours |
|----------|-------|
| Critical fixes | |
| High priority | |
| Medium priority | |
| **Total** | |
```

---

## Safety Verification Before Merge

**NEVER merge analysis branch without:**

1. [ ] All new tests passing
2. [ ] No regression in existing tests  
3. [ ] TypeScript strict mode passing
4. [ ] Manual verification of critical paths
5. [ ] Code review completed

```bash
# Final verification before merge
npm run typecheck
npm run lint
npm run test
npm run build

# If all pass, create PR
git push origin analysis/health-check-*
# Create PR in GitHub, request review
```

---

## Quick Commands

```bash
# Full analysis (takes 30-60 minutes)
"Run complete project analysis on [PATH]"

# Quick health check (5-10 minutes)
"Run quick health check on [PATH] - critical issues only"

# Specific area analysis
"Analyze database schema and RLS policies for [PATH]"
"Analyze test coverage for [PATH]"
"Analyze security posture for [PATH]"
```
