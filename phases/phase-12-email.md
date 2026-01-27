# Phase 12: Email System

**Transactional Email, Templates, and Notification Queues**

---

## Overview

Implement a robust email system for transactional emails, marketing communications, and notification delivery with proper queuing and template management.

---

## Prerequisites

- [ ] Phase 11 (Payments) completed
- [ ] Email service provider account (Resend/SendGrid)
- [ ] Domain verified for sending
- [ ] SPF/DKIM/DMARC configured
- [ ] Database ready for email tables

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 4, Section 4.10

**Key Principles:**
- "Use a dedicated email service, not SMTP directly"
- "Template emails for consistency"
- "Queue emails for reliability"
- "Track delivery and engagement"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Database | supabase | - | `npx @supabase/mcp-server` |
| Email research | perplexity | - | `npx @anthropic-ai/mcp-server-perplexity` |
| Email testing | playwright | - | `npx @anthropic-ai/mcp-server-playwright` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| React Email | "React Email templates" | react_email_source |
| Resend integration | "Resend API email" | resend_source |
| Email queues | "background job email queue" | queue_source |
| GDPR email | "email GDPR consent" | e2c23ac5-8649-4a4f-a492-f4549c50ab6d |

---

## Step-by-Step Execution

### Step 1: Email Provider Setup

**1.1: Install Dependencies**

```bash
npm install resend @react-email/components react-email
```

**1.2: Environment Variables**

```bash
# .env.local
RESEND_API_KEY=re_...
EMAIL_FROM=noreply@yourdomain.com
EMAIL_REPLY_TO=support@yourdomain.com
```

**1.3: Email Client Configuration**

```typescript
// src/lib/email.ts
import { Resend } from 'resend'

if (!process.env.RESEND_API_KEY) {
  throw new Error('RESEND_API_KEY is not set')
}

export const resend = new Resend(process.env.RESEND_API_KEY)

export const EMAIL_CONFIG = {
  from: process.env.EMAIL_FROM || 'noreply@example.com',
  replyTo: process.env.EMAIL_REPLY_TO || 'support@example.com',
}
```

**Verification:**
- [ ] Resend account created
- [ ] API key configured
- [ ] Domain verified

---

### Step 2: Email Database Schema

