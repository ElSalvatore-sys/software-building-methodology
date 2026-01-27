# Phase 11: Payments & Subscriptions

**Stripe Integration, Billing, and Monetization**

---

## Overview

Implement payment processing with Stripe, including subscriptions, one-time payments, invoicing, and customer portal integration.

---

## Prerequisites

- [ ] Phase 10 (Search) completed
- [ ] Stripe account created
- [ ] Business entity established (for payouts)
- [ ] Pricing strategy defined
- [ ] Database ready for billing tables

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 4, Section 4.9

**Key Principles:**
- "Start with Stripe - switch only if you have a strong reason"
- "Implement webhooks from day one"
- "Never trust client-side payment data"
- "Log everything payment-related"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Database | supabase | - | `npx @supabase/mcp-server` |
| Stripe research | perplexity | - | `npx @anthropic-ai/mcp-server-perplexity` |
| Payment testing | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| Stripe integration | "Stripe React subscription" | stripe_source_id |
| German payments | "Stripe SEPA Germany" | 31cff735-02b7-437b-9979-6edbcd8d730c |
| PSD2/SCA compliance | "SCA strong authentication" | 31cff735-02b7-437b-9979-6edbcd8d730c |
| Webhook patterns | "Stripe webhook handling" | stripe_source_id |

---

## Step-by-Step Execution

### Step 1: Stripe Setup & Configuration

**1.1: Install Stripe SDK**

```bash
npm install stripe @stripe/stripe-js @stripe/react-stripe-js
```

**1.2: Environment Variables**

```bash
# .env.local
STRIPE_SECRET_KEY=sk_test_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRICE_ID_BASIC=price_...
STRIPE_PRICE_ID_PRO=price_...
STRIPE_PRICE_ID_ENTERPRISE=price_...
```

**1.3: Stripe Client Configuration**

```typescript
// src/lib/stripe.ts
import Stripe from 'stripe'

if (!process.env.STRIPE_SECRET_KEY) {
  throw new Error('STRIPE_SECRET_KEY is not set')
}

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY, {
  apiVersion: '2024-04-10',
  typescript: true,
})

// Price IDs for subscription tiers
export const PRICE_IDS = {
  basic: process.env.STRIPE_PRICE_ID_BASIC!,
  pro: process.env.STRIPE_PRICE_ID_PRO!,
  enterprise: process.env.STRIPE_PRICE_ID_ENTERPRISE!,
} as const

export type PriceTier = keyof typeof PRICE_IDS
```

```typescript
// src/lib/stripe-client.ts
import { loadStripe, Stripe } from '@stripe/stripe-js'

let stripePromise: Promise<Stripe | null>

export const getStripe = () => {
  if (!stripePromise) {
    stripePromise = loadStripe(process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!)
  }
  return stripePromise
}
```

**Verification:**
- [ ] Stripe SDK installed
- [ ] Environment variables set
- [ ] Test mode keys configured

---

### Step 2: Database Schema for Billing

