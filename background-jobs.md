# Background Jobs: Inngest vs Trigger.dev

## Overview

Both Inngest and Trigger.dev excel for TypeScript-based background job processing, serverless functions, and event-driven architecture. Inngest prioritizes event-centric durable workflows while Trigger.dev emphasizes natural code DX for long-running tasks.

## Comparison Table

| Feature | Inngest | Trigger.dev |
|---------|---------|-------------|
| **Primary Focus** | Event-driven workflows | Long-running tasks |
| **Architecture** | Step-based functions | Code-native execution |
| **Serverless** | Native support | Seamless integration |
| **Self-hosted** | Yes | Yes |
| **Pricing Model** | Per-step | Per-job duration |
| **Best For** | Complex orchestration | Media processing, AI |

## Inngest Implementation

### Installation

```bash
npm install inngest
```

### Configuration

```typescript
// lib/inngest/client.ts
import { Inngest } from "inngest";

export const inngest = new Inngest({
  id: "my-app",
  schemas: new EventSchemas().fromRecord<{
    "user/created": { data: { userId: string; email: string } };
    "order/placed": { data: { orderId: string; items: string[] } };
    "email/send": { data: { to: string; template: string; vars: object } };
  }>(),
});
```

### Defining Functions

```typescript
// lib/inngest/functions.ts
import { inngest } from "./client";

// Simple event handler
export const handleUserCreated = inngest.createFunction(
  { id: "handle-user-created", name: "Handle User Created" },
  { event: "user/created" },
  async ({ event, step }) => {
    // Step 1: Send welcome email
    await step.run("send-welcome-email", async () => {
      await sendEmail({
        to: event.data.email,
        template: "welcome",
      });
    });

    // Step 2: Wait 24 hours
    await step.sleep("wait-24-hours", "24h");

    // Step 3: Send follow-up
    await step.run("send-follow-up", async () => {
      await sendEmail({
        to: event.data.email,
        template: "getting-started",
      });
    });

    return { success: true };
  }
);

// Complex workflow with branching
export const processOrder = inngest.createFunction(
  { id: "process-order", retries: 3 },
  { event: "order/placed" },
  async ({ event, step }) => {
    // Validate inventory
    const inventory = await step.run("check-inventory", async () => {
      return await checkInventory(event.data.items);
    });

    if (!inventory.available) {
      // Notify customer of backorder
      await step.run("notify-backorder", async () => {
        await notifyCustomer(event.data.orderId, "backorder");
      });

      // Wait for restock (up to 7 days)
      await step.sleepUntil("wait-for-restock", inventory.restockDate);
    }

    // Process payment
    const payment = await step.run("process-payment", async () => {
      return await processPayment(event.data.orderId);
    });

    // Ship order
    await step.run("ship-order", async () => {
      await shipOrder(event.data.orderId);
    });

    return { orderId: event.data.orderId, status: "shipped" };
  }
);
```

### API Route Integration (Next.js)

```typescript
// app/api/inngest/route.ts
import { serve } from "inngest/next";
import { inngest } from "@/lib/inngest/client";
import { handleUserCreated, processOrder } from "@/lib/inngest/functions";

export const { GET, POST, PUT } = serve({
  client: inngest,
  functions: [handleUserCreated, processOrder],
});
```

### Triggering Events

```typescript
// In your application code
import { inngest } from "@/lib/inngest/client";

// After user signup
await inngest.send({
  name: "user/created",
  data: { userId: user.id, email: user.email },
});

// After order placement
await inngest.send({
  name: "order/placed",
  data: { orderId: order.id, items: order.items },
});
```

## Trigger.dev Implementation

### Installation

```bash
npm install @trigger.dev/sdk @trigger.dev/nextjs
npx trigger.dev@latest init
```

### Configuration

```typescript
// trigger.config.ts
import { defineConfig } from "@trigger.dev/sdk/v3";

export default defineConfig({
  project: "my-project",
  runtime: "node",
  logLevel: "info",
  retries: {
    enabledInDev: true,
    default: {
      maxAttempts: 3,
      factor: 2,
      minTimeoutInMs: 1000,
      maxTimeoutInMs: 60000,
    },
  },
});
```

### Defining Tasks

