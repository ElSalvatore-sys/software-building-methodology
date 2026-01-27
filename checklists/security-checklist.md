# Security Checklist

**Comprehensive Security Review for SaaS Applications**

---

## Overview

This checklist covers all security aspects of a SaaS application. Use it during development, before launch, and periodically after launch.

---

## 1. Authentication Security

### Password Handling
- [ ] Passwords hashed with bcrypt/Argon2 (Supabase default)
- [ ] Minimum password length: 8+ characters
- [ ] Password complexity requirements (optional)
- [ ] Rate limiting on login attempts
- [ ] Account lockout after failed attempts
- [ ] No password in logs or error messages

### Session Management
- [ ] Secure session tokens (HttpOnly, Secure, SameSite)
- [ ] Session timeout configured
- [ ] Session invalidation on logout
- [ ] Session invalidation on password change
- [ ] Single session or multi-session policy enforced
- [ ] Session token rotation after login

### Multi-Factor Authentication
- [ ] MFA option available (TOTP)
- [ ] Recovery codes generated
- [ ] MFA enforcement for admin users
- [ ] Backup verification method

### OAuth Security
- [ ] State parameter used (CSRF protection)
- [ ] Redirect URI validation
- [ ] Token storage secure
- [ ] Scopes minimized

---

## 2. Authorization Security

### Access Control
- [ ] Role-Based Access Control (RBAC) implemented
- [ ] Principle of least privilege followed
- [ ] Permission checks on every request
- [ ] No direct object references exposed
- [ ] Resource ownership verified

### Row Level Security (Supabase)
```sql
-- Verify RLS is enabled on all tables
SELECT tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public';

-- All should have rowsecurity = true
```

- [ ] RLS enabled on all sensitive tables
- [ ] Policies for SELECT, INSERT, UPDATE, DELETE
- [ ] Policies tested with different user roles
- [ ] No bypass through service role in client code
- [ ] Admin access properly restricted

### API Security
- [ ] Authentication required for protected routes
- [ ] Authorization checked for each endpoint
- [ ] API keys not exposed in client code
- [ ] Rate limiting on all endpoints
- [ ] Input validation on all parameters

---

## 3. Data Security

### Data at Rest
- [ ] Database encryption enabled
- [ ] File storage encryption enabled
- [ ] Backup encryption enabled
- [ ] Sensitive data fields encrypted
- [ ] Encryption keys properly managed

### Data in Transit
- [ ] HTTPS enforced (HSTS)
- [ ] TLS 1.2+ only
- [ ] Valid SSL certificates
- [ ] Certificate auto-renewal configured
- [ ] No mixed content

### Data Handling
- [ ] Sensitive data identified and classified
- [ ] PII minimized (data minimization)
- [ ] Data retention policy defined
- [ ] Secure deletion implemented
- [ ] No sensitive data in URLs

### Secrets Management
- [ ] No secrets in code
- [ ] No secrets in version control
- [ ] Environment variables used
- [ ] Secrets rotated regularly
- [ ] Different secrets per environment

---

## 4. Input Validation

### Server-Side Validation
- [ ] All input validated on server
- [ ] Type validation (Zod schemas)
- [ ] Length validation
- [ ] Format validation (email, URL, etc.)
- [ ] Range validation (numbers, dates)
- [ ] Whitelist validation where possible

### SQL Injection Prevention
- [ ] Parameterized queries used (Supabase handles)
- [ ] No raw SQL with user input
- [ ] ORM/query builder used
- [ ] Input sanitization for any raw queries

### XSS Prevention
- [ ] Output encoding/escaping (React handles)
- [ ] Content-Security-Policy header
- [ ] No dangerouslySetInnerHTML with user input
- [ ] Sanitize any HTML from user input
- [ ] HttpOnly cookies for sensitive data

### CSRF Prevention
- [ ] CSRF tokens on forms
- [ ] SameSite cookie attribute
- [ ] Origin/Referer header validation
- [ ] Double-submit cookie pattern

### File Upload Security
- [ ] File type validation (server-side)
- [ ] File size limits
- [ ] Malware scanning (if critical)
- [ ] No execution of uploaded files
- [ ] Secure storage location
- [ ] Randomized file names

---

## 5. Security Headers

### HTTP Headers Configuration
```typescript
// next.config.js headers
const securityHeaders = [
  {
    key: 'X-DNS-Prefetch-Control',
    value: 'on'
  },
  {
    key: 'Strict-Transport-Security',
    value: 'max-age=63072000; includeSubDomains; preload'
  },
  {
    key: 'X-Frame-Options',
    value: 'DENY'
  },
  {
    key: 'X-Content-Type-Options',
    value: 'nosniff'
  },
  {
    key: 'Referrer-Policy',
    value: 'strict-origin-when-cross-origin'
  },
  {
    key: 'Permissions-Policy',
    value: 'camera=(), microphone=(), geolocation=()'
  },
  {
    key: 'Content-Security-Policy',
    value: "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; ..."
  }
]
```

