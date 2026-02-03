# GDPR Implementation Guide for SaaS Applications

## Overview

GDPR applies to all organizations processing personal data of EU residents, regardless of location. Non-compliance can result in fines up to €20 million or 4% of annual global turnover.

**Key Stat:** Over €1.6 billion in GDPR fines were issued in 2024 alone.

## Lawful Basis for Processing

| Basis | When to Use | Example |
|-------|-------------|---------|
| **Consent** | User explicitly agrees | Marketing emails, analytics |
| **Contract** | Necessary to fulfill a contract | Processing orders, account creation |
| **Legal Obligation** | Required by law | Tax records, employment records |
| **Vital Interests** | Protect someone's life | Emergency medical situations |
| **Public Task** | Official authority function | Government services |
| **Legitimate Interests** | Business need balanced against user rights | Fraud prevention, security |

## SaaS Role Classification

| Role | Definition | Responsibility |
|------|------------|----------------|
| **Data Controller** | Determines purposes and means of processing | Full GDPR compliance |
| **Data Processor** | Processes data on behalf of controller | Act only on controller's instructions |
| **Mixed Role** | Both controller and processor activities | Separate compliance for each role |

**SaaS companies are typically:**
- **Processors** when handling customer data per instructions
- **Controllers** for own analytics, marketing, employee data

## Consent Management

### Technical Requirements

```typescript
interface ConsentRecord {
  userId: string;
  visitorId?: string;
  consentType: "marketing" | "analytics" | "functional" | "necessary";
  granted: boolean;
  timestamp: Date;
  ipAddress: string;
  userAgent: string;
  consentVersion: string;
  withdrawnAt?: Date;
}
```

### Consent Principles

1. **Freely Given** - No pre-checked boxes, no bundled consent
2. **Specific** - Separate consent for each purpose
3. **Informed** - Clear explanation of what user agrees to
4. **Unambiguous** - Requires clear affirmative action
5. **Withdrawable** - Easy to withdraw as it was to give

### Database Schema

```sql
CREATE TABLE consent_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES profiles(id),
  visitor_id TEXT,
  consent_type TEXT NOT NULL,
  granted BOOLEAN NOT NULL,
  consent_version TEXT NOT NULL,
  ip_address TEXT,
  user_agent TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  withdrawn_at TIMESTAMPTZ
);

CREATE INDEX idx_consent_user ON consent_records(user_id);
CREATE INDEX idx_consent_visitor ON consent_records(visitor_id);
```

## Data Subject Rights Implementation

### Right to Access (Article 15)

```typescript
// API endpoint for data export
app.get("/api/gdpr/export", authenticateUser, async (req, res) => {
  const userId = req.user.id;

  const userData = {
    profile: await db.profiles.findUnique({ where: { id: userId } }),
    orders: await db.orders.findMany({ where: { userId } }),
    activityLog: await db.activityLogs.findMany({ where: { userId } }),
    preferences: await db.preferences.findUnique({ where: { userId } }),
    consentRecords: await db.consentRecords.findMany({ where: { userId } }),
  };

  res.setHeader("Content-Type", "application/json");
  res.setHeader("Content-Disposition", `attachment; filename="data-export.json"`);
  res.json(userData);
});
```

### Right to Erasure (Article 17)

**Implementation Approaches:**

1. **Hard Delete** - Remove data from all tables
2. **Soft Delete** - Mark as deleted, purge later
3. **Anonymization** - Replace identifiable data with anonymous values
4. **Cryptographic Erasure** - Delete encryption keys

```typescript
async function handleDeletionRequest(userId: string) {
  await db.$transaction(async (tx) => {
    // Create audit log before deletion
    await tx.deletionAudit.create({
      data: {
        requestedBy: userId,
        requestedAt: new Date(),
        status: "processing",
      },
    });

    // Anonymize if foreign key constraints exist
    await tx.profiles.update({
      where: { id: userId },
      data: {
        email: `deleted-${userId}@anonymized.local`,
        fullName: "Deleted User",
        phone: null,
        address: null,
      },
    });

    // Delete from tables without constraints
    await tx.activityLogs.deleteMany({ where: { userId } });
    await tx.sessions.deleteMany({ where: { userId } });

    // Update audit log
    await tx.deletionAudit.update({
      where: { requestedBy: userId },
      data: { status: "completed", completedAt: new Date() },
    });
  });
}
```

