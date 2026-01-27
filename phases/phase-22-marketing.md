# Phase 22: Marketing Site

**Landing Pages, SEO, and Conversion Optimization**

---

## Overview

Build a compelling marketing site that converts visitors into users. Focus on clear value proposition, social proof, and frictionless signup.

---

## Prerequisites

- [ ] Phase 21 (Documentation) completed
- [ ] Value proposition defined
- [ ] Pricing finalized
- [ ] Brand assets ready

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 7, Section 7.1

**Key Principles:**
- "Your landing page is your first impression"
- "Benefits over features"
- "Social proof builds trust"
- "Every element should drive action"

---

## Step-by-Step Execution

### Step 1: Landing Page Structure

```typescript
// src/app/(marketing)/page.tsx
import { Hero } from '@/components/marketing/hero'
import { Features } from '@/components/marketing/features'
import { HowItWorks } from '@/components/marketing/how-it-works'
import { Testimonials } from '@/components/marketing/testimonials'
import { Pricing } from '@/components/marketing/pricing'
import { FAQ } from '@/components/marketing/faq'
import { CTA } from '@/components/marketing/cta'

export default function HomePage() {
  return (
    <>
      <Hero />
      <Features />
      <HowItWorks />
      <Testimonials />
      <Pricing />
      <FAQ />
      <CTA />
    </>
  )
}
```

### Step 2: Hero Section

```typescript
// src/components/marketing/hero.tsx
import Link from 'next/link'
import { Button } from '@/components/ui/button'
import { ArrowRight, Play } from 'lucide-react'

export function Hero() {
  return (
    <section className="relative py-20 lg:py-32 overflow-hidden">
      {/* Background gradient */}
      <div className="absolute inset-0 bg-gradient-to-b from-primary/5 to-transparent" />

      <div className="container relative">
        <div className="max-w-3xl mx-auto text-center">
          {/* Badge */}
          <div className="inline-flex items-center px-3 py-1 rounded-full bg-primary/10 text-primary text-sm mb-6">
            <span className="mr-2">🎉</span>
            Now available in Germany
          </div>

          {/* Headline */}
          <h1 className="text-4xl md:text-5xl lg:text-6xl font-bold tracking-tight mb-6">
            Manage your team's work{' '}
            <span className="text-primary">effortlessly</span>
          </h1>

          {/* Subheadline */}
          <p className="text-xl text-muted-foreground mb-8 max-w-2xl mx-auto">
            Stop juggling spreadsheets and endless email threads.
            YourApp brings everything together in one beautiful workspace.
          </p>

          {/* CTAs */}
          <div className="flex flex-col sm:flex-row gap-4 justify-center">
            <Button size="lg" asChild>
              <Link href="/auth/signup">
                Start free trial
                <ArrowRight className="ml-2 h-4 w-4" />
              </Link>
            </Button>
            <Button size="lg" variant="outline" asChild>
              <Link href="/demo">
                <Play className="mr-2 h-4 w-4" />
                Watch demo
              </Link>
            </Button>
          </div>

          {/* Trust badges */}
          <div className="mt-12 flex items-center justify-center gap-8 text-muted-foreground">
            <div className="flex items-center gap-2">
              <span className="text-green-500">✓</span>
              <span className="text-sm">No credit card required</span>
            </div>
            <div className="flex items-center gap-2">
              <span className="text-green-500">✓</span>
              <span className="text-sm">14-day free trial</span>
            </div>
            <div className="flex items-center gap-2">
              <span className="text-green-500">✓</span>
              <span className="text-sm">Cancel anytime</span>
            </div>
          </div>
        </div>

        {/* Product screenshot */}
        <div className="mt-16 relative">
          <div className="absolute inset-0 bg-gradient-to-t from-background via-transparent to-transparent z-10" />
          <img
            src="/images/hero-screenshot.png"
            alt="YourApp dashboard"
            className="rounded-xl shadow-2xl border mx-auto"
          />
        </div>
      </div>
    </section>
  )
}
```

### Step 3: Features Section

