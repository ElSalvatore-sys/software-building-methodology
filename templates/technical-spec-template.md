# Technical Specification

**[Feature/Project Name]**

---

## Document Information

| Field | Value |
|-------|-------|
| Author | [Name] |
| Created | [Date] |
| Last Updated | [Date] |
| Status | Draft / Review / Approved |
| Version | 1.0 |
| PRD Reference | [Link to PRD] |

---

## 1. Overview

### 1.1 Summary
[2-3 sentences describing what this technical spec covers]

### 1.2 Goals
- [Goal 1]
- [Goal 2]
- [Goal 3]

### 1.3 Non-Goals
- [Non-goal 1]
- [Non-goal 2]

### 1.4 Background
[Context needed to understand this spec]

---

## 2. Requirements

### 2.1 Functional Requirements
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | [Requirement description] | Must Have |
| FR-2 | [Requirement description] | Must Have |
| FR-3 | [Requirement description] | Should Have |

### 2.2 Non-Functional Requirements
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | Response time | < 200ms |
| NFR-2 | Availability | 99.9% |
| NFR-3 | Throughput | 1000 req/s |

### 2.3 Security Requirements
- [ ] [Security requirement 1]
- [ ] [Security requirement 2]
- [ ] [Security requirement 3]

---

## 3. System Architecture

### 3.1 High-Level Architecture
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│   Server    │────▶│  Database   │
│  (Next.js)  │     │  (API)      │     │ (Supabase)  │
└─────────────┘     └─────────────┘     └─────────────┘
       │                   │
       ▼                   ▼
┌─────────────┐     ┌─────────────┐
│   CDN       │     │  External   │
│  (Vercel)   │     │  Services   │
└─────────────┘     └─────────────┘
```

### 3.2 Component Diagram
[Describe or diagram the components and their relationships]

### 3.3 Technology Stack
| Layer | Technology | Version | Rationale |
|-------|------------|---------|-----------|
| Frontend | Next.js | 14.x | App router, RSC |
| UI | shadcn/ui | latest | Accessible, customizable |
| State | TanStack Query + Zustand | 5.x / 4.x | Server + client state |
| Backend | Supabase | latest | Auth, DB, Storage |
| Database | PostgreSQL | 15 | Reliability, RLS |
| Hosting | Vercel | - | Edge, zero-config |

---

## 4. Data Model

### 4.1 Entity Relationship Diagram
```
┌──────────────┐       ┌──────────────┐
│    users     │       │  workspaces  │
├──────────────┤       ├──────────────┤
│ id (PK)      │       │ id (PK)      │
│ email        │◀──────│ owner_id (FK)│
│ created_at   │       │ name         │
└──────────────┘       │ created_at   │
       │               └──────────────┘
       │                      │
       ▼                      ▼
