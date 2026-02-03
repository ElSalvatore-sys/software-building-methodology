# Webhook Security Best Practices

## Overview

Webhooks require robust security to prevent unauthorized access, replay attacks, and data tampering. This guide covers HMAC verification, idempotency, retry logic, and payload validation.

## HMAC Signature Verification

### Implementation (Node.js/Next.js)

```typescript
// lib/webhook.ts
import crypto from 'crypto';

export function verifyWebhookSignature(
  payload: string | Buffer,
  signature: string,
  secret: string,
  algorithm: string = 'sha256'
): boolean {
  const expectedSignature = crypto
    .createHmac(algorithm, secret)
    .update(payload)
    .digest('hex');

  const signatureBuffer = Buffer.from(signature, 'hex');
  const expectedBuffer = Buffer.from(expectedSignature, 'hex');

  // Constant-time comparison to prevent timing attacks
  if (signatureBuffer.length !== expectedBuffer.length) {
    return false;
  }

  return crypto.timingSafeEqual(signatureBuffer, expectedBuffer);
}

// With prefix (e.g., "sha256=...")
export function verifyPrefixedSignature(
  payload: string | Buffer,
  signatureHeader: string,
  secret: string
): boolean {
  const [algorithm, signature] = signatureHeader.split('=');

  if (!algorithm || !signature) {
    return false;
  }

  return verifyWebhookSignature(payload, signature, secret, algorithm);
}
```

### API Route Handler

```typescript
// app/api/webhooks/stripe/route.ts
import { headers } from 'next/headers';
import { verifyPrefixedSignature } from '@/lib/webhook';

export async function POST(request: Request) {
  const body = await request.text();
  const headersList = headers();
  const signature = headersList.get('stripe-signature');

  if (!signature) {
    return Response.json({ error: 'No signature' }, { status: 401 });
  }

  // Stripe uses a different format: t=timestamp,v1=signature
  const sigParts = signature.split(',').reduce((acc, part) => {
    const [key, value] = part.split('=');
    acc[key] = value;
    return acc;
  }, {} as Record<string, string>);

  const signedPayload = `${sigParts.t}.${body}`;
  const isValid = verifyWebhookSignature(
    signedPayload,
    sigParts.v1,
    process.env.STRIPE_WEBHOOK_SECRET!
  );

  if (!isValid) {
    return Response.json({ error: 'Invalid signature' }, { status: 401 });
  }

  // Process webhook...
  const event = JSON.parse(body);

  return Response.json({ received: true });
}
```

### Timestamp Validation

```typescript
const MAX_TIMESTAMP_AGE = 5 * 60 * 1000; // 5 minutes

export function verifyTimestamp(timestamp: string): boolean {
  const eventTime = parseInt(timestamp) * 1000;
  const now = Date.now();

  // Reject if timestamp is too old or in the future
  return Math.abs(now - eventTime) < MAX_TIMESTAMP_AGE;
}

// In handler
if (!verifyTimestamp(sigParts.t)) {
  return Response.json({ error: 'Timestamp expired' }, { status: 401 });
}
```

## Idempotency

### Database Schema

```sql
CREATE TABLE webhook_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  idempotency_key TEXT UNIQUE NOT NULL,
  event_type TEXT NOT NULL,
  payload JSONB NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending',
  processed_at TIMESTAMPTZ,
  result JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_webhook_events_idempotency ON webhook_events(idempotency_key);
CREATE INDEX idx_webhook_events_status ON webhook_events(status);
```

### Idempotent Handler

```typescript
// lib/webhookProcessor.ts
import { db } from '@/lib/db';

export async function processWebhookIdempotently<T>(
  idempotencyKey: string,
  eventType: string,
  payload: unknown,
  handler: () => Promise<T>
): Promise<{ success: boolean; result?: T; skipped?: boolean }> {
  // Check if already processed
  const existing = await db.webhookEvent.findUnique({
    where: { idempotencyKey },
  });

  if (existing) {
    if (existing.status === 'completed') {
      return { success: true, result: existing.result as T, skipped: true };
    }

    if (existing.status === 'processing') {
      // Wait and retry, or return conflict
      return { success: false, skipped: true };
    }
  }

  // Create or update record
  const event = await db.webhookEvent.upsert({
    where: { idempotencyKey },
    create: {
      idempotencyKey,
      eventType,
      payload: payload as any,
      status: 'processing',
    },
    update: {
      status: 'processing',
      updatedAt: new Date(),
    },
  });

  try {
    const result = await handler();

    await db.webhookEvent.update({
      where: { id: event.id },
      data: {
        status: 'completed',
        processedAt: new Date(),
        result: result as any,
      },
    });

    return { success: true, result };
  } catch (error) {
    await db.webhookEvent.update({
      where: { id: event.id },
      data: {
        status: 'failed',
        result: { error: (error as Error).message },
      },
    });

    throw error;
  }
}
```