```sql
-- supabase/migrations/xxx_billing_tables.sql

-- Customers table (synced with Stripe)
CREATE TABLE public.customers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  stripe_customer_id TEXT UNIQUE NOT NULL,
  email TEXT NOT NULL,
  name TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id)
);

-- Subscriptions table
CREATE TABLE public.subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  stripe_subscription_id TEXT UNIQUE NOT NULL,
  stripe_price_id TEXT NOT NULL,
  status TEXT NOT NULL CHECK (status IN (
    'active', 'past_due', 'canceled', 'incomplete',
    'incomplete_expired', 'trialing', 'unpaid', 'paused'
  )),
  current_period_start TIMESTAMPTZ NOT NULL,
  current_period_end TIMESTAMPTZ NOT NULL,
  cancel_at_period_end BOOLEAN DEFAULT FALSE,
  canceled_at TIMESTAMPTZ,
  trial_start TIMESTAMPTZ,
  trial_end TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id)
);

-- Invoices table
CREATE TABLE public.invoices (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  stripe_invoice_id TEXT UNIQUE NOT NULL,
  stripe_subscription_id TEXT,
  amount_due INTEGER NOT NULL,
  amount_paid INTEGER NOT NULL,
  currency TEXT NOT NULL DEFAULT 'usd',
  status TEXT NOT NULL,
  invoice_pdf TEXT,
  hosted_invoice_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Payment methods table
CREATE TABLE public.payment_methods (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  stripe_payment_method_id TEXT UNIQUE NOT NULL,
  type TEXT NOT NULL,
  card_brand TEXT,
  card_last4 TEXT,
  card_exp_month INTEGER,
  card_exp_year INTEGER,
  is_default BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_customers_user ON public.customers(user_id);
CREATE INDEX idx_customers_stripe ON public.customers(stripe_customer_id);
CREATE INDEX idx_subscriptions_user ON public.subscriptions(user_id);
CREATE INDEX idx_subscriptions_stripe ON public.subscriptions(stripe_subscription_id);
CREATE INDEX idx_subscriptions_status ON public.subscriptions(status);
CREATE INDEX idx_invoices_user ON public.invoices(user_id);
CREATE INDEX idx_payment_methods_user ON public.payment_methods(user_id);

-- RLS Policies
ALTER TABLE public.customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.subscriptions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.payment_methods ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own customer data"
  ON public.customers FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "Users can view own subscription"
  ON public.subscriptions FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "Users can view own invoices"
  ON public.invoices FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "Users can view own payment methods"
  ON public.payment_methods FOR SELECT
  USING (user_id = auth.uid());

-- Triggers
CREATE TRIGGER update_customers_updated_at
  BEFORE UPDATE ON public.customers
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at();

CREATE TRIGGER update_subscriptions_updated_at
  BEFORE UPDATE ON public.subscriptions
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at();
```

**Verification:**
- [ ] Billing tables created
- [ ] Indexes added
- [ ] RLS policies configured

---

### Step 3: Billing Service Layer

```typescript
// src/services/billing.ts
import { stripe, PRICE_IDS, type PriceTier } from '@/lib/stripe'
import { supabase, supabaseAdmin } from '@/lib/supabase'
import type Stripe from 'stripe'

export interface SubscriptionWithProduct {
  id: string
  status: string
  currentPeriodEnd: Date
  cancelAtPeriodEnd: boolean
  priceId: string
  tier: PriceTier | null
}

export class BillingService {
  /**
   * Get or create Stripe customer for user
   */
  static async getOrCreateCustomer(userId: string, email: string, name?: string): Promise<string> {
    // Check if customer exists in DB
    const { data: existingCustomer } = await supabase
      .from('customers')
      .select('stripe_customer_id')
      .eq('user_id', userId)
      .single()

    if (existingCustomer) {
      return existingCustomer.stripe_customer_id
    }

    // Create in Stripe
    const customer = await stripe.customers.create({
      email,
      name,
      metadata: { supabase_user_id: userId },
    })

    // Save to DB
    await supabaseAdmin.from('customers').insert({
      user_id: userId,
      stripe_customer_id: customer.id,
      email,
      name,
    })

    return customer.id
  }

  /**
   * Create checkout session for subscription
   */
  static async createCheckoutSession(
    userId: string,
    priceId: string,
    successUrl: string,
    cancelUrl: string
  ): Promise<string> {
    const { data: { user } } = await supabase.auth.getUser()
    if (!user) throw new Error('Not authenticated')

    const customerId = await this.getOrCreateCustomer(
      userId,
      user.email!,
      user.user_metadata?.full_name
    )

    const session = await stripe.checkout.sessions.create({
      customer: customerId,
      mode: 'subscription',
      payment_method_types: ['card', 'sepa_debit'], // SEPA for Germany
      line_items: [{ price: priceId, quantity: 1 }],
      success_url: successUrl,
      cancel_url: cancelUrl,
      subscription_data: {
        metadata: { supabase_user_id: userId },
      },
      allow_promotion_codes: true,
      billing_address_collection: 'required',
      tax_id_collection: { enabled: true },
    })

    return session.url!
  }

  /**
   * Create customer portal session
   */
  static async createPortalSession(userId: string, returnUrl: string): Promise<string> {
    const { data: customer } = await supabase
      .from('customers')
      .select('stripe_customer_id')
      .eq('user_id', userId)
      .single()

    if (!customer) throw new Error('No customer found')

    const session = await stripe.billingPortal.sessions.create({
      customer: customer.stripe_customer_id,
      return_url: returnUrl,
    })

    return session.url
  }

  /**
   * Get user's active subscription
   */
  static async getSubscription(userId: string): Promise<SubscriptionWithProduct | null> {
    const { data } = await supabase
      .from('subscriptions')
      .select('*')
      .eq('user_id', userId)
      .in('status', ['active', 'trialing', 'past_due'])
      .single()

    if (!data) return null

    // Determine tier from price ID
    const tier = (Object.entries(PRICE_IDS).find(
      ([, id]) => id === data.stripe_price_id
    )?.[0] as PriceTier) || null

    return {
      id: data.id,
      status: data.status,
      currentPeriodEnd: new Date(data.current_period_end),
      cancelAtPeriodEnd: data.cancel_at_period_end,
      priceId: data.stripe_price_id,
      tier,
    }
  }

  /**
   * Cancel subscription at period end
   */
  static async cancelSubscription(userId: string): Promise<void> {
    const { data: subscription } = await supabase
      .from('subscriptions')
      .select('stripe_subscription_id')
      .eq('user_id', userId)
      .single()

    if (!subscription) throw new Error('No subscription found')

    await stripe.subscriptions.update(subscription.stripe_subscription_id, {
      cancel_at_period_end: true,
    })
  }

  /**
   * Resume canceled subscription
   */
  static async resumeSubscription(userId: string): Promise<void> {
    const { data: subscription } = await supabase
      .from('subscriptions')
      .select('stripe_subscription_id')
      .eq('user_id', userId)
      .single()

    if (!subscription) throw new Error('No subscription found')

    await stripe.subscriptions.update(subscription.stripe_subscription_id, {
      cancel_at_period_end: false,
    })
  }

  /**
   * Get user's invoices
   */
  static async getInvoices(userId: string, limit = 10) {
    const { data } = await supabase
      .from('invoices')
      .select('*')
      .eq('user_id', userId)
      .order('created_at', { ascending: false })
      .limit(limit)

    return data || []
  }

  /**
   * Change subscription plan
   */
  static async changePlan(userId: string, newPriceId: string): Promise<void> {
    const { data: subscription } = await supabase
      .from('subscriptions')
      .select('stripe_subscription_id')
      .eq('user_id', userId)
      .single()

    if (!subscription) throw new Error('No subscription found')

    const stripeSubscription = await stripe.subscriptions.retrieve(
      subscription.stripe_subscription_id
    )

    await stripe.subscriptions.update(subscription.stripe_subscription_id, {
      items: [{
        id: stripeSubscription.items.data[0].id,
        price: newPriceId,
      }],
      proration_behavior: 'create_prorations',
    })
  }
}
```