```sql
-- supabase/migrations/xxx_email_tables.sql

-- Email templates table (for dynamic templates)
CREATE TABLE public.email_templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT UNIQUE NOT NULL,
  subject TEXT NOT NULL,
  html_content TEXT NOT NULL,
  text_content TEXT,
  variables JSONB DEFAULT '[]',
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Email queue table
CREATE TABLE public.email_queue (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  to_email TEXT NOT NULL,
  to_name TEXT,
  from_email TEXT NOT NULL,
  reply_to TEXT,
  subject TEXT NOT NULL,
  html_content TEXT NOT NULL,
  text_content TEXT,
  template_id UUID REFERENCES public.email_templates(id),
  variables JSONB DEFAULT '{}',
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'sending', 'sent', 'failed')),
  attempts INTEGER DEFAULT 0,
  max_attempts INTEGER DEFAULT 3,
  last_attempt_at TIMESTAMPTZ,
  sent_at TIMESTAMPTZ,
  error_message TEXT,
  external_id TEXT,
  metadata JSONB DEFAULT '{}',
  scheduled_for TIMESTAMPTZ DEFAULT NOW(),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Email logs table (for tracking)
CREATE TABLE public.email_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email_queue_id UUID REFERENCES public.email_queue(id),
  user_id UUID REFERENCES auth.users(id),
  to_email TEXT NOT NULL,
  subject TEXT NOT NULL,
  template_name TEXT,
  status TEXT NOT NULL,
  external_id TEXT,
  opened_at TIMESTAMPTZ,
  clicked_at TIMESTAMPTZ,
  bounced_at TIMESTAMPTZ,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Email preferences table
CREATE TABLE public.email_preferences (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  marketing_emails BOOLEAN DEFAULT TRUE,
  product_updates BOOLEAN DEFAULT TRUE,
  weekly_digest BOOLEAN DEFAULT TRUE,
  task_notifications BOOLEAN DEFAULT TRUE,
  mention_notifications BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id)
);

-- Indexes
CREATE INDEX idx_email_queue_status ON public.email_queue(status);
CREATE INDEX idx_email_queue_scheduled ON public.email_queue(scheduled_for) WHERE status = 'pending';
CREATE INDEX idx_email_logs_user ON public.email_logs(user_id);
CREATE INDEX idx_email_logs_to ON public.email_logs(to_email);
CREATE INDEX idx_email_preferences_user ON public.email_preferences(user_id);

-- RLS Policies
ALTER TABLE public.email_templates ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.email_queue ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.email_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.email_preferences ENABLE ROW LEVEL SECURITY;

-- Only service role can access templates and queue
CREATE POLICY "Service role only for templates"
  ON public.email_templates FOR ALL
  USING (auth.role() = 'service_role');

CREATE POLICY "Service role only for queue"
  ON public.email_queue FOR ALL
  USING (auth.role() = 'service_role');

-- Users can view own email logs
CREATE POLICY "Users can view own email logs"
  ON public.email_logs FOR SELECT
  USING (user_id = auth.uid());

-- Users can manage own preferences
CREATE POLICY "Users can view own preferences"
  ON public.email_preferences FOR SELECT
  USING (user_id = auth.uid());

CREATE POLICY "Users can update own preferences"
  ON public.email_preferences FOR UPDATE
  USING (user_id = auth.uid());

CREATE POLICY "Users can insert own preferences"
  ON public.email_preferences FOR INSERT
  WITH CHECK (user_id = auth.uid());

-- Triggers
CREATE TRIGGER update_email_templates_updated_at
  BEFORE UPDATE ON public.email_templates
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at();

CREATE TRIGGER update_email_preferences_updated_at
  BEFORE UPDATE ON public.email_preferences
  FOR EACH ROW EXECUTE FUNCTION public.update_updated_at();

-- Create default preferences on user signup
CREATE OR REPLACE FUNCTION public.create_default_email_preferences()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.email_preferences (user_id)
  VALUES (NEW.id)
  ON CONFLICT (user_id) DO NOTHING;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created_email_prefs
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.create_default_email_preferences();
```

**Verification:**
- [ ] Email tables created
- [ ] Indexes added
- [ ] RLS policies configured
- [ ] Default preferences trigger working

---

### Step 3: React Email Templates

```typescript
// emails/welcome.tsx
import {
  Body,
  Button,
  Container,
  Head,
  Heading,
  Html,
  Img,
  Link,
  Preview,
  Section,
  Text,
} from '@react-email/components'

interface WelcomeEmailProps {
  userName: string
  loginUrl: string
}

export function WelcomeEmail({ userName, loginUrl }: WelcomeEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>Welcome to our platform!</Preview>
      <Body style={main}>
        <Container style={container}>
          <Img
            src="https://yourapp.com/logo.png"
            width="48"
            height="48"
            alt="Logo"
          />
          <Heading style={heading}>Welcome, {userName}!</Heading>
          <Text style={paragraph}>
            Thanks for signing up. We're excited to have you on board.
          </Text>
          <Text style={paragraph}>
            Get started by exploring your dashboard and creating your first workspace.
          </Text>
          <Section style={buttonContainer}>
            <Button style={button} href={loginUrl}>
              Go to Dashboard
            </Button>
          </Section>
          <Text style={footer}>
            If you have any questions, reply to this email or contact{' '}
            <Link href="mailto:support@yourapp.com">support@yourapp.com</Link>
          </Text>
        </Container>
      </Body>
    </Html>
  )
}

const main = {
  backgroundColor: '#f6f9fc',
  fontFamily: '-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif',
}

const container = {
  backgroundColor: '#ffffff',
  margin: '0 auto',
  padding: '40px 20px',
  maxWidth: '560px',
}

const heading = {
  fontSize: '24px',
  fontWeight: '600',
  color: '#1a1a1a',
  margin: '30px 0',
}

const paragraph = {
  fontSize: '16px',
  lineHeight: '26px',
  color: '#525252',
}

const buttonContainer = {
  textAlign: 'center' as const,
  margin: '30px 0',
}

const button = {
  backgroundColor: '#7c3aed',
  borderRadius: '6px',
  color: '#fff',
  fontSize: '16px',
  fontWeight: '600',
  textDecoration: 'none',
  textAlign: 'center' as const,
  padding: '12px 24px',
}

const footer = {
  fontSize: '14px',
  color: '#737373',
  marginTop: '30px',
}

export default WelcomeEmail
```

