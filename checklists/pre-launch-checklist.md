# Pre-Launch Checklist

**Complete Before Going Live**

---

## Overview

This comprehensive checklist ensures your SaaS is ready for real users. Every item has been battle-tested. Skip nothing.

---

## 1. Technical Readiness

### Infrastructure
- [ ] Production environment deployed
- [ ] Database production instance ready
- [ ] CDN configured and caching
- [ ] SSL certificates valid and auto-renewing
- [ ] DNS fully propagated
- [ ] Load balancer configured (if needed)
- [ ] Auto-scaling configured (if needed)

### Performance
- [ ] Load testing completed (2x expected traffic)
- [ ] Core Web Vitals in green (LCP < 2.5s, FID < 100ms, CLS < 0.1)
- [ ] Lighthouse score > 90
- [ ] Database queries optimized (no N+1)
- [ ] Images optimized and lazy loaded
- [ ] Code splitting implemented
- [ ] Caching strategy in place

### Security
- [ ] Security headers configured (CSP, HSTS, etc.)
- [ ] Rate limiting active
- [ ] RLS policies verified and tested
- [ ] SQL injection prevented
- [ ] XSS prevention in place
- [ ] CSRF protection enabled
- [ ] Secrets rotated from development
- [ ] Dependency vulnerabilities scanned

### Reliability
- [ ] Error tracking configured (Sentry)
- [ ] Uptime monitoring active
- [ ] Health check endpoint working
- [ ] Backup and restore tested
- [ ] Failover tested (if applicable)
- [ ] Rollback procedure documented and tested

---

## 2. Feature Completeness

### Core Features
- [ ] All MVP features working
- [ ] Edge cases handled
- [ ] Error states display properly
- [ ] Loading states display properly
- [ ] Empty states display properly

### Authentication
- [ ] Sign up works (all methods)
- [ ] Sign in works (all methods)
- [ ] Password reset works
- [ ] Email verification works
- [ ] OAuth flows work
- [ ] Session management working
- [ ] Logout works properly

### Payments (if applicable)
- [ ] Checkout flow works
- [ ] All payment methods work
- [ ] Subscription creation works
- [ ] Subscription upgrade/downgrade works
- [ ] Subscription cancellation works
- [ ] Webhook handling tested
- [ ] Invoices generate correctly
- [ ] Tax handling verified

### Email
- [ ] Welcome email sends
- [ ] Password reset email sends
- [ ] Notification emails send
- [ ] Unsubscribe works
- [ ] Email templates render correctly
- [ ] SPF/DKIM/DMARC configured
- [ ] Deliverability tested

---

## 3. User Experience

### Onboarding
- [ ] First-time user experience smooth
- [ ] Onboarding checklist works
- [ ] Tutorial/guide available
- [ ] Quick wins achievable
- [ ] Help tooltips present

### Navigation
- [ ] All links work
- [ ] 404 page exists and is helpful
- [ ] Back button works as expected
- [ ] Deep linking works
- [ ] Breadcrumbs accurate (if used)

### Accessibility
- [ ] Keyboard navigation works
- [ ] Screen reader compatible
- [ ] Color contrast passes (WCAG AA)
- [ ] Focus indicators visible
- [ ] Alt text on images
- [ ] Form labels present
- [ ] Error messages accessible

### Responsive Design
- [ ] Mobile layout works
- [ ] Tablet layout works
- [ ] Desktop layout works
- [ ] Touch targets adequate (44x44px min)
- [ ] No horizontal scroll

### Cross-Browser
- [ ] Chrome works
- [ ] Firefox works
- [ ] Safari works
- [ ] Edge works
- [ ] Mobile Safari works
- [ ] Mobile Chrome works

---

## 4. Legal & Compliance

### Legal Pages
- [ ] Terms of Service published
- [ ] Privacy Policy published
- [ ] Cookie Policy published
- [ ] Acceptable Use Policy (if needed)
- [ ] Refund Policy published

### GDPR Compliance
- [ ] Cookie consent implemented
- [ ] Data processing documented
- [ ] Data export working
- [ ] Data deletion working
- [ ] Consent records stored
- [ ] Sub-processors listed

### German Market (if applicable)
- [ ] Impressum present and complete
- [ ] Datenschutzerklärung in German
- [ ] German payment methods available
- [ ] Widerrufsbelehrung (if B2C)

---

## 5. Business Readiness