**Verification:**
- [ ] Billing service created
- [ ] Checkout session working
- [ ] Portal session working
- [ ] Subscription queries working

---

### Step 4: Stripe Webhook Handler

```typescript
// src/app/api/webhooks/stripe/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { stripe } from '@/lib/stripe'
import { supabaseAdmin } from '@/lib/supabase'
import type Stripe from 'stripe'

const webhookSecret = process.env.STRIPE_WEBHOOK_SECRET!

export async function POST(req: NextRequest) {
  const body = await req.text()
  const signature = req.headers.get('stripe-signature')!

  let event: Stripe.Event

  try {
    event = stripe.webhooks.constructEvent(body, signature, webhookSecret)
  } catch (err) {
    console.error('Webhook signature verification failed:', err)
    return NextResponse.json({ error: 'Invalid signature' }, { status: 400 })
  }

  try {
    switch (event.type) {
      case 'customer.subscription.created':
      case 'customer.subscription.updated':
        await handleSubscriptionChange(event.data.object as Stripe.Subscription)
        break

      case 'customer.subscription.deleted':
        await handleSubscriptionDeleted(event.data.object as Stripe.Subscription)
        break

      case 'invoice.paid':
        await handleInvoicePaid(event.data.object as Stripe.Invoice)
        break

      case 'invoice.payment_failed':
        await handleInvoicePaymentFailed(event.data.object as Stripe.Invoice)
        break

      case 'customer.updated':
        await handleCustomerUpdated(event.data.object as Stripe.Customer)
        break

      case 'payment_method.attached':
        await handlePaymentMethodAttached(event.data.object as Stripe.PaymentMethod)
        break

      case 'payment_method.detached':
        await handlePaymentMethodDetached(event.data.object as Stripe.PaymentMethod)
        break

      default:
        console.log(`Unhandled event type: ${event.type}`)
    }

    return NextResponse.json({ received: true })
  } catch (error) {
    console.error('Webhook handler error:', error)
    return NextResponse.json({ error: 'Webhook handler failed' }, { status: 500 })
  }
}

async function handleSubscriptionChange(subscription: Stripe.Subscription) {
  const userId = subscription.metadata.supabase_user_id
  if (!userId) {
    console.error('No supabase_user_id in subscription metadata')
    return
  }

  const priceId = subscription.items.data[0]?.price.id

  await supabaseAdmin.from('subscriptions').upsert({
    user_id: userId,
    stripe_subscription_id: subscription.id,
    stripe_price_id: priceId,
    status: subscription.status,
    current_period_start: new Date(subscription.current_period_start * 1000).toISOString(),
    current_period_end: new Date(subscription.current_period_end * 1000).toISOString(),
    cancel_at_period_end: subscription.cancel_at_period_end,
    canceled_at: subscription.canceled_at
      ? new Date(subscription.canceled_at * 1000).toISOString()
      : null,
    trial_start: subscription.trial_start
      ? new Date(subscription.trial_start * 1000).toISOString()
      : null,
    trial_end: subscription.trial_end
      ? new Date(subscription.trial_end * 1000).toISOString()
      : null,
  }, { onConflict: 'stripe_subscription_id' })

  console.log(`Subscription ${subscription.id} updated for user ${userId}`)
}

async function handleSubscriptionDeleted(subscription: Stripe.Subscription) {
  await supabaseAdmin
    .from('subscriptions')
    .update({ status: 'canceled' })
    .eq('stripe_subscription_id', subscription.id)

  console.log(`Subscription ${subscription.id} deleted`)
}

async function handleInvoicePaid(invoice: Stripe.Invoice) {
  const customerId = invoice.customer as string

  // Get user from customer
  const { data: customer } = await supabaseAdmin
    .from('customers')
    .select('user_id')
    .eq('stripe_customer_id', customerId)
    .single()

  if (!customer) return

  await supabaseAdmin.from('invoices').upsert({
    user_id: customer.user_id,
    stripe_invoice_id: invoice.id,
    stripe_subscription_id: invoice.subscription as string,
    amount_due: invoice.amount_due,
    amount_paid: invoice.amount_paid,
    currency: invoice.currency,
    status: invoice.status || 'paid',
    invoice_pdf: invoice.invoice_pdf,
    hosted_invoice_url: invoice.hosted_invoice_url,
  }, { onConflict: 'stripe_invoice_id' })

  console.log(`Invoice ${invoice.id} recorded`)
}

async function handleInvoicePaymentFailed(invoice: Stripe.Invoice) {
  const customerId = invoice.customer as string

  const { data: customer } = await supabaseAdmin
    .from('customers')
    .select('user_id, email')
    .eq('stripe_customer_id', customerId)
    .single()

  if (!customer) return

  // TODO: Send payment failed email
  console.log(`Payment failed for user ${customer.user_id}, email: ${customer.email}`)
}

async function handleCustomerUpdated(customer: Stripe.Customer) {
  await supabaseAdmin
    .from('customers')
    .update({
      email: customer.email,
      name: customer.name,
    })
    .eq('stripe_customer_id', customer.id)
}

async function handlePaymentMethodAttached(paymentMethod: Stripe.PaymentMethod) {
  const customerId = paymentMethod.customer as string

  const { data: customer } = await supabaseAdmin
    .from('customers')
    .select('user_id')
    .eq('stripe_customer_id', customerId)
    .single()

  if (!customer) return

  await supabaseAdmin.from('payment_methods').upsert({
    user_id: customer.user_id,
    stripe_payment_method_id: paymentMethod.id,
    type: paymentMethod.type,
    card_brand: paymentMethod.card?.brand,
    card_last4: paymentMethod.card?.last4,
    card_exp_month: paymentMethod.card?.exp_month,
    card_exp_year: paymentMethod.card?.exp_year,
  }, { onConflict: 'stripe_payment_method_id' })
}

async function handlePaymentMethodDetached(paymentMethod: Stripe.PaymentMethod) {
  await supabaseAdmin
    .from('payment_methods')
    .delete()
    .eq('stripe_payment_method_id', paymentMethod.id)
}
```