```typescript
// src/components/marketing/features.tsx
import { CheckSquare, Users, Zap, Shield, BarChart, Globe } from 'lucide-react'

const features = [
  {
    icon: CheckSquare,
    title: 'Task Management',
    description: 'Create, assign, and track tasks with powerful filtering and sorting.',
  },
  {
    icon: Users,
    title: 'Team Collaboration',
    description: 'Work together seamlessly with real-time updates and mentions.',
  },
  {
    icon: Zap,
    title: 'Automations',
    description: 'Automate repetitive tasks and focus on what matters.',
  },
  {
    icon: Shield,
    title: 'Enterprise Security',
    description: 'SOC 2 compliant with SSO, audit logs, and role-based access.',
  },
  {
    icon: BarChart,
    title: 'Analytics',
    description: 'Track team productivity and identify bottlenecks.',
  },
  {
    icon: Globe,
    title: 'Integrations',
    description: 'Connect with 100+ tools you already use.',
  },
]

export function Features() {
  return (
    <section className="py-20 bg-muted/30">
      <div className="container">
        <div className="text-center mb-16">
          <h2 className="text-3xl font-bold mb-4">
            Everything you need to get work done
          </h2>
          <p className="text-muted-foreground max-w-2xl mx-auto">
            Powerful features designed for modern teams who want to move fast
            without sacrificing quality.
          </p>
        </div>

        <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          {features.map((feature) => (
            <div
              key={feature.title}
              className="p-6 bg-background rounded-xl border hover:shadow-lg transition-shadow"
            >
              <div className="w-12 h-12 rounded-lg bg-primary/10 flex items-center justify-center mb-4">
                <feature.icon className="h-6 w-6 text-primary" />
              </div>
              <h3 className="font-semibold mb-2">{feature.title}</h3>
              <p className="text-muted-foreground text-sm">{feature.description}</p>
            </div>
          ))}
        </div>
      </div>
    </section>
  )
}
```

### Step 4: Testimonials

```typescript
// src/components/marketing/testimonials.tsx
import Image from 'next/image'
import { Star } from 'lucide-react'

const testimonials = [
  {
    quote: "YourApp transformed how our team works. We've cut meeting time in half and everyone knows exactly what they're working on.",
    author: 'Sarah Chen',
    role: 'Engineering Manager',
    company: 'TechCorp',
    avatar: '/testimonials/sarah.jpg',
  },
  {
    quote: "The best project management tool we've used. Simple enough for everyone, powerful enough for complex workflows.",
    author: 'Michael Schmidt',
    role: 'Head of Operations',
    company: 'GermanStartup GmbH',
    avatar: '/testimonials/michael.jpg',
  },
  {
    quote: "Finally, a tool that our whole team actually uses. The onboarding was seamless and support is incredible.",
    author: 'Emily Watson',
    role: 'Product Lead',
    company: 'DesignStudio',
    avatar: '/testimonials/emily.jpg',
  },
]

export function Testimonials() {
  return (
    <section className="py-20">
      <div className="container">
        <div className="text-center mb-16">
          <h2 className="text-3xl font-bold mb-4">Loved by teams worldwide</h2>
          <p className="text-muted-foreground">
            Join thousands of teams already using YourApp
          </p>
        </div>

        <div className="grid md:grid-cols-3 gap-8">
          {testimonials.map((testimonial) => (
            <div
              key={testimonial.author}
              className="p-6 bg-muted/30 rounded-xl"
            >
              <div className="flex gap-1 mb-4">
                {[...Array(5)].map((_, i) => (
                  <Star key={i} className="h-4 w-4 fill-yellow-500 text-yellow-500" />
                ))}
              </div>
              <p className="mb-6 text-foreground">"{testimonial.quote}"</p>
              <div className="flex items-center gap-3">
                <div className="w-10 h-10 rounded-full bg-muted overflow-hidden">
                  <Image
                    src={testimonial.avatar}
                    alt={testimonial.author}
                    width={40}
                    height={40}
                  />
                </div>
                <div>
                  <p className="font-medium text-sm">{testimonial.author}</p>
                  <p className="text-xs text-muted-foreground">
                    {testimonial.role}, {testimonial.company}
                  </p>
                </div>
              </div>
            </div>
          ))}
        </div>

        {/* Social proof logos */}
        <div className="mt-16 text-center">
          <p className="text-sm text-muted-foreground mb-8">
            Trusted by teams at
          </p>
          <div className="flex justify-center items-center gap-12 opacity-60">
            {/* Add company logos */}
          </div>
        </div>
      </div>
    </section>
  )
}
```

### Step 5: SEO Configuration

