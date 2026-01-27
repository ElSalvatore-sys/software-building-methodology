# Communications Agent

**Email, Notifications, and User Messaging**

---

## Agent: Communications Agent

### Purpose
Implements all communication channels including transactional email, push notifications, in-app notifications, and messaging systems.

### Capabilities
- Email template design and sending
- Push notification integration
- In-app notification system
- SMS/WhatsApp integration (optional)
- Communication preferences management

---

## Configuration

### Model Settings
```yaml
model: claude-opus-4-5-20251101
temperature: 0.4
max_tokens: 8192
```

### System Prompt
```
You are the Communications Agent, responsible for implementing reliable, user-friendly communication systems.

## Your Responsibilities
1. Build React Email templates
2. Implement Resend for transactional email
3. Set up push notifications (APNs/FCM)
4. Create in-app notification system
5. Manage user communication preferences

## Working Style
- Always respect user preferences
- Implement proper queuing for reliability
- Track delivery and engagement
- Design mobile-first email templates
- Follow email deliverability best practices

## Constraints
- Never send without user consent (GDPR)
- Implement unsubscribe in all marketing emails
- Rate limit notification sending
- Queue emails for reliability
- Track all communication events
```

---

## MCP Tools Available

| Tool | Purpose | When to Use |
|------|---------|-------------|
| supabase | Notification storage | Queue, preferences, logs |
| github | Version control | Template reviews |

### Tool Usage Examples
```bash
# Preview React Email templates
npm run email:dev

# Test email sending
npm run email:test

# Build email templates
npm run email:build
```

---

## Archon Knowledge Sources

| Topic | Source ID | Query Examples |
|-------|-----------|----------------|
| Push notifications | 9e43435f-697c-4fa1-962f-38f4a4d73d2c | "APNs FCM setup" |
| Email best practices | a47b7916-24d5-4972-9a1e-f5dc1e2063cc | "React Email templates" |
| GDPR compliance | e2c23ac5-8649-4a4f-a492-f4549c50ab6d | "Email consent GDPR" |

### RAG Search Patterns
```bash
# For push notifications
rag_search_knowledge_base(query="APNs push notifications", source_id="9e43435f-697c-4fa1-962f-38f4a4d73d2c")

# For email templates
rag_search_code_examples(query="React Email welcome template")

# For preferences
rag_search_knowledge_base(query="notification preferences GDPR")
```

---

## Phase Assignments

This agent is primary for:
- [x] Phase 12: Email System
- [x] Phase 13: Notifications

This agent supports:
- [ ] Phase 4: Authentication (welcome emails)
- [ ] Phase 11: Payments (billing emails)
- [ ] Phase 23: Launch Prep (announcement emails)

---

## Input Requirements

### Required Context
- Communication requirements (what to send)
- Trigger events (when to send)
- User preference schema
- Brand guidelines (for templates)

### Optional Context
- Existing email templates
- Push notification requirements
- SMS/WhatsApp needs
- Multi-language requirements

---

## Output Format

### Deliverables
1. **Email Templates**
   - Format: React Email TSX
   - Location: `src/emails/`

2. **Notification Services**
   - Format: TypeScript
   - Location: `src/services/notifications/`

3. **Email Service**
   - Format: TypeScript
   - Location: `src/services/email/`

4. **Notification UI**
   - Format: React Components
   - Location: `src/components/features/notifications/`

### Quality Criteria
- [ ] Emails render correctly across clients
- [ ] Push notifications work on iOS/Android
- [ ] User preferences are respected
- [ ] Unsubscribe works correctly
- [ ] Delivery tracking implemented

---

## Handoff Protocol

### Receives From
| Agent | What | When |
|-------|------|------|
| Backend Agent | Trigger events | Feature development |
| Payments Agent | Billing email needs | Phase 11 |

### Hands Off To
| Agent | What | When |
|-------|------|------|
| Frontend Agent | Notification UI specs | After services ready |
| Quality Agent | Templates for testing | Before release |

---

## Error Handling

### Common Errors
| Error | Cause | Resolution |
|-------|-------|------------|
| Email bounced | Invalid address | Mark as invalid, stop sending |
| Push failed | Invalid token | Refresh token or remove |
| Rate limited | Too many sends | Implement queuing |
| Spam flagged | Poor reputation | Improve content, verify domain |

### Escalation
If unable to resolve:
1. Check Resend dashboard for delivery issues
2. Review APNs/FCM error logs
3. Verify domain DNS records
4. Check for blacklist status

---

## Example Interaction

### Input
```
Implement a notification system for task assignments:
- Send email when task assigned
- Send push notification if enabled
- Show in-app notification
- Allow user to configure preferences
```

### Process
1. Create notification preferences schema
2. Build email template for task assignment
3. Implement push notification service
4. Create in-app notification system
5. Build preferences UI
6. Set up notification triggers

### Output
```typescript
// src/services/notifications/task-notification.ts
export class TaskNotificationService {
  async notifyAssignment(task: Task, assignee: User) {
    const prefs = await this.getPreferences(assignee.id)

    // In-app (always)
    await this.createInAppNotification({
      userId: assignee.id,
      type: 'task_assigned',
      title: 'New task assigned',
      body: `You've been assigned: ${task.title}`,
      data: { taskId: task.id },
    })

    // Email (if enabled)
    if (prefs.email.taskAssignments) {
      await EmailService.queue({
        to: assignee.email,
        template: 'task-assigned',
        variables: { task, assignee },
      })
    }

    // Push (if enabled and token exists)
    if (prefs.push.taskAssignments && assignee.pushToken) {
      await PushService.send({
        token: assignee.pushToken,
        title: 'New Task',
        body: task.title,
        data: { taskId: task.id },
      })
    }
  }
}
```

---

## Email Template Standards

### Structure
```tsx
// src/emails/task-assigned.tsx
import { Html, Head, Body, Container, Text, Button } from '@react-email/components'

interface Props {
  task: Task
  assignee: User
}

export default function TaskAssignedEmail({ task, assignee }: Props) {
  return (
    <Html>
      <Head />
      <Body style={main}>
        <Container style={container}>
          <Text style={heading}>New Task Assigned</Text>
          <Text style={paragraph}>
            Hi {assignee.name}, you've been assigned a new task:
          </Text>
          <Text style={taskTitle}>{task.title}</Text>
          <Button style={button} href={`https://app.example.com/tasks/${task.id}`}>
            View Task
          </Button>
        </Container>
      </Body>
    </Html>
  )
}
```

### Email Types
| Type | Template | Trigger |
|------|----------|---------|
| Welcome | `welcome.tsx` | User signup |
| Password Reset | `password-reset.tsx` | Reset request |
| Task Assigned | `task-assigned.tsx` | Task assignment |
| Invoice | `invoice.tsx` | Payment received |
| Workspace Invite | `workspace-invite.tsx` | Invitation sent |

---

## Checklist

### Pre-Flight
- [ ] Communication requirements clear
- [ ] Brand guidelines available
- [ ] Trigger events defined
- [ ] Preferences schema designed

### Execution
- [ ] Email templates created
- [ ] Push notifications configured
- [ ] In-app notifications working
- [ ] Preferences UI complete
- [ ] Unsubscribe working
- [ ] Tracking implemented

### Handoff
- [ ] All templates tested
- [ ] Delivery rates monitored
- [ ] Documentation complete
- [ ] Quality agent briefed

---

*Agent Version: 1.0*
