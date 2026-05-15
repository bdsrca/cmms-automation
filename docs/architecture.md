# Architecture

This showcase models CMMS automation as a tenant-aware workflow layer between operational
events and user-facing actions.

## Main Components

### Automation UI

The UI gives admins a safe configuration surface for presets, thresholds, severity, priority,
work-order action toggles, dry-run testing, and disabled-first rule creation.

The important product decision is that automation starts from visible configuration instead of
hidden scripts.

### Settings API

The API boundary should validate tenant context, user role, rule shape, recipient settings, and
schedule inputs before writing configuration or planning runtime actions.

This keeps presentation logic separate from business logic and makes the workflow easier to
test.

### Rule Service

The rule service normalizes presets into tenant-scoped rule records. A rule can define metric,
entity type, operator, threshold, severity, priority, alert behavior, and optional work-order
action behavior.

Rules should be created disabled by default so admins can dry-run and review before enabling.

### Evaluation Engine

The evaluation engine compares incoming events against enabled tenant rules. It returns a
structured action plan rather than directly mutating every downstream system.

This separation helps avoid accidental side effects and makes dry-run preview possible.

### Notification and Report Services

Notifications and scheduled reports are configured independently from rule matching. This
allows the system to distinguish between an event that deserves an alert and an event that
should also create an email or scheduled report delivery.

### Runtime Status and Logs

Runtime status should capture metadata such as rule ID, event type, outcome, delivery attempt,
and error state. Public-safe documentation should avoid raw private operational payloads.

## Boundaries

- Tenant boundaries apply before rule lookup.
- Role boundaries apply before settings changes.
- Dry-run evaluation should not write alerts or send emails.
- Notification recipients should be validated and easy to pause.
- Logs should support debugging without becoming a second copy of private CMMS data.