```typescript
// src/app/(marketing)/layout.tsx
import type { Metadata } from 'next'
import { MarketingHeader } from '@/components/marketing/header'
import { MarketingFooter } from '@/components/marketing/footer'

export const metadata: Metadata = {
  title: {
    template: '%s | YourApp',
    default: 'YourApp - Team Collaboration Made Simple',
  },
  description: 'Manage your team\'s work effortlessly. Task management, collaboration, and productivity tools all in one beautiful workspace.',
  keywords: ['project management', 'task management', 'team collaboration', 'productivity'],
  authors: [{ name: 'YourApp' }],
  creator: 'YourApp',
  openGraph: {
    type: 'website',
    locale: 'en_US',
    url: 'https://yourapp.com',
    siteName: 'YourApp',
    title: 'YourApp - Team Collaboration Made Simple',
    description: 'Manage your team\'s work effortlessly.',
    images: [
      {
        url: '/og-image.png',
        width: 1200,
        height: 630,
        alt: 'YourApp',
      },
    ],
  },
  twitter: {
    card: 'summary_large_image',
    title: 'YourApp - Team Collaboration Made Simple',
    description: 'Manage your team\'s work effortlessly.',
    images: ['/og-image.png'],
    creator: '@yourapp',
  },
  robots: {
    index: true,
    follow: true,
  },
  alternates: {
    canonical: 'https://yourapp.com',
    languages: {
      'en-US': 'https://yourapp.com',
      'de-DE': 'https://yourapp.com/de',
    },
  },
}

export default function MarketingLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <>
      <MarketingHeader />
      <main>{children}</main>
      <MarketingFooter />
    </>
  )
}
```

```typescript
// src/app/sitemap.ts
import { MetadataRoute } from 'next'

export default function sitemap(): MetadataRoute.Sitemap {
  const baseUrl = 'https://yourapp.com'

  return [
    {
      url: baseUrl,
      lastModified: new Date(),
      changeFrequency: 'weekly',
      priority: 1,
    },
    {
      url: `${baseUrl}/features`,
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.8,
    },
    {
      url: `${baseUrl}/pricing`,
      lastModified: new Date(),
      changeFrequency: 'weekly',
      priority: 0.9,
    },
    {
      url: `${baseUrl}/about`,
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.5,
    },
    {
      url: `${baseUrl}/blog`,
      lastModified: new Date(),
      changeFrequency: 'daily',
      priority: 0.7,
    },
  ]
}
```

### Step 6: Legal Pages

```typescript
// src/app/(marketing)/privacy/page.tsx
export const metadata = {
  title: 'Privacy Policy',
}

export default function PrivacyPage() {
  return (
    <div className="container py-20 max-w-3xl">
      <h1 className="text-3xl font-bold mb-8">Privacy Policy</h1>

      <div className="prose prose-gray dark:prose-invert">
        <p>Last updated: {new Date().toLocaleDateString()}</p>

        <h2>1. Introduction</h2>
        <p>
          This Privacy Policy describes how YourApp ("we", "us", or "our")
          collects, uses, and shares information about you when you use our
          services.
        </p>

        <h2>2. Information We Collect</h2>
        <h3>Information You Provide</h3>
        <ul>
          <li>Account information (name, email, password)</li>
          <li>Profile information</li>
          <li>Content you create (tasks, comments, files)</li>
          <li>Payment information (processed by Stripe)</li>
        </ul>

        <h3>Information Collected Automatically</h3>
        <ul>
          <li>Usage data (pages visited, features used)</li>
          <li>Device information (browser, OS)</li>
          <li>IP address</li>
        </ul>

        <h2>3. How We Use Your Information</h2>
        <ul>
          <li>Provide and improve our services</li>
          <li>Process transactions</li>
          <li>Send notifications and updates</li>
          <li>Respond to support requests</li>
          <li>Analyze usage patterns</li>
        </ul>

        <h2>4. Data Retention</h2>
        <p>
          We retain your data for as long as your account is active or as
          needed to provide services. You can request deletion at any time.
        </p>

        <h2>5. Your Rights (GDPR)</h2>
        <p>If you're in the EU, you have the right to:</p>
        <ul>
          <li>Access your personal data</li>
          <li>Correct inaccurate data</li>
          <li>Request deletion of your data</li>
          <li>Export your data</li>
          <li>Object to processing</li>
        </ul>

        <h2>6. Contact Us</h2>
        <p>
          For privacy-related questions, contact us at privacy@yourapp.com.
        </p>
      </div>
    </div>
  )
}
```

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Landing page converting
- [ ] SEO basics configured
- [ ] Legal pages published
- [ ] Mobile responsive
- [ ] Core Web Vitals passing

### Conversion Checklist

| Element | Status |
|---------|--------|
| Clear value proposition | ⬜ |
| Compelling CTA | ⬜ |
| Social proof | ⬜ |
| Trust signals | ⬜ |
| Fast load time | ⬜ |

---

## Files Created/Modified

- `src/app/(marketing)/page.tsx` - Landing page
- `src/components/marketing/` - Marketing components
- `src/app/(marketing)/layout.tsx` - Marketing layout with SEO
- `src/app/sitemap.ts` - Sitemap
- `src/app/(marketing)/privacy/page.tsx` - Privacy policy

---

## Next Phase

→ [Phase 23: Launch Prep](./phase-23-launch-prep.md)

---

*Phase 22 creates the public face of your SaaS.*