**Verification:**
- [ ] Webhook endpoint created
- [ ] Signature verification working
- [ ] All events handled
- [ ] Database sync working

---

### Step 5: React Hooks for Billing

```typescript
// src/hooks/use-billing.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { BillingService } from '@/services/billing'
import { useAuth } from '@/hooks/use-auth'

export const billingKeys = {
  all: ['billing'] as const,
  subscription: () => [...billingKeys.all, 'subscription'] as const,
  invoices: () => [...billingKeys.all, 'invoices'] as const,
}

export function useSubscription() {
  const { user } = useAuth()

  return useQuery({
    queryKey: billingKeys.subscription(),
    queryFn: () => BillingService.getSubscription(user!.id),
    enabled: !!user,
  })
}

export function useInvoices(limit = 10) {
  const { user } = useAuth()

  return useQuery({
    queryKey: billingKeys.invoices(),
    queryFn: () => BillingService.getInvoices(user!.id, limit),
    enabled: !!user,
  })
}

export function useCreateCheckout() {
  const { user } = useAuth()

  return useMutation({
    mutationFn: async (priceId: string) => {
      const url = await BillingService.createCheckoutSession(
        user!.id,
        priceId,
        `${window.location.origin}/billing/success`,
        `${window.location.origin}/billing/canceled`
      )
      window.location.href = url
    },
  })
}

export function useCreatePortal() {
  const { user } = useAuth()

  return useMutation({
    mutationFn: async () => {
      const url = await BillingService.createPortalSession(
        user!.id,
        `${window.location.origin}/settings/billing`
      )
      window.location.href = url
    },
  })
}

export function useCancelSubscription() {
  const { user } = useAuth()
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: () => BillingService.cancelSubscription(user!.id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: billingKeys.subscription() })
    },
  })
}

export function useResumeSubscription() {
  const { user } = useAuth()
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: () => BillingService.resumeSubscription(user!.id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: billingKeys.subscription() })
    },
  })
}

export function useChangePlan() {
  const { user } = useAuth()
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (newPriceId: string) => BillingService.changePlan(user!.id, newPriceId),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: billingKeys.subscription() })
    },
  })
}
```