### Usage in Handler

```typescript
export async function POST(request: Request) {
  const body = await request.text();
  const event = JSON.parse(body);

  // Use event ID as idempotency key
  const idempotencyKey = event.id || request.headers.get('x-webhook-id');

  if (!idempotencyKey) {
    return Response.json({ error: 'No idempotency key' }, { status: 400 });
  }

  const { success, skipped } = await processWebhookIdempotently(
    idempotencyKey,
    event.type,
    event,
    async () => {
      // Process the event
      switch (event.type) {
        case 'payment.succeeded':
          return await handlePaymentSuccess(event.data);
        case 'subscription.updated':
          return await handleSubscriptionUpdate(event.data);
        default:
          console.log('Unhandled event type:', event.type);
      }
    }
  );

  if (skipped) {
    return Response.json({ received: true, skipped: true });
  }

  return Response.json({ received: true, processed: success });
}
```

## Retry Logic

### Webhook Sender (Outgoing)

```typescript
// lib/webhookSender.ts
interface WebhookConfig {
  url: string;
  secret: string;
  maxRetries?: number;
  retryDelays?: number[];
}

export async function sendWebhook(
  config: WebhookConfig,
  payload: unknown
): Promise<{ success: boolean; attempts: number }> {
  const { url, secret, maxRetries = 5 } = config;
  const retryDelays = config.retryDelays || [1000, 2000, 4000, 8000, 16000];

  const body = JSON.stringify(payload);
  const timestamp = Math.floor(Date.now() / 1000).toString();
  const signedPayload = `${timestamp}.${body}`;

  const signature = crypto
    .createHmac('sha256', secret)
    .update(signedPayload)
    .digest('hex');

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Webhook-Signature': `t=${timestamp},v1=${signature}`,
          'X-Webhook-ID': crypto.randomUUID(),
        },
        body,
      });

      if (response.ok) {
        return { success: true, attempts: attempt + 1 };
      }

      // Don't retry on 4xx errors (client errors)
      if (response.status >= 400 && response.status < 500) {
        console.error(`Webhook rejected: ${response.status}`);
        return { success: false, attempts: attempt + 1 };
      }

      // 5xx errors - retry
      if (attempt < maxRetries) {
        await sleep(retryDelays[attempt]);
      }
    } catch (error) {
      console.error(`Webhook attempt ${attempt + 1} failed:`, error);

      if (attempt < maxRetries) {
        await sleep(retryDelays[attempt]);
      }
    }
  }

  return { success: false, attempts: maxRetries + 1 };
}

function sleep(ms: number) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}
```

### Webhook Queue (Background Jobs)

```typescript
// Using Inngest for reliable webhook delivery
import { inngest } from '@/lib/inngest';

export const sendWebhookJob = inngest.createFunction(
  {
    id: 'send-webhook',
    retries: 5,
  },
  { event: 'webhook/send' },
  async ({ event, step }) => {
    const { url, payload, secret } = event.data;

    await step.run('send-webhook', async () => {
      const result = await sendWebhook({ url, secret }, payload);

      if (!result.success) {
        throw new Error('Webhook delivery failed');
      }

      return result;
    });
  }
);

// Trigger webhook send
await inngest.send({
  name: 'webhook/send',
  data: {
    url: customer.webhookUrl,
    payload: { type: 'order.created', data: order },
    secret: customer.webhookSecret,
  },
});
```

## Rate Limiting

### Receiver Rate Limiting

```typescript
// lib/rateLimit.ts
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_URL!,
  token: process.env.UPSTASH_REDIS_TOKEN!,
});

const ratelimit = new Ratelimit({
  redis,
  limiter: Ratelimit.slidingWindow(100, '1 m'), // 100 requests per minute
  analytics: true,
});

export async function checkRateLimit(identifier: string) {
  const { success, limit, reset, remaining } = await ratelimit.limit(identifier);
  return { success, limit, reset, remaining };
}

// In webhook handler
export async function POST(request: Request) {
  const ip = request.headers.get('x-forwarded-for') || 'unknown';
  const webhookSource = request.headers.get('x-webhook-source') || ip;

  const { success, remaining } = await checkRateLimit(`webhook:${webhookSource}`);

  if (!success) {
    return Response.json(
      { error: 'Rate limit exceeded' },
      {
        status: 429,
        headers: { 'Retry-After': '60' },
      }
    );
  }

  // Process webhook...
}
```