┌──────────────────────────────────┐
│       workspace_members          │
├──────────────────────────────────┤
│ user_id (FK)                     │
│ workspace_id (FK)                │
│ role                             │
│ joined_at                        │
└──────────────────────────────────┘
```

### 4.2 Database Schema
```sql
-- Table: [table_name]
CREATE TABLE public.[table_name] (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  -- columns
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_[table]_[column] ON public.[table_name]([column]);

-- RLS Policies
ALTER TABLE public.[table_name] ENABLE ROW LEVEL SECURITY;

CREATE POLICY "[policy_name]" ON public.[table_name]
  FOR SELECT
  USING (auth.uid() = user_id);
```

### 4.3 Data Types
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK, not null | Primary identifier |
| [field] | [type] | [constraints] | [description] |

---

## 5. API Design

### 5.1 API Endpoints

#### [Resource Name]
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/[resource]` | List resources | Required |
| POST | `/api/[resource]` | Create resource | Required |
| GET | `/api/[resource]/[id]` | Get single resource | Required |
| PATCH | `/api/[resource]/[id]` | Update resource | Required |
| DELETE | `/api/[resource]/[id]` | Delete resource | Required |

### 5.2 Request/Response Schemas

#### POST /api/[resource]
**Request:**
```typescript
interface CreateResourceRequest {
  name: string
  description?: string
  // other fields
}
```

**Response (201):**
```typescript
interface ResourceResponse {
  id: string
  name: string
  description: string | null
  createdAt: string
  updatedAt: string
}
```

**Errors:**
| Status | Code | Description |
|--------|------|-------------|
| 400 | VALIDATION_ERROR | Invalid input |
| 401 | UNAUTHORIZED | Not authenticated |
| 403 | FORBIDDEN | Not authorized |
| 404 | NOT_FOUND | Resource not found |

### 5.3 Authentication
- All endpoints require JWT authentication via Supabase
- Token passed in `Authorization: Bearer <token>` header
- Session validated server-side

### 5.4 Rate Limiting
| Endpoint | Limit | Window |
|----------|-------|--------|
| POST /api/auth/* | 10 | 1 min |
| GET /api/* | 100 | 1 min |
| POST /api/* | 50 | 1 min |

---

## 6. Component Design

### 6.1 Frontend Components

#### [ComponentName]
```typescript
// Location: src/components/features/[feature]/[component-name].tsx

interface [ComponentName]Props {
  // props
}

export function [ComponentName]({ prop1, prop2 }: [ComponentName]Props) {
  // implementation
}
```

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| prop1 | string | Yes | [Description] |
| prop2 | boolean | No | [Description] |

**State:**
| State | Type | Description |
|-------|------|-------------|
| isLoading | boolean | Loading state |
| data | Resource[] | Fetched data |

### 6.2 Backend Services

#### [ServiceName]
```typescript
// Location: src/services/[service-name].ts

export class [ServiceName] {
  async method1(param: Type): Promise<ReturnType> {
    // implementation
  }

  async method2(param: Type): Promise<ReturnType> {
    // implementation
  }
}
```

**Methods:**
| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| method1 | param: Type | Promise<Type> | [Description] |
| method2 | param: Type | Promise<Type> | [Description] |

---

## 7. Security Design

### 7.1 Authentication Flow
```
User → Login Form → Supabase Auth → JWT Token → Protected Routes
```

### 7.2 Authorization Matrix
| Role | Read | Create | Update | Delete |
|------|------|--------|--------|--------|
| Admin | ✅ | ✅ | ✅ | ✅ |
| Member | ✅ | ✅ | Own | Own |
| Viewer | ✅ | ❌ | ❌ | ❌ |

### 7.3 Data Protection
- [ ] Input validation with Zod
- [ ] Output sanitization
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention (React escaping)
- [ ] CSRF protection

### 7.4 RLS Policies
```sql
-- Users can only see their own data
CREATE POLICY "Users can view own data"
  ON public.[table]
  FOR SELECT
  USING (auth.uid() = user_id);

-- Members can see workspace data
CREATE POLICY "Members can view workspace data"
  ON public.[table]
  FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM workspace_members
      WHERE workspace_members.workspace_id = [table].workspace_id
      AND workspace_members.user_id = auth.uid()
    )
  );
```

---

## 8. Error Handling

### 8.1 Error Codes
| Code | HTTP Status | Description |
|------|-------------|-------------|
| VALIDATION_ERROR | 400 | Invalid input data |
| UNAUTHORIZED | 401 | Authentication required |
| FORBIDDEN | 403 | Permission denied |
| NOT_FOUND | 404 | Resource not found |
| RATE_LIMITED | 429 | Too many requests |
| INTERNAL_ERROR | 500 | Server error |

### 8.2 Error Response Format
```typescript
interface ErrorResponse {
  error: {
    code: string
    message: string
    details?: Record<string, unknown>
  }
}
```

### 8.3 Error Handling Strategy
- Client: Display user-friendly messages
- Server: Log detailed errors to Sentry
- Recovery: Retry transient failures with exponential backoff

---

## 9. Testing Strategy

### 9.1 Test Coverage
| Type | Coverage Target | Tools |
|------|-----------------|-------|
| Unit | 80% | Vitest |
| Integration | 70% | Vitest + MSW |
| E2E | Critical paths | Playwright |

### 9.2 Test Cases
| ID | Description | Type | Priority |
|----|-------------|------|----------|
| TC-1 | [Test case description] | Unit | High |
| TC-2 | [Test case description] | Integration | High |
| TC-3 | [Test case description] | E2E | High |

### 9.3 Test Data
- Test fixtures in `__fixtures__/`
- Factory functions for generating test data
- Isolated test database for integration tests

---

## 10. Performance Considerations

### 10.1 Performance Targets
| Metric | Target | Measurement |
|--------|--------|-------------|
| TTFB | < 200ms | Lighthouse |
| LCP | < 2.5s | Web Vitals |
| API Response | < 100ms | p95 |

### 10.2 Optimization Strategies
- [ ] Database query optimization (indexes)
- [ ] API response caching (Redis)
- [ ] Frontend code splitting
- [ ] Image optimization
- [ ] CDN caching

### 10.3 Scalability
- Horizontal scaling via Vercel
- Database connection pooling
- Caching layer for hot data

---

## 11. Deployment

### 11.1 Deployment Strategy
- Feature branches → Preview deployments
- main branch → Production deployment
- Zero-downtime deployments

### 11.2 Environment Variables
| Variable | Description | Required |
|----------|-------------|----------|
| NEXT_PUBLIC_SUPABASE_URL | Supabase URL | Yes |
| NEXT_PUBLIC_SUPABASE_ANON_KEY | Public key | Yes |
| SUPABASE_SERVICE_ROLE_KEY | Service key | Yes |
| [VARIABLE] | [Description] | Yes/No |

### 11.3 Database Migrations
```bash
# Create migration
supabase migration new [name]

# Apply migrations
supabase db push

# Rollback
supabase db reset
```

---

## 12. Monitoring & Observability

### 12.1 Logging
- Structured logging with context
- Log levels: debug, info, warn, error
- Shipped to [logging service]

### 12.2 Metrics
| Metric | Type | Alert Threshold |
|--------|------|-----------------|
| Error rate | Counter | > 1% |
| Response time | Histogram | p99 > 500ms |
| [Metric] | [Type] | [Threshold] |

### 12.3 Alerting
| Alert | Condition | Channel |
|-------|-----------|---------|
| High error rate | > 1% for 5 min | Slack + PagerDuty |
| Slow response | p99 > 500ms | Slack |

---

## 13. Dependencies

### 13.1 External Services
| Service | Purpose | Fallback |
|---------|---------|----------|
| Supabase | Auth, DB | None (critical) |
| Stripe | Payments | None (critical) |
| Resend | Email | Queue for retry |

### 13.2 Libraries
| Package | Version | Purpose |
|---------|---------|---------|
| next | ^14.0 | Framework |
| @supabase/supabase-js | ^2.0 | Supabase client |
| zod | ^3.0 | Validation |

---

## 14. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk 1] | Medium | High | [Mitigation] |
| [Risk 2] | Low | High | [Mitigation] |

---

## 15. Timeline & Milestones

| Milestone | Target Date | Dependencies |
|-----------|-------------|--------------|
| Design complete | [Date] | PRD approved |
| Implementation complete | [Date] | Design complete |
| Testing complete | [Date] | Implementation |
| Launch | [Date] | Testing complete |

---

## 16. Open Questions

| Question | Owner | Status |
|----------|-------|--------|
| [Question 1] | [Name] | Open/Resolved |
| [Question 2] | [Name] | Open/Resolved |

---

## Appendix

### A. Glossary
| Term | Definition |
|------|------------|
| [Term] | [Definition] |

### B. References
- [Reference 1]
- [Reference 2]

### C. Change Log
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | [Date] | [Name] | Initial draft |

---

## Approval

| Role | Name | Date |
|------|------|------|
| Author | | |
| Tech Lead | | |
| Security | | |

---

*Template Version: 1.0*