---

### Step 6: Billing UI Components

```typescript
// src/components/features/billing/pricing-table.tsx
'use client'

import { Button } from '@/components/ui/button'
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from '@/components/ui/card'
import { Badge } from '@/components/ui/badge'
import { Check } from 'lucide-react'
import { useCreateCheckout, useSubscription } from '@/hooks/use-billing'
import { PRICE_IDS } from '@/lib/stripe'

const plans = [
  {
    name: 'Basic',
    description: 'For individuals and small teams',
    price: '$9',
    priceId: PRICE_IDS.basic,
    features: [
      'Up to 3 workspaces',
      '100 tasks per workspace',
      '1GB file storage',
      'Email support',
    ],
  },
  {
    name: 'Pro',
    description: 'For growing teams',
    price: '$29',
    priceId: PRICE_IDS.pro,
    popular: true,
    features: [
      'Unlimited workspaces',
      'Unlimited tasks',
      '10GB file storage',
      'Priority support',
      'Advanced analytics',
      'Custom branding',
    ],
  },
  {
    name: 'Enterprise',
    description: 'For large organizations',
    price: '$99',
    priceId: PRICE_IDS.enterprise,
    features: [
      'Everything in Pro',
      '100GB file storage',
      'SSO / SAML',
      'Dedicated support',
      'Custom integrations',
      'SLA guarantee',
    ],
  },
]

export function PricingTable() {
  const { data: subscription } = useSubscription()
  const createCheckout = useCreateCheckout()

  const currentPriceId = subscription?.priceId

  return (
    <div className="grid gap-6 md:grid-cols-3">
      {plans.map((plan) => {
        const isCurrent = currentPriceId === plan.priceId
        const isActive = subscription?.status === 'active' || subscription?.status === 'trialing'

        return (
          <Card
            key={plan.name}
            className={plan.popular ? 'border-primary shadow-lg' : ''}
          >
            <CardHeader>
              <div className="flex items-center justify-between">
                <CardTitle>{plan.name}</CardTitle>
                {plan.popular && <Badge>Popular</Badge>}
                {isCurrent && <Badge variant="secondary">Current</Badge>}
              </div>
              <CardDescription>{plan.description}</CardDescription>
            </CardHeader>
            <CardContent>
              <div className="mb-6">
                <span className="text-4xl font-bold">{plan.price}</span>
                <span className="text-muted-foreground">/month</span>
              </div>
              <ul className="space-y-3">
                {plan.features.map((feature) => (
                  <li key={feature} className="flex items-center gap-2">
                    <Check className="h-4 w-4 text-primary" />
                    <span className="text-sm">{feature}</span>
                  </li>
                ))}
              </ul>
            </CardContent>
            <CardFooter>
              <Button
                className="w-full"
                variant={plan.popular ? 'default' : 'outline'}
                disabled={isCurrent || createCheckout.isPending}
                onClick={() => createCheckout.mutate(plan.priceId)}
              >
                {isCurrent ? 'Current Plan' : isActive ? 'Switch Plan' : 'Get Started'}
              </Button>
            </CardFooter>
          </Card>
        )
      })}
    </div>
  )
}
```

