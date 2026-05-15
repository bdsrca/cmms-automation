# Code Examples

These snippets are public-safe examples of the automation behavior described in the README. They
are intentionally shortened and sanitized.

## Snippet 1: Preset-Based Rule Draft Starts Disabled

### What it does

Creates a rule draft from a known preset. The returned rule includes tenant context, trigger
fields, default severity, and a disabled state.

### Code

```ts
type AutomationPreset = {
  key: string;
  metric: string;
  entityType: "inventory_item" | "work_order" | "equipment";
  operator: ">" | ">=" | "<" | "<=" | "=";
  defaultThreshold: number;
  defaultSeverity: "low" | "medium" | "high";
};

export function createDraftRule(input: {
  tenantId: string;
  preset: AutomationPreset;
  name: string;
}) {
  return {
    tenantId: input.tenantId,
    name: input.name,
    presetKey: input.preset.key,
    metric: input.preset.metric,
    entityType: input.preset.entityType,
    operator: input.preset.operator,
    threshold: input.preset.defaultThreshold,
    severity: input.preset.defaultSeverity,
    enabled: false,
    createWorkOrder: false,
  };
}
```

### Behavior

The rule can be reviewed or dry-run before activation. It does not create alerts or work-order
actions until an admin enables it.

## Snippet 2: Dry Run Uses Runtime Matching Without Side Effects

### What it does

Evaluates a sample event against a rule and returns preview fields for the UI. The function uses
condition matching but does not write alerts, send emails, or open work orders.

### Code

```ts
export function dryRunAutomationRule(input: {
  rule: AutomationRule;
  event: AutomationEvent;
}) {
  const match = evaluateCondition({
    value: input.event.metrics[input.rule.metric],
    operator: input.rule.operator,
    threshold: input.rule.threshold,
  });

  return {
    matched: match,
    wouldCreateAlert: match,
    wouldCreateWorkOrder: match && input.rule.createWorkOrder,
    wouldSendEmail: match && input.rule.sendEmail,
    matchedRuleIds: match ? [input.rule.id] : [],
    reason: match ? "condition_matched" : "condition_not_matched",
  };
}
```

### Behavior

The preview result tells the admin whether the rule matched and what actions would run after
activation.

## Snippet 3: Idempotent Alert Creation

### What it does

Creates an alert only when there is not already an open alert for the same tenant, rule, entity,
and event key.

### Code

```ts
export async function createAutomationAlert(input: {
  tenantId: string;
  ruleId: string;
  entityId: string;
  eventKey: string;
  severity: string;
}) {
  const existing = await db.alert.findFirst({
    where: {
      tenantId: input.tenantId,
      ruleId: input.ruleId,
      entityId: input.entityId,
      eventKey: input.eventKey,
      status: "open",
    },
  });

  if (existing) {
    return { alert: existing, created: false };
  }

  const alert = await db.alert.create({
    data: {
      tenantId: input.tenantId,
      ruleId: input.ruleId,
      entityId: input.entityId,
      eventKey: input.eventKey,
      severity: input.severity,
      status: "open",
    },
  });

  return { alert, created: true };
}
```

### Behavior

The caller receives the alert and a `created` flag, so retries can reuse an existing alert
instead of creating duplicate operational noise.

## Snippet 4: Andon Threshold Classification

### What it does

Classifies a work-order signal as `normal`, `yellow`, or `red` from waiting-parts age and
tenant-configured priority keywords.

### Code

```ts
export function classifyAndonState(input: {
  waitingPartsHours: number;
  priority: string;
  settings: {
    yellowWaitingPartsHours: number;
    redPriorityKeywords: string[];
  };
}) {
  const normalizedPriority = input.priority.toLowerCase();
  const isRed = input.settings.redPriorityKeywords.some((keyword) =>
    normalizedPriority.includes(keyword.toLowerCase())
  );

  if (isRed) return "red";

  if (input.waitingPartsHours >= input.settings.yellowWaitingPartsHours) {
    return "yellow";
  }

  return "normal";
}
```

### Behavior

Tenant settings change Andon behavior without code edits. Priority text is normalized before
keyword matching.

## Snippet 5: Notification Delivery Plan Avoids Invalid Recipients

### What it does

Builds a delivery plan from notification settings and recipient input. Invalid recipients are
filtered before any send operation is considered.

### Code

```ts
export function buildNotificationPlan(input: {
  enabled: boolean;
  recipients: string[];
  eventType: string;
}) {
  const validRecipients = input.recipients.filter(isValidEmail);

  if (!input.enabled) {
    return { send: false, reason: "notifications_disabled", recipients: [] };
  }

  if (validRecipients.length === 0) {
    return { send: false, reason: "no_valid_recipients", recipients: [] };
  }

  return {
    send: true,
    reason: "ready",
    eventType: input.eventType,
    recipients: validRecipients,
  };
}
```

### Behavior

The returned plan explains whether delivery should proceed and why a notification was skipped.
Delivery remains separate from validation.
