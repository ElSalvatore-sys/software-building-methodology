# Transactional Email: Resend vs Postmark

## Quick Comparison

| Feature | Resend | Postmark |
|---------|--------|----------|
| **Best For** | React/Next.js teams | High deliverability |
| **Templates** | React Email native | HTML templates |
| **Delivery Speed** | Fast | <2 seconds avg |
| **Free Tier** | 100 emails/day | None (trial) |
| **Pricing (10K)** | ~$20/mo | $15/mo |

## Resend Implementation

### Installation

```bash
npm install resend @react-email/components
```

### Setup

```typescript
// lib/resend.ts
import { Resend } from 'resend';

export const resend = new Resend(process.env.RESEND_API_KEY);
```

### React Email Templates

```typescript
// emails/WelcomeEmail.tsx
import {
  Body,
  Button,
  Container,
  Head,
  Heading,
  Html,
  Preview,
  Section,
  Text,
} from '@react-email/components';

interface WelcomeEmailProps {
  name: string;
  verificationUrl: string;
}

export function WelcomeEmail({ name, verificationUrl }: WelcomeEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>Welcome to Our App - Verify Your Email</Preview>
      <Body style={main}>
        <Container style={container}>
          <Heading style={h1}>Welcome, {name}!</Heading>

          <Text style={text}>
            Thanks for signing up. Please verify your email address to get
            started.
          </Text>

          <Section style={buttonContainer}>
            <Button style={button} href={verificationUrl}>
              Verify Email Address
            </Button>
          </Section>

          <Text style={footer}>
            If you didn't create an account, you can safely ignore this email.
          </Text>
        </Container>
      </Body>
    </Html>
  );
}

const main = {
  backgroundColor: '#f6f9fc',
  fontFamily: '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif',
};

const container = {
  backgroundColor: '#ffffff',
  margin: '0 auto',
  padding: '40px 20px',
  maxWidth: '560px',
};

const h1 = {
  color: '#1a1a1a',
  fontSize: '24px',
  fontWeight: '600',
  margin: '0 0 20px',
};

const text = {
  color: '#4a4a4a',
  fontSize: '16px',
  lineHeight: '24px',
  margin: '0 0 20px',
};

const buttonContainer = {
  textAlign: 'center' as const,
  margin: '30px 0',
};

const button = {
  backgroundColor: '#5469d4',
  borderRadius: '4px',
  color: '#fff',
  fontSize: '16px',
  fontWeight: '600',
  textDecoration: 'none',
  textAlign: 'center' as const,
  padding: '12px 24px',
};

const footer = {
  color: '#8898aa',
  fontSize: '12px',
  margin: '30px 0 0',
};

export default WelcomeEmail;
```

### Sending Emails

```typescript
// API Route (Next.js)
// app/api/auth/register/route.ts
import { resend } from '@/lib/resend';
import WelcomeEmail from '@/emails/WelcomeEmail';

export async function POST(request: Request) {
  const { email, name } = await request.json();

  // Create user and verification token...
  const verificationUrl = `${process.env.NEXT_PUBLIC_URL}/verify?token=${token}`;

  try {
    const { data, error } = await resend.emails.send({
      from: 'onboarding@yourdomain.com',
      to: email,
      subject: 'Welcome - Verify Your Email',
      react: WelcomeEmail({ name, verificationUrl }),
    });

    if (error) {
      return Response.json({ error }, { status: 500 });
    }

    return Response.json({ success: true, id: data?.id });
  } catch (error) {
    return Response.json({ error: 'Failed to send email' }, { status: 500 });
  }
}
```

### Batch Sending

```typescript
await resend.batch.send([
  {
    from: 'team@yourdomain.com',
    to: 'user1@example.com',
    subject: 'Welcome!',
    react: WelcomeEmail({ name: 'User 1', verificationUrl: '...' }),
  },
  {
    from: 'team@yourdomain.com',
    to: 'user2@example.com',
    subject: 'Welcome!',
    react: WelcomeEmail({ name: 'User 2', verificationUrl: '...' }),
  },
]);
```

## Postmark Implementation

### Installation

```bash
npm install postmark
```

### Setup

```typescript
// lib/postmark.ts
import { ServerClient } from 'postmark';

export const postmark = new ServerClient(process.env.POSTMARK_API_TOKEN!);
```

### Sending with Templates

```typescript
// Using Postmark Templates (created in dashboard)
await postmark.sendEmailWithTemplate({
  From: 'team@yourdomain.com',
  To: 'user@example.com',
  TemplateAlias: 'welcome',
  TemplateModel: {
    name: 'John',
    product_name: 'Your App',
    action_url: 'https://yourapp.com/verify?token=abc',
    support_email: 'support@yourdomain.com',
  },
});
```

### Sending Raw HTML

```typescript
await postmark.sendEmail({
  From: 'team@yourdomain.com',
  To: 'user@example.com',
  Subject: 'Welcome to Our App',
  HtmlBody: '<html><body><h1>Welcome!</h1></body></html>',
  TextBody: 'Welcome!',
  MessageStream: 'outbound', // Use message streams
});
```

### Batch Sending