```typescript
// src/components/features/billing/subscription-status.tsx
'use client'

import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card'
import { Button } from '@/components/ui/button'
import { Badge } from '@/components/ui/badge'
import { Alert, AlertDescription } from '@/components/ui/alert'
import {
  useSubscription,
  useCancelSubscription,
  useResumeSubscription,
  useCreatePortal,
} from '@/hooks/use-billing'
import { format } from 'date-fns'
import { AlertTriangle, CreditCard, Settings } from 'lucide-react'

const statusColors = {
  active: 'bg-green-100 text-green-800',
  trialing: 'bg-blue-100 text-blue-800',
  past_due: 'bg-yellow-100 text-yellow-800',
  canceled: 'bg-gray-100 text-gray-800',
  unpaid: 'bg-red-100 text-red-800',
}

export function SubscriptionStatus() {
  const { data: subscription, isLoading } = useSubscription()
  const cancelSubscription = useCancelSubscription()
  const resumeSubscription = useResumeSubscription()
  const createPortal = useCreatePortal()

  if (isLoading) {
    return <div className="animate-pulse h-48 bg-muted rounded-lg" />
  }

  if (!subscription) {
    return (
      <Card>
        <CardHeader>
          <CardTitle>No Active Subscription</CardTitle>
          <CardDescription>
            Choose a plan to get started with all features.
          </CardDescription>
        </CardHeader>
        <CardContent>
          <Button onClick={() => window.location.href = '/pricing'}>
            View Plans
          </Button>
        </CardContent>
      </Card>
    )
  }

  return (
    <Card>
      <CardHeader>
        <div className="flex items-center justify-between">
          <div>
            <CardTitle className="flex items-center gap-2">
              {subscription.tier?.charAt(0).toUpperCase()}{subscription.tier?.slice(1)} Plan
              <Badge className={statusColors[subscription.status as keyof typeof statusColors]}>
                {subscription.status}
              </Badge>
            </CardTitle>
            <CardDescription>
              {subscription.cancelAtPeriodEnd
                ? `Cancels on ${format(subscription.currentPeriodEnd, 'MMMM d, yyyy')}`
                : `Renews on ${format(subscription.currentPeriodEnd, 'MMMM d, yyyy')}`}
            </CardDescription>
          </div>
        </div>
      </CardHeader>
      <CardContent className="space-y-4">
        {subscription.status === 'past_due' && (
          <Alert variant="destructive">
            <AlertTriangle className="h-4 w-4" />
            <AlertDescription>
              Your payment is past due. Please update your payment method to avoid service interruption.
            </AlertDescription>
          </Alert>
        )}

        {subscription.cancelAtPeriodEnd && (
          <Alert>
            <AlertDescription>
              Your subscription will be canceled at the end of the billing period.
              <Button
                variant="link"
                className="p-0 ml-2"
                onClick={() => resumeSubscription.mutate()}
                disabled={resumeSubscription.isPending}
              >
                Resume subscription
              </Button>
            </AlertDescription>
          </Alert>
        )}

        <div className="flex gap-3">
          <Button
            variant="outline"
            onClick={() => createPortal.mutate()}
            disabled={createPortal.isPending}
          >
            <CreditCard className="h-4 w-4 mr-2" />
            Manage Payment
          </Button>
          <Button
            variant="outline"
            onClick={() => createPortal.mutate()}
            disabled={createPortal.isPending}
          >
            <Settings className="h-4 w-4 mr-2" />
            Billing Portal
          </Button>
          {!subscription.cancelAtPeriodEnd && (
            <Button
              variant="ghost"
              className="text-destructive"
              onClick={() => cancelSubscription.mutate()}
              disabled={cancelSubscription.isPending}
            >
              Cancel Subscription
            </Button>
          )}
        </div>
      </CardContent>
    </Card>
  )
}
```

