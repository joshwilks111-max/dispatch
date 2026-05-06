# Notification provider expansion

> **For agentic workers:** Use `superpowers:dispatching-parallel-agents` — these tasks share zero files.

## Goal

Add three new notification delivery providers (SMS via Twilio, push via FCM, in-app toast queue) to the existing notification dispatcher. Each provider plugs into the existing `NotificationProvider` interface and is fully independent of the others.

## Architecture

- Each provider is a self-contained module under `src/notifications/providers/`.
- Providers register themselves via the existing `providerRegistry` (no central edit required — registry uses dynamic discovery).
- Tests colocate with each provider.
- No shared state, no shared config files (each provider reads its own env namespace).

## Tech Stack

- Node 22, TypeScript 5.6
- Twilio SDK `twilio@^5.3.0`
- Firebase Admin SDK `firebase-admin@^13.0.0`
- Existing in-house toast bus at `src/notifications/bus.ts` (read-only — Task 3 only consumes it)

## Tasks

### Task 1: Implement Twilio SMS provider

**Files:**
- `src/notifications/providers/twilio-sms.ts` (create)
- `src/notifications/providers/twilio-sms.test.ts` (create)

**Steps:**

- [ ] Create `TwilioSmsProvider` implementing the existing `NotificationProvider` interface.
- [ ] Read `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM` from env.
- [ ] Implement `send(notification)` to dispatch SMS via the Twilio SDK.
- [ ] Self-register with `providerRegistry` on import.

```typescript
export class TwilioSmsProvider implements NotificationProvider {
  readonly id = 'twilio-sms';
  async send(n: Notification): Promise<DeliveryResult> { /* ... */ }
}
```

**Verification:**
```bash
bun test src/notifications/providers/twilio-sms.test.ts
```

### Task 2: Implement FCM push provider

**Files:**
- `src/notifications/providers/fcm-push.ts` (create)
- `src/notifications/providers/fcm-push.test.ts` (create)

**Steps:**

- [ ] Create `FcmPushProvider` implementing `NotificationProvider`.
- [ ] Initialize firebase-admin SDK on module load using `FCM_SERVICE_ACCOUNT_JSON` env.
- [ ] Implement `send(notification)` to push via FCM.
- [ ] Self-register with `providerRegistry`.

**Verification:**
```bash
bun test src/notifications/providers/fcm-push.test.ts
```

### Task 3: Implement in-app toast provider

**Files:**
- `src/notifications/providers/in-app-toast.ts` (create)
- `src/notifications/providers/in-app-toast.test.ts` (create)

**Steps:**

- [ ] Create `InAppToastProvider` implementing `NotificationProvider`.
- [ ] On `send()`, publish to the existing toast bus at `src/notifications/bus.ts` (consume only — do not modify the bus).
- [ ] Self-register with `providerRegistry`.

**Verification:**
```bash
bun test src/notifications/providers/in-app-toast.test.ts
```