```typescript
await postmark.sendEmailBatch([
  {
    From: 'team@yourdomain.com',
    To: 'user1@example.com',
    Subject: 'Notification',
    TextBody: 'Hello User 1',
    MessageStream: 'broadcast',
  },
  {
    From: 'team@yourdomain.com',
    To: 'user2@example.com',
    Subject: 'Notification',
    TextBody: 'Hello User 2',
    MessageStream: 'broadcast',
  },
]);
```

## Webhook Handling

### Resend Webhooks

```typescript
// app/api/webhooks/resend/route.ts
import { headers } from 'next/headers';
import crypto from 'crypto';

export async function POST(request: Request) {
  const body = await request.text();
  const headersList = headers();
  const signature = headersList.get('resend-signature');

  // Verify webhook signature
  const expectedSignature = crypto
    .createHmac('sha256', process.env.RESEND_WEBHOOK_SECRET!)
    .update(body)
    .digest('hex');

  if (signature !== expectedSignature) {
    return Response.json({ error: 'Invalid signature' }, { status: 401 });
  }

  const event = JSON.parse(body);

  switch (event.type) {
    case 'email.delivered':
      console.log('Email delivered:', event.data.email_id);
      break;
    case 'email.bounced':
      await handleBounce(event.data.email);
      break;
    case 'email.complained':
      await handleComplaint(event.data.email);
      break;
  }

  return Response.json({ received: true });
}
```

### Postmark Webhooks

```typescript
// app/api/webhooks/postmark/route.ts
export async function POST(request: Request) {
  const event = await request.json();

  switch (event.RecordType) {
    case 'Delivery':
      console.log('Delivered to:', event.Recipient);
      break;
    case 'Bounce':
      await handleBounce({
        email: event.Email,
        type: event.Type, // HardBounce, SoftBounce
        description: event.Description,
      });
      break;
    case 'SpamComplaint':
      await handleComplaint(event.Email);
      break;
    case 'Open':
      await trackOpen(event.MessageID, event.Recipient);
      break;
    case 'Click':
      await trackClick(event.MessageID, event.OriginalLink);
      break;
  }

  return Response.json({ received: true });
}
```

## Email Templates Library

### Password Reset

```typescript
// emails/PasswordReset.tsx
import { Button, Container, Heading, Text } from '@react-email/components';

export function PasswordResetEmail({
  resetUrl,
  expiresIn,
}: {
  resetUrl: string;
  expiresIn: string;
}) {
  return (
    <Container>
      <Heading>Reset Your Password</Heading>
      <Text>
        We received a request to reset your password. Click the button below to
        create a new password. This link expires in {expiresIn}.
      </Text>
      <Button href={resetUrl}>Reset Password</Button>
      <Text>If you didn't request this, you can safely ignore this email.</Text>
    </Container>
  );
}
```

### Order Confirmation

```typescript
// emails/OrderConfirmation.tsx
export function OrderConfirmationEmail({
  orderNumber,
  items,
  total,
  shippingAddress,
}: OrderConfirmationProps) {
  return (
    <Container>
      <Heading>Order Confirmed: #{orderNumber}</Heading>

      <Section>
        <Heading as="h2">Order Summary</Heading>
        {items.map((item) => (
          <Row key={item.id}>
            <Column>{item.name}</Column>
            <Column>x{item.quantity}</Column>
            <Column>€{item.price.toFixed(2)}</Column>
          </Row>
        ))}
        <Hr />
        <Row>
          <Column>Total</Column>
          <Column>€{total.toFixed(2)}</Column>
        </Row>
      </Section>

      <Section>
        <Heading as="h2">Shipping To</Heading>
        <Text>
          {shippingAddress.name}
          <br />
          {shippingAddress.street}
          <br />
          {shippingAddress.postalCode} {shippingAddress.city}
        </Text>
      </Section>
    </Container>
  );
}
```

## Best Practices

### Deliverability

1. **Authenticate Domain**: Set up SPF, DKIM, DMARC
2. **Use Dedicated IPs**: For high volume (>100K/month)
3. **Message Streams**: Separate transactional from marketing
4. **List Hygiene**: Remove bounces immediately
5. **Consistent Sending**: Avoid sudden volume spikes

### German Requirements (GDPR)

```typescript
// Include unsubscribe link for marketing
const emailFooter = `
  <p>You received this because you subscribed to our newsletter.</p>
  <p><a href="${unsubscribeUrl}">Unsubscribe</a> | <a href="${preferencesUrl}">Manage preferences</a></p>
  <p>Company Name | Address | Germany</p>
`;
```

### Error Handling

```typescript
async function sendEmailWithRetry(emailData: EmailData, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const result = await resend.emails.send(emailData);
      return result;
    } catch (error) {
      if (attempt === maxRetries) throw error;

      // Exponential backoff
      await new Promise((r) => setTimeout(r, Math.pow(2, attempt) * 1000));
    }
  }
}
```

## Pricing Comparison (2024)

| Volume | Resend | Postmark |
|--------|--------|----------|
| 10,000 | ~$20 | $15 |
| 100,000 | ~$80 | $95 |
| 300,000 | ~$200 | $245 |
| 1,000,000 | ~$600 | $695 |

## Resources

- [Resend Documentation](https://resend.com/docs)
- [React Email](https://react.email)
- [Postmark Documentation](https://postmarkapp.com/developer)
- [Postmark Templates](https://postmarkapp.com/transactional-email-templates)
