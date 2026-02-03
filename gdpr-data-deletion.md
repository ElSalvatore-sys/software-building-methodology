# GDPR Data Deletion Implementation Guide

## Overview

The Right to Erasure (Right to be Forgotten) under GDPR Article 17 requires organizations to delete personal data upon request within 30 days (extendable to 90 days for complex requests).

## Technical Challenges

### Foreign Key Constraints

**Problem:** User data is referenced across multiple tables, preventing simple DELETE operations.

**Solutions:**

1. **Cascade Deletes** - Automatically delete related records
2. **Anonymization** - Replace identifying data with anonymous values
3. **Cryptographic Erasure** - Encrypt data with user-specific key, delete key to erase
4. **"Forgotten User" Pattern** - Reassign records to a placeholder user

### Database Architecture Pattern

```sql
-- Separate personal and non-personal data
CREATE TABLE user_personal_data (
  user_id UUID PRIMARY KEY REFERENCES users(id),
  email TEXT NOT NULL,
  full_name TEXT,
  phone TEXT,
  address JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE user_non_personal_data (
  user_id UUID PRIMARY KEY REFERENCES users(id),
  preferences JSONB,
  settings JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Easy deletion: DROP personal data, keep non-personal
```

### Cryptographic Erasure

```typescript
import { createCipheriv, createDecipheriv, randomBytes } from "crypto";

// Store encryption key per user
interface UserEncryption {
  userId: string;
  encryptionKey: string; // Stored securely
  iv: string;
}

// Encrypt sensitive fields
function encryptField(data: string, key: Buffer, iv: Buffer): string {
  const cipher = createCipheriv("aes-256-gcm", key, iv);
  let encrypted = cipher.update(data, "utf8", "hex");
  encrypted += cipher.final("hex");
  return encrypted;
}

// To "delete" - just delete the encryption key
async function cryptographicErasure(userId: string) {
  await db.userEncryption.delete({ where: { userId } });
  // Data remains but is unreadable without key
}
```

### Anonymization Pattern

```typescript
async function anonymizeUser(userId: string) {
  const anonymizedId = `deleted-${Date.now()}`;

  await db.$transaction([
    // Anonymize profile
    db.profiles.update({
      where: { id: userId },
      data: {
        email: `${anonymizedId}@deleted.local`,
        fullName: "Deleted User",
        phone: null,
        avatar: null,
        address: null,
      },
    }),

    // Keep orders for accounting, anonymize personal refs
    db.orders.updateMany({
      where: { userId },
      data: {
        shippingAddress: null,
        billingAddress: null,
        customerName: "Deleted User",
      },
    }),

    // Delete non-essential data
    db.activityLogs.deleteMany({ where: { userId } }),
    db.sessions.deleteMany({ where: { userId } }),
    db.notifications.deleteMany({ where: { userId } }),
  ]);
}
```

### "Forgotten User" Pattern

```sql
-- Create a placeholder for deleted users
INSERT INTO users (id, email, full_name)
VALUES ('00000000-0000-0000-0000-000000000000', 'forgotten@system.local', 'Forgotten User');

-- On deletion, reassign foreign keys
UPDATE orders SET user_id = '00000000-0000-0000-0000-000000000000' WHERE user_id = :deletedUserId;
DELETE FROM users WHERE id = :deletedUserId;
```

## Audit Logging

### Deletion Audit Schema

```sql
CREATE TABLE deletion_audit (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  requested_at TIMESTAMPTZ NOT NULL,
  requested_by TEXT NOT NULL, -- User or admin
  approved_by TEXT,
  approved_at TIMESTAMPTZ,
  executed_at TIMESTAMPTZ,
  status TEXT NOT NULL CHECK (status IN ('pending', 'approved', 'processing', 'completed', 'failed')),
  tables_affected JSONB,
  error_message TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Audit Implementation

```typescript
async function handleDeletionRequest(userId: string, requestedBy: string) {
  // 1. Create audit record
  const audit = await db.deletionAudit.create({
    data: {
      userId,
      requestedAt: new Date(),
      requestedBy,
      status: "pending",
    },
  });

  // 2. Check for legal holds
  const hasLegalHold = await checkLegalHolds(userId);
  if (hasLegalHold) {
    await db.deletionAudit.update({
      where: { id: audit.id },
      data: { status: "failed", errorMessage: "Legal hold in place" },
    });
    throw new Error("Cannot delete: legal hold in place");
  }

  // 3. Execute deletion
  try {
    await db.deletionAudit.update({
      where: { id: audit.id },
      data: { status: "processing" },
    });

    const tablesAffected = await executeDataDeletion(userId);

    await db.deletionAudit.update({
      where: { id: audit.id },
      data: {
        status: "completed",
        executedAt: new Date(),
        tablesAffected,
      },
    });
  } catch (error) {
    await db.deletionAudit.update({
      where: { id: audit.id },
      data: {
        status: "failed",
        errorMessage: error.message,
      },
    });
    throw error;
  }
}
```

## Backup Considerations

### Challenges

- Backups may contain deleted user data
- GDPR requires "without undue delay" deletion
- Complete backup purging may be impractical

### Strategies

1. **Time-Limited Backups** - Ensure backup retention < 30 days
2. **Backup Exclusion** - Flag deleted users, exclude from restore
3. **Encryption-Based** - Cryptographic erasure makes backup data unreadable
4. **Separate Backup Tiers** - Short-term (daily) vs long-term (monthly)

```typescript
// Maintain deletion log for backup restoration
interface DeletionRecord {
  userId: string;
  deletedAt: Date;
  backupRetentionEnd: Date; // After this date, user won't be in any backup
}

