# PostHog Product Analytics

## Overview

PostHog is an open-source product analytics platform offering event tracking, feature flags, A/B testing, session recording, and more in one integrated solution.

## Installation

```bash
npm install posthog-js
```

## React Integration

### Provider Setup

```typescript
// lib/posthog.ts
import posthog from 'posthog-js';

export function initPostHog() {
  if (typeof window !== 'undefined' && !posthog.__loaded) {
    posthog.init(process.env.NEXT_PUBLIC_POSTHOG_KEY!, {
      api_host: process.env.NEXT_PUBLIC_POSTHOG_HOST || 'https://app.posthog.com',
      capture_pageview: false, // Handle manually for SPA
      capture_pageleave: true,
      autocapture: true,
      persistence: 'localStorage',
    });
  }
  return posthog;
}

// app/providers.tsx
'use client';

import { useEffect } from 'react';
import { usePathname, useSearchParams } from 'next/navigation';
import posthog from 'posthog-js';
import { PostHogProvider } from 'posthog-js/react';
import { initPostHog } from '@/lib/posthog';

export function PHProvider({ children }: { children: React.ReactNode }) {
  useEffect(() => {
    initPostHog();
  }, []);

  return <PostHogProvider client={posthog}>{children}</PostHogProvider>;
}

// Page view tracking
export function PostHogPageView() {
  const pathname = usePathname();
  const searchParams = useSearchParams();

  useEffect(() => {
    if (pathname) {
      let url = window.origin + pathname;
      if (searchParams?.toString()) {
        url = url + '?' + searchParams.toString();
      }
      posthog.capture('$pageview', { $current_url: url });
    }
  }, [pathname, searchParams]);

  return null;
}
```

### Layout Integration

```typescript
// app/layout.tsx
import { PHProvider, PostHogPageView } from './providers';
import { Suspense } from 'react';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <PHProvider>
          <Suspense fallback={null}>
            <PostHogPageView />
          </Suspense>
          {children}
        </PHProvider>
      </body>
    </html>
  );
}
```

## Event Tracking

### Basic Events

```typescript
import { usePostHog } from 'posthog-js/react';

function ProductPage({ product }: { product: Product }) {
  const posthog = usePostHog();

  const handleAddToCart = () => {
    posthog.capture('add_to_cart', {
      product_id: product.id,
      product_name: product.name,
      price: product.price,
      currency: 'EUR',
    });
  };

  const handlePurchase = (order: Order) => {
    posthog.capture('purchase', {
      order_id: order.id,
      total: order.total,
      currency: 'EUR',
      items: order.items.map((item) => ({
        product_id: item.productId,
        quantity: item.quantity,
        price: item.price,
      })),
    });
  };

  return (
    <div>
      <button onClick={handleAddToCart}>Add to Cart</button>
    </div>
  );
}
```

### User Identification

```typescript
// After login
function useIdentifyUser() {
  const posthog = usePostHog();
  const { user } = useAuth();

  useEffect(() => {
    if (user) {
      posthog.identify(user.id, {
        email: user.email,
        name: user.name,
        plan: user.subscription?.plan,
        created_at: user.createdAt,
      });
    }
  }, [user, posthog]);
}

// On logout
function handleLogout() {
  posthog.reset(); // Clears user identification
}
```

### Group Analytics (B2B)

```typescript
// Associate user with organization
posthog.group('company', company.id, {
  name: company.name,
  plan: company.plan,
  employees: company.employeeCount,
  industry: company.industry,
});

// Track events at company level
posthog.capture('feature_used', {
  feature: 'advanced_analytics',
  $groups: { company: company.id },
});
```

## Feature Flags

### Basic Usage

```typescript
import { useFeatureFlagEnabled, useFeatureFlagPayload } from 'posthog-js/react';

function NewFeature() {
  const isEnabled = useFeatureFlagEnabled('new-dashboard');
  const payload = useFeatureFlagPayload('new-dashboard');

  if (!isEnabled) {
    return <OldDashboard />;
  }

  return <NewDashboard config={payload} />;
}
```

### Server-Side Flags (Next.js)

```typescript
// app/dashboard/page.tsx
import { cookies } from 'next/headers';
import PostHogClient from '@/lib/posthog-server';

async function getFeatureFlag(flagKey: string, distinctId: string) {
  const posthog = PostHogClient();
  const flag = await posthog.getFeatureFlag(flagKey, distinctId);
  await posthog.shutdown();
  return flag;
}

export default async function DashboardPage() {
  const cookieStore = cookies();
  const distinctId = cookieStore.get('ph_distinct_id')?.value;

  const showNewDashboard = await getFeatureFlag('new-dashboard', distinctId!);

  return showNewDashboard ? <NewDashboard /> : <OldDashboard />;
}
```

### Feature Flag with Rollout