### Pricing & Plans
- [ ] Pricing page accurate
- [ ] Feature comparison clear
- [ ] Free tier limits enforced
- [ ] Paid features gated correctly
- [ ] Upgrade prompts working

### Analytics
- [ ] Page views tracking
- [ ] Event tracking configured
- [ ] Conversion tracking working
- [ ] Funnel analytics set up
- [ ] Goal tracking configured

### Support
- [ ] Help documentation published
- [ ] FAQ section complete
- [ ] Support email configured
- [ ] Contact form working
- [ ] Support process documented
- [ ] First response SLA defined

---

## 6. Marketing Readiness

### Marketing Site
- [ ] Homepage compelling
- [ ] Features page complete
- [ ] Pricing page clear
- [ ] About page present
- [ ] CTA buttons working

### SEO
- [ ] Title tags optimized
- [ ] Meta descriptions set
- [ ] Open Graph tags added
- [ ] Twitter cards configured
- [ ] Schema markup added
- [ ] Sitemap.xml generated
- [ ] Robots.txt configured
- [ ] Canonical URLs set

### Social Proof
- [ ] Testimonials (if available)
- [ ] Case studies (if available)
- [ ] Trust badges (if applicable)
- [ ] Company logos (if applicable)

---

## 7. Monitoring & Alerting

### Monitoring Setup
- [ ] Uptime monitoring active
- [ ] Error rate monitoring
- [ ] Performance monitoring
- [ ] Database monitoring
- [ ] API monitoring

### Alerts Configured
| Alert | Threshold | Channel |
|-------|-----------|---------|
| Site down | Any | Slack + PagerDuty |
| Error rate > 1% | 5 min | Slack |
| Response time > 2s | 5 min | Slack |
| Database connections > 80% | - | Slack |
| CPU/Memory > 80% | - | Slack |

### Dashboards Ready
- [ ] System health dashboard
- [ ] Business metrics dashboard
- [ ] Error tracking dashboard

---

## 8. Operations

### Documentation
- [ ] Architecture documented
- [ ] API documentation complete
- [ ] Deployment process documented
- [ ] Runbooks written
- [ ] On-call procedures defined

### Incident Response
- [ ] Severity levels defined
- [ ] Response procedures documented
- [ ] Communication templates ready
- [ ] Status page configured
- [ ] Escalation path clear

### Backup & Recovery
- [ ] Database backup automated
- [ ] Backup verification tested
- [ ] Recovery procedure tested
- [ ] Recovery time measured
- [ ] Recovery point acceptable

---

## 9. Launch Day Preparation

### Team Readiness
- [ ] Team briefed on launch plan
- [ ] On-call schedule set
- [ ] Communication channels ready
- [ ] Escalation contacts known
- [ ] Support coverage arranged

### Content Ready
- [ ] Launch announcement drafted
- [ ] Social media posts scheduled
- [ ] Email to waitlist ready
- [ ] Press release (if applicable)
- [ ] Blog post ready

### Contingency Plans
- [ ] Rollback procedure tested
- [ ] High traffic plan ready
- [ ] Support overflow plan
- [ ] Communication plan for issues

---

## 10. Final Verification

### Smoke Tests
- [ ] Homepage loads
- [ ] Sign up works
- [ ] Sign in works
- [ ] Core feature works
- [ ] Payment works
- [ ] Email sends

### Security Final Check
- [ ] No secrets in code
- [ ] No debug mode in production
- [ ] No test data in production
- [ ] Admin accounts secured
- [ ] API keys rotated

### Performance Final Check
- [ ] Under 3s load time
- [ ] No console errors
- [ ] No network errors
- [ ] All assets loading

---

## Sign-Off

### Technical Lead
- [ ] All technical items complete
- **Signature:** _________ **Date:** _________

### Product Owner
- [ ] All features complete
- [ ] All business requirements met
- **Signature:** _________ **Date:** _________

### Security/Compliance
- [ ] Security review passed
- [ ] Legal requirements met
- **Signature:** _________ **Date:** _________

---

## Launch Decision

| Criteria | Status |
|----------|--------|
| Technical readiness | ✅/❌ |
| Feature completeness | ✅/❌ |
| User experience | ✅/❌ |
| Legal compliance | ✅/❌ |
| Business readiness | ✅/❌ |
| Monitoring ready | ✅/❌ |
| Operations ready | ✅/❌ |
| Team ready | ✅/❌ |

**GO / NO-GO Decision:** _________

**Launch Date:** _________

**Launch Time:** _________

---

*Checklist Version: 1.0*