## Payload Validation

### Schema Validation with Zod

```typescript
// schemas/webhooks.ts
import { z } from 'zod';

const baseWebhookSchema = z.object({
  id: z.string(),
  type: z.string(),
  created: z.number(),
  data: z.unknown(),
});

const paymentSucceededSchema = baseWebhookSchema.extend({
  type: z.literal('payment.succeeded'),
  data: z.object({
    paymentId: z.string(),
    amount: z.number().positive(),
    currency: z.string().length(3),
    customerId: z.string(),
  }),
});

const subscriptionUpdatedSchema = baseWebhookSchema.extend({
  type: z.literal('subscription.updated'),
  data: z.object({
    subscriptionId: z.string(),
    status: z.enum(['active', 'canceled', 'past_due']),
    currentPeriodEnd: z.number(),
  }),
});

export const webhookEventSchema = z.discriminatedUnion('type', [
  paymentSucceededSchema,
  subscriptionUpdatedSchema,
]);

export type WebhookEvent = z.infer<typeof webhookEventSchema>;
```

### Validated Handler

```typescript
export async function POST(request: Request) {
  const body = await request.text();

  // Verify signature first
  // ...

  // Parse and validate
  let event: WebhookEvent;
  try {
    const parsed = JSON.parse(body);
    event = webhookEventSchema.parse(parsed);
  } catch (error) {
    if (error instanceof z.ZodError) {
      console.error('Webhook validation failed:', error.errors);
      return Response.json(
        { error: 'Invalid payload', details: error.errors },
        { status: 400 }
      );
    }
    return Response.json({ error: 'Invalid JSON' }, { status: 400 });
  }

  // Type-safe handler
  switch (event.type) {
    case 'payment.succeeded':
      // event.data is typed as payment data
      await handlePayment(event.data);
      break;
    case 'subscription.updated':
      // event.data is typed as subscription data
      await handleSubscription(event.data);
      break;
  }

  return Response.json({ received: true });
}
```

## Complete Secure Webhook Handler

```typescript
// app/api/webhooks/[provider]/route.ts
import { headers } from 'next/headers';
import { verifyWebhookSignature } from '@/lib/webhook';
import { checkRateLimit } from '@/lib/rateLimit';
import { processWebhookIdempotently } from '@/lib/webhookProcessor';
import { webhookEventSchema } from '@/schemas/webhooks';

const WEBHOOK_SECRETS: Record<string, string> = {
  stripe: process.env.STRIPE_WEBHOOK_SECRET!,
  resend: process.env.RESEND_WEBHOOK_SECRET!,
};

export async function POST(
  request: Request,
  { params }: { params: { provider: string } }
) {
  const { provider } = params;
  const secret = WEBHOOK_SECRETS[provider];

  if (!secret) {
    return Response.json({ error: 'Unknown provider' }, { status: 404 });
  }

  // 1. Rate limiting
  const ip = headers().get('x-forwarded-for') || 'unknown';
  const { success: withinLimit } = await checkRateLimit(`webhook:${provider}:${ip}`);

  if (!withinLimit) {
    return Response.json({ error: 'Rate limited' }, { status: 429 });
  }

  // 2. Get raw body for signature verification
  const body = await request.text();
  const signature = headers().get(`x-${provider}-signature`);

  if (!signature) {
    return Response.json({ error: 'Missing signature' }, { status: 401 });
  }

  // 3. Verify signature
  const isValid = verifyWebhookSignature(body, signature, secret);

  if (!isValid) {
    return Response.json({ error: 'Invalid signature' }, { status: 401 });
  }

  // 4. Parse and validate payload
  let event;
  try {
    event = webhookEventSchema.parse(JSON.parse(body));
  } catch (error) {
    return Response.json({ error: 'Invalid payload' }, { status: 400 });
  }

  // 5. Process idempotently
  const { success, skipped } = await processWebhookIdempotently(
    event.id,
    event.type,
    event,
    async () => processEvent(event)
  );

  return Response.json({
    received: true,
    processed: success,
    skipped,
  });
}
```

## Resources

- [Hookdeck HMAC Guide](https://hookdeck.com/webhooks/guides/how-to-implement-sha256-webhook-signature-verification)
- [Webhooks.fyi Security](https://webhooks.fyi/security/hmac)
- [Stripe Webhook Verification](https://stripe.com/docs/webhooks/signatures)