```typescript
// PostHog dashboard configuration:
// - Rollout percentage: 20%
// - Target: Users where plan = 'pro'

// In code:
function PremiumFeature() {
  const enabled = useFeatureFlagEnabled('premium-feature');

  if (!enabled) {
    return <UpgradePrompt />;
  }

  return <PremiumContent />;
}
```

## A/B Testing

### Experiment Setup

```typescript
function PricingPage() {
  const posthog = usePostHog();
  const variant = posthog.getFeatureFlag('pricing-experiment');

  useEffect(() => {
    // Track experiment exposure
    posthog.capture('$experiment_started', {
      experiment: 'pricing-experiment',
      variant,
    });
  }, [variant]);

  switch (variant) {
    case 'control':
      return <PricingA />;
    case 'variant-a':
      return <PricingB />;
    case 'variant-b':
      return <PricingC />;
    default:
      return <PricingA />;
  }
}

// Track conversion
function handlePurchase(plan: string) {
  posthog.capture('purchase_completed', {
    plan,
    experiment: 'pricing-experiment',
  });
}
```

### Multivariate Testing

```typescript
function ButtonExperiment() {
  const variant = useFeatureFlagPayload('cta-experiment') as {
    text: string;
    color: string;
    size: 'sm' | 'md' | 'lg';
  };

  return (
    <Button
      style={{ backgroundColor: variant?.color }}
      size={variant?.size || 'md'}
    >
      {variant?.text || 'Sign Up'}
    </Button>
  );
}
```

## Session Recording

### Configuration

```typescript
posthog.init(key, {
  session_recording: {
    maskAllInputs: true,
    maskTextSelector: '.sensitive-data',
    recordCrossOriginIframes: false,
  },
});
```

### Privacy Controls

```typescript
// Mask specific elements
<input type="password" className="ph-no-capture" />
<div className="ph-no-capture">Sensitive content</div>

// Stop/start recording
posthog.stopSessionRecording();
posthog.startSessionRecording();

// Check if recording
const isRecording = posthog.sessionRecordingStarted();
```

### Link Recording to Support

```typescript
function SupportWidget() {
  const posthog = usePostHog();

  const getSessionUrl = () => {
    const sessionId = posthog.get_session_id();
    return `https://app.posthog.com/recordings/${sessionId}`;
  };

  const handleSupportRequest = async (message: string) => {
    await submitSupportTicket({
      message,
      sessionRecordingUrl: getSessionUrl(),
      userId: posthog.get_distinct_id(),
    });
  };

  return <SupportForm onSubmit={handleSupportRequest} />;
}
```

## Custom Dashboards

### Funnels

```typescript
// Track funnel steps
posthog.capture('signup_started');
posthog.capture('email_entered', { email_domain: 'gmail.com' });
posthog.capture('password_set');
posthog.capture('signup_completed', { method: 'email' });

// In PostHog dashboard:
// Create funnel: signup_started → email_entered → password_set → signup_completed
```

### Retention

```typescript
// Track activation event
posthog.capture('user_activated', {
  days_since_signup: daysSinceSignup,
  features_used: ['dashboard', 'reports'],
});

// Track return visits
posthog.capture('return_visit', {
  days_since_last_visit: daysSinceLastVisit,
});
```

## Self-Hosted vs Cloud

| Aspect | Self-Hosted | Cloud |
|--------|-------------|-------|
| **Setup** | Docker/K8s required | Instant |
| **Cost** | Infrastructure only | Usage-based |
| **Data** | Full control | PostHog servers |
| **Features** | All included | All included |
| **Scaling** | Manual | Automatic |
| **Best For** | Privacy-focused, high volume | Quick start, small teams |

### Self-Hosted Setup

```yaml
# docker-compose.yml
version: '3'
services:
  posthog:
    image: posthog/posthog:latest
    environment:
      - SECRET_KEY=your-secret-key
      - DATABASE_URL=postgres://user:pass@db:5432/posthog
      - REDIS_URL=redis://redis:6379/
    ports:
      - '8000:8000'
    depends_on:
      - db
      - redis
```

## GDPR Compliance

```typescript
// Consent management
function CookieConsent() {
  const posthog = usePostHog();

  const handleAccept = () => {
    posthog.opt_in_capturing();
    posthog.capture('consent_granted');
  };

  const handleDecline = () => {
    posthog.opt_out_capturing();
  };

  return (
    <div>
      <button onClick={handleAccept}>Accept Analytics</button>
      <button onClick={handleDecline}>Decline</button>
    </div>
  );
}

// Check consent status
const hasConsent = posthog.has_opted_in_capturing();
const hasOptedOut = posthog.has_opted_out_capturing();
```

## Resources

- [PostHog Documentation](https://posthog.com/docs)
- [React Integration](https://posthog.com/docs/libraries/react)
- [Feature Flags Guide](https://posthog.com/docs/feature-flags)
- [A/B Testing Guide](https://posthog.com/docs/experiments)
