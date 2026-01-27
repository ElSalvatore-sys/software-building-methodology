# Pre-Development Checklist

**Complete Before Starting Any SaaS Project**

---

## Overview

This checklist ensures all prerequisites are in place before beginning development. Skip nothing - each item prevents future problems.

---

## 1. Requirements & Planning

### Product Requirements
- [ ] PRD (Product Requirements Document) written
- [ ] User personas defined
- [ ] User stories documented
- [ ] Success metrics identified
- [ ] MVP scope clearly defined
- [ ] Feature prioritization complete (MoSCoW)

### Technical Requirements
- [ ] Tech stack confirmed
- [ ] Scalability requirements understood
- [ ] Performance targets defined
- [ ] Security requirements documented
- [ ] Integration requirements listed
- [ ] Data requirements mapped

### RAG Search
```bash
# Search for similar projects
rag_search_knowledge_base(query="SaaS project requirements")
```

---

## 2. Design & UX

### Design Assets
- [ ] Wireframes/mockups available
- [ ] Design system defined
- [ ] Color palette chosen
- [ ] Typography selected
- [ ] Responsive breakpoints defined
- [ ] Component inventory created

### User Experience
- [ ] User flows documented
- [ ] Navigation structure defined
- [ ] Error states designed
- [ ] Loading states designed
- [ ] Empty states designed
- [ ] Accessibility requirements known

### RAG Search
```bash
rag_search_knowledge_base(query="UI design system patterns", source_id="cbc3e84e-ec9c-4c29-8b34-5b2fedb66341")
```

---

## 3. Infrastructure Access

### Development Tools
- [ ] GitHub repository created
- [ ] Branch strategy defined (main, develop, feature)
- [ ] Code review process established
- [ ] CI/CD approach planned

### Service Accounts
- [ ] Supabase project created
- [ ] Vercel account ready
- [ ] Domain registered
- [ ] DNS access available

### Third-Party Services
- [ ] Stripe account created
- [ ] Resend account created (email)
- [ ] Sentry account created (monitoring)
- [ ] PostHog account created (analytics)

### Environment Variables
```bash
# Document all required env vars
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
RESEND_API_KEY=
SENTRY_DSN=
POSTHOG_KEY=
```

---

## 4. Database Planning

### Schema Design
- [ ] Entity relationships mapped
- [ ] Tables identified
- [ ] Primary keys defined
- [ ] Foreign keys defined
- [ ] Indexes planned
- [ ] Multi-tenancy strategy chosen

### Security
- [ ] RLS (Row Level Security) strategy defined
- [ ] Authentication requirements clear
- [ ] Authorization model documented
- [ ] Sensitive data identified
- [ ] Encryption requirements known

### RAG Search
```bash
rag_search_knowledge_base(query="Supabase RLS multi-tenant", source_id="5a3db7f2-e92c-45b0-a5c0-0067d4b0f5a1")
```

---

## 5. Authentication Planning

### Auth Methods
- [ ] Email/password required?
- [ ] Google OAuth required?
- [ ] GitHub OAuth required?
- [ ] Magic link required?
- [ ] SSO required?

### User Management
- [ ] User roles defined
- [ ] Permissions matrix created
- [ ] Onboarding flow designed
- [ ] Password requirements set
- [ ] Session management planned

---

## 6. Business Requirements

### Pricing Model
- [ ] Pricing tiers defined
- [ ] Features per tier documented
- [ ] Free tier limits set
- [ ] Trial period decided
- [ ] Annual discount planned?

### Legal Requirements
- [ ] Terms of Service drafted
- [ ] Privacy Policy drafted
- [ ] GDPR compliance needed?
- [ ] Cookie policy drafted
- [ ] Target markets identified

### German Market (if applicable)
- [ ] Impressum requirements known
- [ ] Datenschutzerklärung drafted
- [ ] German payment methods needed?
- [ ] German language required?

---

## 7. Team & Communication

### Team Setup
- [ ] Roles assigned (dev, design, PM)
- [ ] Communication channels set (Slack, etc.)
- [ ] Meeting cadence established
- [ ] Decision-making process clear

### Documentation
- [ ] Documentation location set (Notion, etc.)
- [ ] Code style guide adopted
- [ ] Git commit conventions agreed
- [ ] PR template created

---

## 8. Timeline & Milestones

### Project Planning
- [ ] MVP deadline set
- [ ] Phase milestones defined
- [ ] Buffer time included
- [ ] Dependencies identified
- [ ] Risk assessment done

### Milestone Template
| Milestone | Target Date | Dependencies |
|-----------|-------------|--------------|
| Foundation complete | Week 2 | Requirements |
| Core features done | Week 6 | Foundation |
| Beta ready | Week 8 | Core features |
| Launch | Week 10 | Beta testing |

---

## 9. Development Environment

### Local Setup
- [ ] Node.js version specified (20+)
- [ ] Package manager chosen (npm/pnpm)
- [ ] Editor config set (.editorconfig)
- [ ] ESLint config ready
- [ ] Prettier config ready
- [ ] TypeScript config ready

### Required CLI Tools
```bash
# Verify installations
node --version  # 20+
npm --version   # 10+
git --version
supabase --version
vercel --version
```

---

## 10. Knowledge Base Setup

### Archon Project
- [ ] Project created in Archon
- [ ] Tasks created for each phase
- [ ] Knowledge sources identified
- [ ] Code snippets bookmarked

### Documentation Sources
- [ ] Supabase docs bookmarked
- [ ] Next.js docs bookmarked
- [ ] Stripe docs bookmarked
- [ ] shadcn/ui docs bookmarked

---

## Checklist Summary

| Category | Items | Complete |
|----------|-------|----------|
| Requirements | 12 | [ ] |
| Design | 12 | [ ] |
| Infrastructure | 11 | [ ] |
| Database | 11 | [ ] |
| Authentication | 10 | [ ] |
| Business | 12 | [ ] |
| Team | 8 | [ ] |
| Timeline | 5 | [ ] |
| Dev Environment | 8 | [ ] |
| Knowledge Base | 5 | [ ] |
| **Total** | **94** | [ ] |

---

## Sign-Off

Before proceeding to Phase 0, confirm:

- [ ] All critical items complete
- [ ] Blockers identified and assigned
- [ ] Team aligned on scope
- [ ] Timeline realistic

**Approved by:** _________________ **Date:** _________

---

*Checklist Version: 1.0*