```typescript
// emails/password-reset.tsx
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
} from '@react-email/components'

interface PasswordResetEmailProps {
  userName: string
  resetUrl: string
  expiresIn: string
}

export function PasswordResetEmail({ userName, resetUrl, expiresIn }: PasswordResetEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>Reset your password</Preview>
      <Body style={main}>
        <Container style={container}>
          <Heading style={heading}>Reset Your Password</Heading>
          <Text style={paragraph}>Hi {userName},</Text>
          <Text style={paragraph}>
            We received a request to reset your password. Click the button below to choose a new password.
          </Text>
          <Section style={buttonContainer}>
            <Button style={button} href={resetUrl}>
              Reset Password
            </Button>
          </Section>
          <Text style={paragraph}>
            This link will expire in {expiresIn}. If you didn't request a password reset, you can safely ignore this email.
          </Text>
          <Text style={footer}>
            For security, this request was received from your account. If you did not make this request, please secure your account.
          </Text>
        </Container>
      </Body>
    </Html>
  )
}

const main = {
  backgroundColor: '#f6f9fc',
  fontFamily: '-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif',
}

const container = {
  backgroundColor: '#ffffff',
  margin: '0 auto',
  padding: '40px 20px',
  maxWidth: '560px',
}

const heading = {
  fontSize: '24px',
  fontWeight: '600',
  color: '#1a1a1a',
  margin: '30px 0',
}

const paragraph = {
  fontSize: '16px',
  lineHeight: '26px',
  color: '#525252',
}

const buttonContainer = {
  textAlign: 'center' as const,
  margin: '30px 0',
}

const button = {
  backgroundColor: '#7c3aed',
  borderRadius: '6px',
  color: '#fff',
  fontSize: '16px',
  fontWeight: '600',
  textDecoration: 'none',
  textAlign: 'center' as const,
  padding: '12px 24px',
}

const footer = {
  fontSize: '14px',
  color: '#737373',
  marginTop: '30px',
}

export default PasswordResetEmail
```

```typescript
// emails/task-notification.tsx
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
} from '@react-email/components'

interface TaskNotificationEmailProps {
  userName: string
  taskTitle: string
  taskDescription?: string
  assignedBy: string
  taskUrl: string
}

export function TaskNotificationEmail({
  userName,
  taskTitle,
  taskDescription,
  assignedBy,
  taskUrl,
}: TaskNotificationEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>New task assigned: {taskTitle}</Preview>
      <Body style={main}>
        <Container style={container}>
          <Heading style={heading}>New Task Assigned</Heading>
          <Text style={paragraph}>Hi {userName},</Text>
          <Text style={paragraph}>
            {assignedBy} assigned you a new task:
          </Text>
          <Section style={taskCard}>
            <Text style={taskTitle}>{taskTitle}</Text>
            {taskDescription && (
              <Text style={taskDesc}>{taskDescription}</Text>
            )}
          </Section>
          <Section style={buttonContainer}>
            <Button style={button} href={taskUrl}>
              View Task
            </Button>
          </Section>
        </Container>
      </Body>
    </Html>
  )
}

const main = {
  backgroundColor: '#f6f9fc',
  fontFamily: '-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif',
}

const container = {
  backgroundColor: '#ffffff',
  margin: '0 auto',
  padding: '40px 20px',
  maxWidth: '560px',
}

const heading = {
  fontSize: '24px',
  fontWeight: '600',
  color: '#1a1a1a',
  margin: '30px 0',
}

const paragraph = {
  fontSize: '16px',
  lineHeight: '26px',
  color: '#525252',
}

const taskCard = {
  backgroundColor: '#f8fafc',
  borderRadius: '8px',
  padding: '20px',
  margin: '20px 0',
}

const taskTitle = {
  fontSize: '18px',
  fontWeight: '600',
  color: '#1a1a1a',
  margin: '0 0 8px 0',
}

const taskDesc = {
  fontSize: '14px',
  color: '#525252',
  margin: '0',
}

const buttonContainer = {
  textAlign: 'center' as const,
  margin: '30px 0',
}

const button = {
  backgroundColor: '#7c3aed',
  borderRadius: '6px',
  color: '#fff',
  fontSize: '16px',
  fontWeight: '600',
  textDecoration: 'none',
  textAlign: 'center' as const,
  padding: '12px 24px',
}

export default TaskNotificationEmail
```