```typescript
// src/components/features/billing/invoice-list.tsx
'use client'

import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Button } from '@/components/ui/button'
import { Badge } from '@/components/ui/badge'
import { useInvoices } from '@/hooks/use-billing'
import { format } from 'date-fns'
import { Download, ExternalLink } from 'lucide-react'

export function InvoiceList() {
  const { data: invoices, isLoading } = useInvoices()

  if (isLoading) {
    return <div className="animate-pulse h-48 bg-muted rounded-lg" />
  }

  if (!invoices?.length) {
    return (
      <Card>
        <CardHeader>
          <CardTitle>Invoices</CardTitle>
        </CardHeader>
        <CardContent>
          <p className="text-muted-foreground">No invoices yet.</p>
        </CardContent>
      </Card>
    )
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>Invoices</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="space-y-3">
          {invoices.map((invoice) => (
            <div
              key={invoice.id}
              className="flex items-center justify-between py-3 border-b last:border-0"
            >
              <div>
                <p className="font-medium">
                  {format(new Date(invoice.created_at), 'MMMM d, yyyy')}
                </p>
                <p className="text-sm text-muted-foreground">
                  {(invoice.amount_paid / 100).toLocaleString('en-US', {
                    style: 'currency',
                    currency: invoice.currency,
                  })}
                </p>
              </div>
              <div className="flex items-center gap-2">
                <Badge variant={invoice.status === 'paid' ? 'default' : 'secondary'}>
                  {invoice.status}
                </Badge>
                {invoice.invoice_pdf && (
                  <Button variant="ghost" size="icon" asChild>
                    <a href={invoice.invoice_pdf} target="_blank" rel="noopener noreferrer">
                      <Download className="h-4 w-4" />
                    </a>
                  </Button>
                )}
                {invoice.hosted_invoice_url && (
                  <Button variant="ghost" size="icon" asChild>
                    <a href={invoice.hosted_invoice_url} target="_blank" rel="noopener noreferrer">
                      <ExternalLink className="h-4 w-4" />
                    </a>
                  </Button>
                )}
              </div>
            </div>
          ))}
        </div>
      </CardContent>
    </Card>
  )
}
```

**Verification:**
- [ ] Pricing table displaying
- [ ] Subscription status showing
- [ ] Invoice list working
- [ ] Checkout flow functional

---

### Step 7: Feature Gating

```typescript
// src/lib/features.ts
import type { PriceTier } from '@/lib/stripe'

export const FEATURE_LIMITS = {
  basic: {
    workspaces: 3,
    tasksPerWorkspace: 100,
    storageBytes: 1 * 1024 * 1024 * 1024, // 1GB
    features: ['tasks', 'workspaces', 'basic_search'],
  },
  pro: {
    workspaces: Infinity,
    tasksPerWorkspace: Infinity,
    storageBytes: 10 * 1024 * 1024 * 1024, // 10GB
    features: ['tasks', 'workspaces', 'advanced_search', 'analytics', 'custom_branding'],
  },
  enterprise: {
    workspaces: Infinity,
    tasksPerWorkspace: Infinity,
    storageBytes: 100 * 1024 * 1024 * 1024, // 100GB
    features: ['tasks', 'workspaces', 'advanced_search', 'analytics', 'custom_branding', 'sso', 'api_access'],
  },
} as const

export function hasFeature(tier: PriceTier | null, feature: string): boolean {
  if (!tier) return false
  return FEATURE_LIMITS[tier].features.includes(feature)
}

export function getLimit(tier: PriceTier | null, limit: keyof typeof FEATURE_LIMITS.basic): number {
  if (!tier) return 0
  return FEATURE_LIMITS[tier][limit] as number
}
```