```typescript
// trigger/tasks.ts
import { task, wait, retry } from "@trigger.dev/sdk/v3";

export const processVideo = task({
  id: "process-video",
  maxDuration: 3600, // 1 hour max
  run: async (payload: { videoId: string; format: string }) => {
    // Download video
    const video = await downloadVideo(payload.videoId);

    // Process with FFMPEG
    const processed = await transcodeVideo(video, payload.format);

    // Upload result
    const url = await uploadToStorage(processed);

    return { url, format: payload.format };
  },
});

export const sendBulkEmails = task({
  id: "send-bulk-emails",
  queue: {
    concurrencyLimit: 10, // Max 10 concurrent
  },
  run: async (payload: { emails: string[]; template: string }) => {
    const results = [];

    for (const email of payload.emails) {
      const result = await retry.onThrow(
        async () => {
          return await sendEmail({ to: email, template: payload.template });
        },
        { maxAttempts: 3 }
      );
      results.push(result);

      // Rate limit: wait between sends
      await wait.for({ seconds: 1 });
    }

    return { sent: results.length };
  },
});

// Scheduled task (cron)
export const dailyReport = task({
  id: "daily-report",
  run: async () => {
    const stats = await generateDailyStats();
    await sendReportEmail(stats);
    return { generated: new Date().toISOString() };
  },
});
```

### Triggering Tasks

```typescript
// In your application code
import { processVideo, sendBulkEmails } from "@/trigger/tasks";

// Trigger async task
const handle = await processVideo.trigger({
  videoId: "abc123",
  format: "mp4",
});

// Wait for result
const result = await handle.result();

// Trigger batch
await sendBulkEmails.trigger({
  emails: ["user1@example.com", "user2@example.com"],
  template: "newsletter",
});
```

### Scheduled Jobs

```typescript
// trigger/scheduled.ts
import { schedules } from "@trigger.dev/sdk/v3";
import { dailyReport } from "./tasks";

export const dailyReportSchedule = schedules.task({
  id: "daily-report-schedule",
  cron: "0 9 * * *", // 9 AM daily
  task: dailyReport,
});
```

## Use Case Recommendations

### Choose Inngest For:

- **Event-driven architectures**: Functions wake on specific events
- **Complex workflows**: Multi-step processes with branching logic
- **Durable execution**: State persists across function restarts
- **Scheduled delays**: `step.sleep()` for timed workflows
- **Fan-out patterns**: Process multiple events from single trigger

### Choose Trigger.dev For:

- **Long-running tasks**: Video processing, AI inference
- **Natural code style**: Write async/await without step abstractions
- **Batch processing**: Queue-based workloads with concurrency control
- **Media processing**: FFMPEG, image manipulation
- **Simpler debugging**: Familiar code patterns

## Comparison: Same Task

### Inngest Version

```typescript
const generateReport = inngest.createFunction(
  { id: "generate-report" },
  { event: "report/requested" },
  async ({ event, step }) => {
    const data = await step.run("fetch-data", () => fetchReportData());
    const pdf = await step.run("generate-pdf", () => createPDF(data));
    const url = await step.run("upload", () => uploadToS3(pdf));
    await step.run("notify", () => sendEmail(event.data.email, url));
    return { url };
  }
);
```

### Trigger.dev Version

```typescript
const generateReport = task({
  id: "generate-report",
  run: async (payload: { email: string }) => {
    const data = await fetchReportData();
    const pdf = await createPDF(data);
    const url = await uploadToS3(pdf);
    await sendEmail(payload.email, url);
    return { url };
  },
});
```

## Error Handling

### Inngest Retries

```typescript
inngest.createFunction(
  {
    id: "my-function",
    retries: 5,
    onFailure: async ({ error, event }) => {
      await notifyAdmin(`Function failed: ${error.message}`);
    },
  },
  { event: "my/event" },
  async ({ event, step }) => {
    // Per-step retry
    await step.run("risky-operation", async () => {
      return await riskyAPICall();
    });
  }
);
```

### Trigger.dev Retries

```typescript
task({
  id: "my-task",
  retry: {
    maxAttempts: 5,
    factor: 2,
    minTimeoutInMs: 1000,
  },
  run: async (payload) => {
    // Will retry on throw
    const result = await riskyAPICall();
    return result;
  },
});
```

## Resources

- [Inngest Documentation](https://www.inngest.com/docs)
- [Trigger.dev Documentation](https://trigger.dev/docs)
- [Inngest Next.js Guide](https://www.inngest.com/docs/frameworks/nextjs)
- [Trigger.dev Next.js Guide](https://trigger.dev/docs/frameworks/nextjs)