**Verification:**
- [ ] Welcome email template created
- [ ] Password reset template created
- [ ] Task notification template created

---

### Step 4: Email Service Layer

```typescript
// src/services/email.ts
import { resend, EMAIL_CONFIG } from '@/lib/email'
import { supabaseAdmin } from '@/lib/supabase'
import { render } from '@react-email/render'
import { WelcomeEmail } from '@/emails/welcome'
import { PasswordResetEmail } from '@/emails/password-reset'
import { TaskNotificationEmail } from '@/emails/task-notification'

export type EmailTemplate = 'welcome' | 'password-reset' | 'task-notification' | 'invoice' | 'weekly-digest'

interface SendEmailOptions {
  to: string
  toName?: string
  subject: string
  html: string
  text?: string
  replyTo?: string
  userId?: string
  templateName?: string
  metadata?: Record<string, unknown>
}

interface QueueEmailOptions extends Omit<SendEmailOptions, 'html'> {
  template: EmailTemplate
  variables: Record<string, unknown>
  scheduledFor?: Date
}

export class EmailService {
  /**
   * Send email immediately
   */
  static async send(options: SendEmailOptions): Promise<{ id: string }> {
    const { to, toName, subject, html, text, replyTo, userId, templateName, metadata } = options

    try {
      const result = await resend.emails.send({
        from: EMAIL_CONFIG.from,
        to: toName ? `${toName} <${to}>` : to,
        replyTo: replyTo || EMAIL_CONFIG.replyTo,
        subject,
        html,
        text,
      })

      // Log the email
      await supabaseAdmin.from('email_logs').insert({
        user_id: userId,
        to_email: to,
        subject,
        template_name: templateName,
        status: 'sent',
        external_id: result.data?.id,
        metadata,
      })

      return { id: result.data?.id || '' }
    } catch (error) {
      // Log failure
      await supabaseAdmin.from('email_logs').insert({
        user_id: userId,
        to_email: to,
        subject,
        template_name: templateName,
        status: 'failed',
        metadata: { ...metadata, error: String(error) },
      })
      throw error
    }
  }

  /**
   * Queue email for later sending
   */
  static async queue(options: QueueEmailOptions): Promise<{ id: string }> {
    const { to, toName, subject, template, variables, replyTo, userId, scheduledFor } = options

    const html = await this.renderTemplate(template, variables)

    const { data, error } = await supabaseAdmin
      .from('email_queue')
      .insert({
        to_email: to,
        to_name: toName,
        from_email: EMAIL_CONFIG.from,
        reply_to: replyTo || EMAIL_CONFIG.replyTo,
        subject,
        html_content: html,
        variables,
        scheduled_for: scheduledFor?.toISOString() || new Date().toISOString(),
        metadata: { user_id: userId, template },
      })
      .select('id')
      .single()

    if (error) throw error
    return { id: data.id }
  }

  /**
   * Process email queue (called by cron job)
   */
  static async processQueue(batchSize = 10): Promise<number> {
    // Get pending emails
    const { data: emails, error } = await supabaseAdmin
      .from('email_queue')
      .select('*')
      .eq('status', 'pending')
      .lte('scheduled_for', new Date().toISOString())
      .lt('attempts', 3)
      .limit(batchSize)
      .order('scheduled_for', { ascending: true })

    if (error || !emails?.length) return 0

    let processed = 0

    for (const email of emails) {
      try {
        // Mark as sending
        await supabaseAdmin
          .from('email_queue')
          .update({
            status: 'sending',
            attempts: email.attempts + 1,
            last_attempt_at: new Date().toISOString(),
          })
          .eq('id', email.id)

        // Send the email
        const result = await resend.emails.send({
          from: email.from_email,
          to: email.to_name ? `${email.to_name} <${email.to_email}>` : email.to_email,
          replyTo: email.reply_to,
          subject: email.subject,
          html: email.html_content,
          text: email.text_content || undefined,
        })

        // Mark as sent
        await supabaseAdmin
          .from('email_queue')
          .update({
            status: 'sent',
            sent_at: new Date().toISOString(),
            external_id: result.data?.id,
          })
          .eq('id', email.id)

        // Log success
        await supabaseAdmin.from('email_logs').insert({
          email_queue_id: email.id,
          user_id: email.metadata?.user_id,
          to_email: email.to_email,
          subject: email.subject,
          template_name: email.metadata?.template,
          status: 'sent',
          external_id: result.data?.id,
        })

        processed++
      } catch (error) {
        // Mark as failed if max attempts reached
        const newStatus = email.attempts + 1 >= email.max_attempts ? 'failed' : 'pending'

        await supabaseAdmin
          .from('email_queue')
          .update({
            status: newStatus,
            error_message: String(error),
          })
          .eq('id', email.id)
      }
    }

    return processed
  }

  /**
   * Render email template
   */
  static async renderTemplate(template: EmailTemplate, variables: Record<string, unknown>): Promise<string> {
    switch (template) {
      case 'welcome':
        return render(WelcomeEmail(variables as any))

      case 'password-reset':
        return render(PasswordResetEmail(variables as any))

      case 'task-notification':
        return render(TaskNotificationEmail(variables as any))

      default:
        throw new Error(`Unknown template: ${template}`)
    }
  }

  /**
   * Send welcome email
   */
  static async sendWelcome(userId: string, email: string, name: string) {
    const html = await this.renderTemplate('welcome', {
      userName: name,
      loginUrl: `${process.env.NEXT_PUBLIC_APP_URL}/dashboard`,
    })

    return this.send({
      to: email,
      toName: name,
      subject: 'Welcome to Our Platform!',
      html,
      userId,
      templateName: 'welcome',
    })
  }

  /**
   * Send password reset email
   */
  static async sendPasswordReset(email: string, name: string, resetUrl: string) {
    const html = await this.renderTemplate('password-reset', {
      userName: name,
      resetUrl,
      expiresIn: '1 hour',
    })

    return this.send({
      to: email,
      toName: name,
      subject: 'Reset Your Password',
      html,
      templateName: 'password-reset',
    })
  }

  /**
   * Send task notification
   */
  static async sendTaskNotification(
    userId: string,
    email: string,
    name: string,
    task: { title: string; description?: string },
    assignedBy: string,
    taskUrl: string
  ) {
    // Check user preferences
    const { data: prefs } = await supabaseAdmin
      .from('email_preferences')
      .select('task_notifications')
      .eq('user_id', userId)
      .single()

    if (prefs && !prefs.task_notifications) {
      return { id: 'skipped' }
    }

    const html = await this.renderTemplate('task-notification', {
      userName: name,
      taskTitle: task.title,
      taskDescription: task.description,
      assignedBy,
      taskUrl,
    })

    return this.send({
      to: email,
      toName: name,
      subject: `New task assigned: ${task.title}`,
      html,
      userId,
      templateName: 'task-notification',
    })
  }
}
```