### Headers Checklist
- [ ] Strict-Transport-Security (HSTS)
- [ ] X-Frame-Options (DENY)
- [ ] X-Content-Type-Options (nosniff)
- [ ] X-XSS-Protection (legacy, but include)
- [ ] Referrer-Policy
- [ ] Permissions-Policy
- [ ] Content-Security-Policy

---

## 6. API Security

### Rate Limiting
- [ ] Rate limits on authentication endpoints
- [ ] Rate limits on API endpoints
- [ ] Rate limits on file uploads
- [ ] User-based rate limiting
- [ ] IP-based rate limiting
- [ ] Appropriate limits per endpoint

### Rate Limit Configuration
| Endpoint | Limit | Window |
|----------|-------|--------|
| /api/auth/* | 10 | 1 min |
| /api/users/* | 100 | 1 min |
| /api/tasks/* | 1000 | 1 min |
| /api/upload | 10 | 1 min |

### Error Handling
- [ ] No stack traces in production
- [ ] No sensitive data in errors
- [ ] Generic error messages for security failures
- [ ] Detailed errors only in logs
- [ ] Proper HTTP status codes

### API Documentation Security
- [ ] No sensitive examples
- [ ] No real API keys in docs
- [ ] Auth required for API docs (if internal)

---

## 7. Third-Party Security

### Dependencies
- [ ] Dependencies audited (`npm audit`)
- [ ] No known vulnerabilities
- [ ] Dependencies pinned (lockfile)
- [ ] Regular updates scheduled
- [ ] Automated vulnerability scanning (Dependabot)

### Third-Party Services
- [ ] Vendor security reviewed
- [ ] API keys properly scoped
- [ ] Data processing agreements signed
- [ ] Webhook signatures verified
- [ ] Minimal permissions granted

### Subprocessors (GDPR)
| Service | Purpose | Data Access |
|---------|---------|-------------|
| Supabase | Database, Auth | All user data |
| Stripe | Payments | Payment info |
| Resend | Email | Email addresses |
| Vercel | Hosting | Request logs |

---

## 8. Monitoring & Logging

### Security Logging
- [ ] Authentication attempts logged
- [ ] Authorization failures logged
- [ ] Sensitive actions logged (admin, delete)
- [ ] Security events timestamped
- [ ] User ID included in logs
- [ ] IP address logged (with consent)

### Log Security
- [ ] No sensitive data in logs (passwords, tokens)
- [ ] Logs stored securely
- [ ] Log access restricted
- [ ] Log retention policy defined
- [ ] Log tampering prevented

### Monitoring
- [ ] Failed login monitoring
- [ ] Unusual activity alerts
- [ ] Rate limit breach alerts
- [ ] Error spike alerts
- [ ] Security event dashboards

---

## 9. Infrastructure Security

### Network Security
- [ ] Firewall rules configured
- [ ] Unnecessary ports closed
- [ ] Database not publicly accessible
- [ ] VPC/private networking (if applicable)

### Server Security
- [ ] OS/runtime updated
- [ ] Unnecessary services disabled
- [ ] SSH key-based auth (if applicable)
- [ ] Auto-updates enabled

### Deployment Security
- [ ] CI/CD pipeline secured
- [ ] Secrets in CI/CD protected
- [ ] Build artifacts verified
- [ ] Deployment access restricted

---

## 10. Incident Response

### Preparation
- [ ] Incident response plan documented
- [ ] Security contacts identified
- [ ] Communication templates ready
- [ ] Backup restoration tested

### Detection
- [ ] Security monitoring active
- [ ] Alert thresholds set
- [ ] On-call rotation defined

### Response Procedures
1. Identify and contain
2. Investigate root cause
3. Eradicate threat
4. Recover systems
5. Document and learn

---

## Security Testing

### Automated Testing
- [ ] SAST (Static Analysis) in CI
- [ ] DAST (Dynamic Analysis) periodically
- [ ] Dependency scanning in CI
- [ ] Secret scanning in CI

### Manual Testing
- [ ] Authentication bypass attempts
- [ ] Authorization bypass attempts
- [ ] SQL injection testing
- [ ] XSS testing
- [ ] CSRF testing
- [ ] File upload testing

### Tools
```bash
# Dependency audit
npm audit

# Security headers check
curl -I https://your-app.com

# OWASP ZAP (manual)
# Burp Suite (manual)
# nuclei (automated)
```

---

## Compliance Considerations

### GDPR
- [ ] Data minimization
- [ ] Purpose limitation
- [ ] Consent management
- [ ] Right to access
- [ ] Right to erasure
- [ ] Data breach notification process

### PCI DSS (if handling cards)
- [ ] Use Stripe/payment processor (reduces scope)
- [ ] No card data stored
- [ ] TLS enforced
- [ ] Security awareness training

---

## Security Review Schedule

| Review | Frequency |
|--------|-----------|
| Dependency audit | Weekly (automated) |
| Access review | Monthly |
| Security headers | Monthly |
| Penetration testing | Annually |
| Security training | Annually |

---

## Sign-Off

### Security Review
- [ ] All critical items addressed
- [ ] Known risks documented
- [ ] Mitigations in place

**Reviewed by:** _________ **Date:** _________

**Risk Level:** Low / Medium / High

---

*Checklist Version: 1.0*