async function shouldRestoreUser(userId: string): Promise<boolean> {
  const deletion = await db.deletionRecords.findUnique({ where: { userId } });
  return !deletion; // Only restore if not in deletion log
}
```

## Log Data Management

### Best Practices

1. **Data Minimization** - Don't log unnecessary personal data
2. **Structured Logging** - Separate PII from operational data
3. **Retention Policies** - Auto-delete logs after defined period
4. **Encryption** - Encrypt logs containing PII
5. **Access Control** - Restrict log access to authorized personnel

### Log Schema

```typescript
// Good: Minimal PII in logs
interface OperationalLog {
  timestamp: Date;
  userId: string; // Reference only
  action: string;
  resourceType: string;
  resourceId: string;
  success: boolean;
  errorCode?: string;
}

// Bad: Too much PII
interface BadLog {
  timestamp: Date;
  userEmail: string; // PII!
  userName: string; // PII!
  ipAddress: string; // PII!
  action: string;
}
```

### Automated Log Deletion

```typescript
// Cron job: Delete logs older than retention period
async function purgeOldLogs() {
  const retentionDays = 365;
  const cutoffDate = new Date();
  cutoffDate.setDate(cutoffDate.getDate() - retentionDays);

  await db.operationalLogs.deleteMany({
    where: {
      timestamp: { lt: cutoffDate },
    },
  });
}
```

## Self-Service Deletion

### User Interface

```typescript
// src/app/settings/delete-account/page.tsx
export default function DeleteAccountPage() {
  const [confirmText, setConfirmText] = useState("");
  const [isDeleting, setIsDeleting] = useState(false);

  const handleDelete = async () => {
    if (confirmText !== "DELETE") return;

    setIsDeleting(true);
    try {
      await fetch("/api/account/delete", { method: "POST" });
      // Redirect to confirmation page
      window.location.href = "/account-deleted";
    } catch (error) {
      alert("Failed to delete account. Please contact support.");
    }
    setIsDeleting(false);
  };

  return (
    <div className="max-w-md mx-auto p-6">
      <h1 className="text-2xl font-bold text-red-600 mb-4">Delete Account</h1>

      <div className="bg-red-50 p-4 rounded-lg mb-6">
        <p className="text-sm text-red-800">
          This action is permanent and cannot be undone. All your data will be deleted.
        </p>
      </div>

      <p className="mb-4">Type "DELETE" to confirm:</p>
      <input
        type="text"
        value={confirmText}
        onChange={(e) => setConfirmText(e.target.value)}
        className="w-full p-2 border rounded mb-4"
        placeholder="Type DELETE"
      />

      <button
        onClick={handleDelete}
        disabled={confirmText !== "DELETE" || isDeleting}
        className="w-full bg-red-600 text-white p-3 rounded disabled:opacity-50"
      >
        {isDeleting ? "Deleting..." : "Permanently Delete Account"}
      </button>
    </div>
  );
}
```

## Exceptions to Deletion

Data can be retained despite deletion request if:

1. **Legal Obligation** - Tax records, employment records
2. **Public Interest** - Public health, scientific research
3. **Legal Claims** - Defense of legal claims
4. **Freedom of Expression** - Journalism, academic purposes

```typescript
async function checkRetentionRequirements(userId: string) {
  const requirements = [];

  // Check for open orders (contract obligation)
  const openOrders = await db.orders.count({
    where: { userId, status: { in: ["pending", "processing"] } },
  });
  if (openOrders > 0) {
    requirements.push("Open orders must be completed first");
  }

  // Check for active subscriptions
  const activeSubs = await db.subscriptions.count({
    where: { userId, status: "active" },
  });
  if (activeSubs > 0) {
    requirements.push("Active subscription must be cancelled first");
  }

  // Check for legal holds
  const legalHolds = await db.legalHolds.count({ where: { userId } });
  if (legalHolds > 0) {
    requirements.push("Account under legal hold - contact support");
  }

  return requirements;
}
```

## Deletion Workflow

```
1. User requests deletion
   ↓
2. Verify identity (re-authentication)
   ↓
3. Check retention requirements
   ↓
4. Grace period (optional, e.g., 30 days)
   ↓
5. Create audit record
   ↓
6. Execute deletion/anonymization
   ↓
7. Confirm to user
   ↓
8. Propagate to sub-processors
```

## Sources

- [ComplyDog Right to be Forgotten](https://complydog.com/blog/right-to-be-forgotten-gdpr-erasure-rights-guide)
- [heydata Data Retention](https://heydata.eu/en/magazine/gdpr-data-retention-periods-overview-requirements-best-practices)
- [AWS GDPR Redshift](https://aws.amazon.com/blogs/big-data/five-actionable-steps-to-gdpr-compliance-right-to-be-forgotten-with-amazon-redshift/)
- [Mezmo GDPR Logging](https://www.mezmo.com/blog/best-practices-for-gdpr-logging)
- [Snowflake GDPR Patterns](https://www.snowflake.com/en/blog/gdpr-best-practices/)