**Verification:**
- [ ] Email service created
- [ ] Queue functionality working
- [ ] Template rendering working
- [ ] Preference checking working

---

### Step 5: Email API Routes

```typescript
// src/app/api/email/queue/process/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { EmailService } from '@/services/email'

export async function POST(req: NextRequest) {
  // Verify cron secret
  const authHeader = req.headers.get('authorization')
  if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  try {
    const processed = await EmailService.processQueue(20)
    return NextResponse.json({ processed })
  } catch (error) {
    console.error('Email queue processing error:', error)
    return NextResponse.json({ error: 'Processing failed' }, { status: 500 })
  }
}
```

```typescript
// src/app/api/webhooks/resend/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { supabaseAdmin } from '@/lib/supabase'

// Resend webhook events
type ResendEvent = {
  type: 'email.sent' | 'email.delivered' | 'email.opened' | 'email.clicked' | 'email.bounced' | 'email.complained'
  data: {
    email_id: string
    to: string[]
    subject: string
    created_at: string
  }
}

export async function POST(req: NextRequest) {
  const event = await req.json() as ResendEvent

  try {
    switch (event.type) {
      case 'email.opened':
        await supabaseAdmin
          .from('email_logs')
          .update({ opened_at: new Date().toISOString() })
          .eq('external_id', event.data.email_id)
        break

      case 'email.clicked':
        await supabaseAdmin
          .from('email_logs')
          .update({ clicked_at: new Date().toISOString() })
          .eq('external_id', event.data.email_id)
        break

      case 'email.bounced':
        await supabaseAdmin
          .from('email_logs')
          .update({ bounced_at: new Date().toISOString(), status: 'bounced' })
          .eq('external_id', event.data.email_id)
        break
    }

    return NextResponse.json({ received: true })
  } catch (error) {
    console.error('Resend webhook error:', error)
    return NextResponse.json({ error: 'Webhook failed' }, { status: 500 })
  }
}
```