### Right to Data Portability (Article 20)

```typescript
app.get("/api/gdpr/portable-export", authenticateUser, async (req, res) => {
  const format = req.query.format || "json";
  const userData = await gatherPortableData(req.user.id);

  if (format === "csv") {
    const csv = convertToCSV(userData);
    res.setHeader("Content-Type", "text/csv");
    res.setHeader("Content-Disposition", "attachment; filename=my-data.csv");
    return res.send(csv);
  }

  res.setHeader("Content-Type", "application/json");
  res.setHeader("Content-Disposition", "attachment; filename=my-data.json");
  res.json(userData);
});
```

### Timeline Requirements

| Request Type | Deadline |
|--------------|----------|
| Access | 30 days (extendable to 90) |
| Rectification | Without undue delay |
| Erasure | Without undue delay |
| Portability | 30 days |
| Object | Immediately stop processing |

## Data Processing Agreements (DPA)

Required when sharing data with third-party processors.

### DPA Must Include:

- Subject matter and duration of processing
- Nature and purpose of processing
- Type of personal data
- Categories of data subjects
- Controller's obligations and rights
- Processor's obligations
- Security measures
- Sub-processor approval process
- Audit rights
- Data return/deletion on termination

### Common Sub-processors:

- Cloud providers (AWS, GCP, Azure, Vercel)
- Payment processors (Stripe)
- Email services (SendGrid, Postmark, Resend)
- Analytics (if processing PII)
- Customer support tools (Intercom, Zendesk)

## Breach Notification

### Timeline

- **72 hours** to notify supervisory authority (if risk to individuals)
- **Without undue delay** to notify affected individuals (if high risk)

### Breach Record

```typescript
interface BreachRecord {
  discoveredAt: Date;
  discoveredBy: string;
  nature: string;
  dataAffected: string[];
  individualsAffected: number;
  consequences: string;
  measuresTaken: string;
  authorityNotified: boolean;
  authorityNotifiedAt?: Date;
  individualsNotified: boolean;
  individualsNotifiedAt?: Date;
}
```

## Data Retention

```typescript
const retentionPolicies = {
  userAccounts: {
    active: "indefinite",
    afterDeletion: "30 days",
  },
  transactionRecords: {
    retention: "7 years", // Legal requirement
  },
  analyticsData: {
    retention: "2 years",
    anonymizeAfter: "90 days",
  },
  supportTickets: {
    retention: "3 years",
  },
  activityLogs: {
    retention: "1 year",
  },
};
```

## Audit Trails

### What to Log

```typescript
interface AuditLog {
  timestamp: Date;
  userId: string;
  action: string;
  resource: string;
  resourceId: string;
  oldValue?: object;
  newValue?: object;
  ipAddress: string;
  userAgent: string;
}
```

### Best Practices

- Minimize personal data in logs
- Encrypt sensitive log data
- Set retention periods with automated deletion
- Restrict access to audit logs
- Regular log audits

## Security Measures

- [ ] Encryption at rest and in transit
- [ ] Access controls and authentication
- [ ] Regular security assessments
- [ ] Pseudonymization where possible
- [ ] Backup and recovery procedures
- [ ] Incident response plan

## Self-Service Portal Features

- [ ] View all personal data
- [ ] Export data (JSON/CSV)
- [ ] Update/correct information
- [ ] Delete account
- [ ] Manage consent preferences
- [ ] View processing purposes
- [ ] Submit complaints/requests

## Sources

- [ComplyDog GDPR Guide](https://complydog.com/blog/gdpr-for-saas-companies-complete-compliance-guide)
- [CookieYes GDPR for SaaS](https://www.cookieyes.com/blog/gdpr-for-saas/)
- [Transcend GDPR Consent](https://transcend.io/blog/gdpr-consent-requirements)
- [heydata GDPR Steps](https://heydata.eu/en/magazine/8-steps-to-ensure-gdpr-compliance-for-saas-companies)
