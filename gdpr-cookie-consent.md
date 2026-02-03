# Cookie Consent Implementation Guide

## Cookie Categories

| Category | Description | Consent Required |
|----------|-------------|------------------|
| **Necessary** | Essential for site function | No (but must disclose) |
| **Functional** | Enhanced features, preferences | Yes |
| **Analytics** | Usage statistics, performance | Yes |
| **Marketing** | Advertising, tracking | Yes |

## CMP Comparison

### CookieYes

**Best for:** Small to medium businesses, simplicity

| Feature | Details |
|---------|---------|
| Pricing | Based on pageviews |
| Free Tier | 100 pageviews/month |
| Basic | $9/month (25K pageviews) |
| Pro | $29/month (100K pageviews) |

**Features:**
- Automatic cookie scanning
- Pre-built banner templates
- Google Consent Mode v2 support
- IAB TCF 2.0 compliance

### Cookiebot (by Usercentrics)

**Best for:** Enterprise, compliance-focused

| Feature | Details |
|---------|---------|
| Pricing | Based on sessions |
| Free Tier | 1 domain, limited |
| Premium | From €12/month |

**Features:**
- Patented scanning technology
- ISO 27001/27701 certified
- Google-certified CMP partner
- Cross-domain consent sharing

### OneTrust

**Best for:** Large enterprises

- Comprehensive privacy management
- Multi-regulation compliance
- Enterprise custom pricing

## GDPR Cookie Requirements

### Must Have:
1. Prior Consent - Block non-essential cookies until consent
2. Granular Options - Separate consent per category
3. Equal Prominence - Accept/Reject buttons equally visible
4. No Pre-checked Boxes - All optional categories unchecked
5. Easy Withdrawal - As easy to withdraw as to give
6. Record Keeping - Store consent for 5+ years

### Must NOT Have:
- Cookie walls (forced consent for access)
- Pre-selected consent checkboxes
- Dark patterns making rejection difficult
- Bundled consent (all or nothing)

## React Implementation

### CookieYes Integration

```html
<!-- Add to index.html <head> -->
<script
  id="cookieyes"
  type="text/javascript"
  src="https://cdn-cookieyes.com/client_data/YOUR_SITE_ID/script.js"
></script>
```

### Custom Implementation

```typescript
// src/components/CookieConsent.tsx
import { useState, useEffect } from "react";

interface ConsentPreferences {
  necessary: boolean;
  functional: boolean;
  analytics: boolean;
  marketing: boolean;
}

const CONSENT_KEY = "cookie_consent";

export function CookieConsent() {
  const [showBanner, setShowBanner] = useState(false);
  const [preferences, setPreferences] = useState<ConsentPreferences>({
    necessary: true,
    functional: false,
    analytics: false,
    marketing: false,
  });

  useEffect(() => {
    const consent = localStorage.getItem(CONSENT_KEY);
    if (!consent) {
      setShowBanner(true);
    } else {
      const saved = JSON.parse(consent);
      setPreferences(saved.preferences);
      applyConsent(saved.preferences);
    }
  }, []);

  const saveConsent = (prefs: ConsentPreferences) => {
    const record = {
      preferences: prefs,
      timestamp: new Date().toISOString(),
      version: "1.0",
    };
    localStorage.setItem(CONSENT_KEY, JSON.stringify(record));

    // Save to server for audit
    fetch("/api/consent", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(record),
    });

    applyConsent(prefs);
    setShowBanner(false);
  };

  const applyConsent = (prefs: ConsentPreferences) => {
    window.gtag?.("consent", "update", {
      analytics_storage: prefs.analytics ? "granted" : "denied",
      ad_storage: prefs.marketing ? "granted" : "denied",
      ad_user_data: prefs.marketing ? "granted" : "denied",
      ad_personalization: prefs.marketing ? "granted" : "denied",
    });
  };

  const acceptAll = () => saveConsent({
    necessary: true, functional: true, analytics: true, marketing: true
  });

  const rejectAll = () => saveConsent({
    necessary: true, functional: false, analytics: false, marketing: false
  });

  if (!showBanner) return null;

  return (
    <div className="fixed bottom-0 left-0 right-0 bg-white border-t shadow-lg p-6 z-50">
      <div className="max-w-4xl mx-auto">
        <h3 className="text-lg font-semibold mb-2">Cookie Preferences</h3>
        <p className="text-sm text-gray-600 mb-4">
          We use cookies to enhance your experience.
        </p>

        <div className="space-y-2 mb-4">
          {[
            { key: "necessary", label: "Necessary", disabled: true },
            { key: "functional", label: "Functional", disabled: false },
            { key: "analytics", label: "Analytics", disabled: false },
            { key: "marketing", label: "Marketing", disabled: false },
          ].map(({ key, label, disabled }) => (
            <label key={key} className="flex items-center">
              <input
                type="checkbox"
                checked={preferences[key as keyof ConsentPreferences]}
                disabled={disabled}
                onChange={(e) =>
                  setPreferences({ ...preferences, [key]: e.target.checked })
                }
                className="mr-2"
              />
              <span>{label} {disabled && "(Required)"}</span>
            </label>
          ))}
        </div>

        <div className="flex gap-4">
          <button onClick={rejectAll} className="px-6 py-2 border rounded-lg">
            Reject All
          </button>
          <button onClick={() => saveConsent(preferences)} className="px-6 py-2 border rounded-lg">
            Save Preferences
          </button>
          <button onClick={acceptAll} className="px-6 py-2 bg-blue-600 text-white rounded-lg">
            Accept All
          </button>
        </div>
      </div>
    </div>
  );
}
```

### Google Consent Mode v2

```typescript
// Set default consent state before user interacts
window.dataLayer = window.dataLayer || [];
function gtag(...args: any[]) {
  window.dataLayer.push(args);
}

gtag("consent", "default", {
  ad_storage: "denied",
  ad_user_data: "denied",
  ad_personalization: "denied",
  analytics_storage: "denied",
});
```

## Database Schema

```sql
CREATE TABLE consent_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  visitor_id TEXT,
  user_id UUID REFERENCES profiles(id),
  preferences JSONB NOT NULL,
  version TEXT NOT NULL,
  ip_address TEXT,
  user_agent TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  withdrawn_at TIMESTAMPTZ
);
```

## Compliance Checklist

- [ ] Banner appears before non-essential cookies
- [ ] Accept/Reject buttons have equal prominence
- [ ] No pre-checked optional boxes
- [ ] Granular consent by category
- [ ] Easy preference changes later
- [ ] Consent stored with timestamp
- [ ] Server-side audit log
- [ ] Privacy policy linked
- [ ] Google Consent Mode v2 integration
- [ ] Re-consent when terms change

## Sources

- [CookieYes](https://www.cookieyes.com/)
- [Cookiebot](https://www.cookiebot.com/)
- [CookieYes vs Cookiebot](https://www.cookieyes.com/blog/cookieyes-vs-cookiebot/)