**Verification:**
- [ ] Queue processing endpoint working
- [ ] Webhook handler functional
- [ ] Events updating logs

---

### Step 6: Email Preferences UI

```typescript
// src/hooks/use-email-preferences.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { supabase } from '@/lib/supabase'
import { useAuth } from '@/hooks/use-auth'

export interface EmailPreferences {
  marketing_emails: boolean
  product_updates: boolean
  weekly_digest: boolean
  task_notifications: boolean
  mention_notifications: boolean
}

export const emailPreferencesKeys = {
  all: ['email-preferences'] as const,
  user: () => [...emailPreferencesKeys.all, 'user'] as const,
}

export function useEmailPreferences() {
  const { user } = useAuth()

  return useQuery({
    queryKey: emailPreferencesKeys.user(),
    queryFn: async () => {
      const { data, error } = await supabase
        .from('email_preferences')
        .select('*')
        .eq('user_id', user!.id)
        .single()

      if (error) throw error
      return data as EmailPreferences
    },
    enabled: !!user,
  })
}

export function useUpdateEmailPreferences() {
  const { user } = useAuth()
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: async (updates: Partial<EmailPreferences>) => {
      const { error } = await supabase
        .from('email_preferences')
        .update(updates)
        .eq('user_id', user!.id)

      if (error) throw error
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: emailPreferencesKeys.user() })
    },
  })
}
```

```typescript
// src/components/features/settings/email-preferences.tsx
'use client'

import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card'
import { Switch } from '@/components/ui/switch'
import { Label } from '@/components/ui/label'
import { useEmailPreferences, useUpdateEmailPreferences } from '@/hooks/use-email-preferences'
import { LoadingSpinner } from '@/components/ui/loading-spinner'

const preferences = [
  {
    key: 'task_notifications' as const,
    label: 'Task Notifications',
    description: 'Get notified when tasks are assigned to you',
  },
  {
    key: 'mention_notifications' as const,
    label: 'Mention Notifications',
    description: 'Get notified when someone mentions you',
  },
  {
    key: 'weekly_digest' as const,
    label: 'Weekly Digest',
    description: 'Receive a weekly summary of your activity',
  },
  {
    key: 'product_updates' as const,
    label: 'Product Updates',
    description: 'Learn about new features and improvements',
  },
  {
    key: 'marketing_emails' as const,
    label: 'Marketing Emails',
    description: 'Receive occasional promotional content',
  },
]

export function EmailPreferencesSettings() {
  const { data, isLoading } = useEmailPreferences()
  const updatePreferences = useUpdateEmailPreferences()

  if (isLoading) {
    return (
      <Card>
        <CardContent className="flex justify-center py-8">
          <LoadingSpinner />
        </CardContent>
      </Card>
    )
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>Email Preferences</CardTitle>
        <CardDescription>
          Manage how and when you receive email notifications.
        </CardDescription>
      </CardHeader>
      <CardContent className="space-y-6">
        {preferences.map((pref) => (
          <div key={pref.key} className="flex items-center justify-between">
            <div className="space-y-0.5">
              <Label htmlFor={pref.key}>{pref.label}</Label>
              <p className="text-sm text-muted-foreground">{pref.description}</p>
            </div>
            <Switch
              id={pref.key}
              checked={data?.[pref.key] ?? true}
              onCheckedChange={(checked) =>
                updatePreferences.mutate({ [pref.key]: checked })
              }
              disabled={updatePreferences.isPending}
            />
          </div>
        ))}
      </CardContent>
    </Card>
  )
}
```