```typescript
// src/hooks/use-feature-gate.ts
import { useSubscription } from '@/hooks/use-billing'
import { hasFeature, getLimit } from '@/lib/features'

export function useFeatureGate(feature: string) {
  const { data: subscription } = useSubscription()

  return {
    hasAccess: hasFeature(subscription?.tier || null, feature),
    tier: subscription?.tier,
    isLoading: false,
  }
}

export function useFeatureLimit(limit: 'workspaces' | 'tasksPerWorkspace' | 'storageBytes') {
  const { data: subscription } = useSubscription()

  return {
    limit: getLimit(subscription?.tier || null, limit),
    tier: subscription?.tier,
  }
}
```

```typescript
// src/components/features/billing/feature-gate.tsx
'use client'

import { useFeatureGate } from '@/hooks/use-feature-gate'
import { Button } from '@/components/ui/button'
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card'
import { Lock } from 'lucide-react'
import Link from 'next/link'

interface FeatureGateProps {
  feature: string
  children: React.ReactNode
  fallback?: React.ReactNode
}

export function FeatureGate({ feature, children, fallback }: FeatureGateProps) {
  const { hasAccess, tier } = useFeatureGate(feature)

  if (hasAccess) {
    return <>{children}</>
  }

  if (fallback) {
    return <>{fallback}</>
  }

  return (
    <Card className="border-dashed">
      <CardHeader className="text-center">
        <div className="mx-auto mb-4 p-3 rounded-full bg-muted w-fit">
          <Lock className="h-6 w-6 text-muted-foreground" />
        </div>
        <CardTitle>Upgrade Required</CardTitle>
        <CardDescription>
          This feature requires a higher plan.
          {tier && ` You're currently on the ${tier} plan.`}
        </CardDescription>
      </CardHeader>
      <CardContent className="text-center">
        <Button asChild>
          <Link href="/pricing">View Plans</Link>
        </Button>
      </CardContent>
    </Card>
  )
}
```

**Verification:**
- [ ] Feature limits defined
- [ ] Feature gate component working
- [ ] Hooks checking access correctly

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Checkout flow working end-to-end
- [ ] Webhooks processing correctly
- [ ] Subscription status syncing
- [ ] Customer portal accessible
- [ ] Feature gating functional
- [ ] Test mode payments verified

### Automated Checks

```bash
# Test webhook locally
stripe listen --forward-to localhost:3000/api/webhooks/stripe

# Trigger test events
stripe trigger checkout.session.completed
stripe trigger customer.subscription.created
stripe trigger invoice.paid
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Webhook 400 error | Invalid signature | Check STRIPE_WEBHOOK_SECRET |
| Customer not found | Missing metadata | Ensure supabase_user_id in metadata |
| Subscription not syncing | Webhook not processing | Check webhook logs in Stripe dashboard |
| Portal session fails | No customer | Ensure customer created before portal |

---

## German Market Considerations

```typescript
// Additional setup for German market

// 1. Enable SEPA Direct Debit
// In Stripe Dashboard: Settings > Payment Methods > Enable SEPA

// 2. VAT/Tax collection
const session = await stripe.checkout.sessions.create({
  // ... other options
  automatic_tax: { enabled: true },
  tax_id_collection: { enabled: true },
  customer_update: {
    address: 'auto',
    name: 'auto',
  },
})

// 3. German invoice requirements
// Ensure Stripe is configured with:
// - Business address
// - VAT number (USt-IdNr)
// - Invoice numbering
// - Reverse charge for B2B EU
```

---

## Files Created/Modified

- `src/lib/stripe.ts` - Stripe configuration
- `src/lib/stripe-client.ts` - Client-side Stripe
- `supabase/migrations/xxx_billing_tables.sql` - Billing schema
- `src/services/billing.ts` - Billing service
- `src/app/api/webhooks/stripe/route.ts` - Webhook handler
- `src/hooks/use-billing.ts` - Billing hooks
- `src/components/features/billing/` - UI components
- `src/lib/features.ts` - Feature gating config
- `src/hooks/use-feature-gate.ts` - Feature gate hooks

---

## Next Phase

→ [Phase 12: Email](./phase-12-email.md)

---

*Phase 11 enables monetization of your SaaS.*