**Verification:**
- [ ] Preferences hooks working
- [ ] Preferences UI functional
- [ ] Updates saving correctly

---

### Step 7: Cron Job Setup

```typescript
// vercel.json (for Vercel cron)
{
  "crons": [
    {
      "path": "/api/email/queue/process",
      "schedule": "*/5 * * * *"
    }
  ]
}
```

```typescript
// Alternative: Supabase Edge Function for queue processing
// supabase/functions/process-email-queue/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

serve(async (req) => {
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  )

  // Get pending emails
  const { data: emails } = await supabase
    .from('email_queue')
    .select('*')
    .eq('status', 'pending')
    .lte('scheduled_for', new Date().toISOString())
    .lt('attempts', 3)
    .limit(10)

  // Process each email...
  // (Similar logic to EmailService.processQueue)

  return new Response(JSON.stringify({ processed: emails?.length || 0 }), {
    headers: { 'Content-Type': 'application/json' },
  })
})
```

**Verification:**
- [ ] Cron job configured
- [ ] Queue processing running
- [ ] Failed emails retrying

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Welcome emails sending on signup
- [ ] Password reset emails working
- [ ] Email queue processing
- [ ] Preferences respected
- [ ] Webhook events tracked
- [ ] Templates rendering correctly

### Automated Checks

```bash
# Preview email templates
npm run email:preview

# Test email sending
curl -X POST http://localhost:3000/api/test/email \
  -H "Content-Type: application/json" \
  -d '{"to": "test@example.com", "template": "welcome"}'
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Emails in spam | SPF/DKIM not set | Configure DNS records |
| Templates not rendering | React Email version | Check component imports |
| Queue stuck | Cron not running | Verify cron configuration |
| Bounces increasing | Invalid emails | Implement email validation |

---

## GDPR Compliance for Email

```typescript
// Ensure GDPR compliance

// 1. Double opt-in for marketing
export async function subscribeToMarketing(email: string) {
  // Send confirmation email first
  // Only enable marketing after confirmation
}

// 2. Easy unsubscribe
// Add unsubscribe link to all emails
const unsubscribeUrl = `${APP_URL}/unsubscribe?token=${generateUnsubscribeToken(userId)}`

// 3. Record consent
await supabase.from('consent_logs').insert({
  user_id: userId,
  consent_type: 'marketing_email',
  consented: true,
  ip_address: req.ip,
  user_agent: req.headers['user-agent'],
})

// 4. Honor unsubscribe requests immediately
// Update preferences and stop all marketing emails
```

---

## Files Created/Modified

- `src/lib/email.ts` - Email client configuration
- `supabase/migrations/xxx_email_tables.sql` - Email schema
- `emails/welcome.tsx` - Welcome email template
- `emails/password-reset.tsx` - Password reset template
- `emails/task-notification.tsx` - Task notification template
- `src/services/email.ts` - Email service layer
- `src/app/api/email/queue/process/route.ts` - Queue processing
- `src/app/api/webhooks/resend/route.ts` - Resend webhooks
- `src/hooks/use-email-preferences.ts` - Preference hooks
- `src/components/features/settings/email-preferences.tsx` - Preferences UI

---

## Next Phase

→ [Phase 13: Notifications](./phase-13-notifications.md)

---

*Phase 12 enables professional email communication with your users.*
