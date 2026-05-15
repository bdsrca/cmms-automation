# Tenant-Aware CMMS Automation Rules and Operational Notifications

This project is a public-safe technical showcase of a CMMS automation layer designed for
enterprise maintenance operations.

The goal is not to present a simple rules demo. The goal is to show how a CMMS can turn
operational events - low stock, waiting parts, equipment downtime, work-order lifecycle changes,
notification triggers, and scheduled reporting windows - into controlled alerts,
admin-reviewed automation outcomes, email notifications, Andon signals, and scheduled report
delivery.

No private product branding, customer data, production URLs, credentials, tenant IDs, private
emails, or real operational records are included.

![Tenant-aware CMMS automation architecture](assets/automation-hero.png)

## Project Snapshot

- **Project type:** Technical portfolio case study
- **Domain:** CMMS, maintenance operations, event automation, multi-tenant SaaS
- **Primary users:** Maintenance admins, planners, supervisors, technicians, operations leads
- **Core idea:** Convert operational events into tenant-scoped rules, alerts, notification
  settings, Andon thresholds, work-order actions, and scheduled report delivery.

Core capabilities:

- Tenant-aware automation rule setup
- Preset-driven rule creation
- Disabled-first rollout for safer activation
- Dry-run testing before rules affect users
- Event trigger evaluation for inventory, work orders, equipment, and reports
- Optional alert creation and optional work-order action planning
- Andon threshold tuning for yellow and red operational signals
- Email notification settings with recipient validation
- Auto-report scheduling with delivery health
- Public-safe observability without exposing raw private operational payloads

## Why This Matters

Maintenance teams repeatedly respond to conditions such as low stock, aging work orders,
equipment-down status, delayed parts, closed work orders, weekly report cycles, and supervisor
notifications.

Without automation, teams rely on manual review, tribal knowledge, inbox monitoring, and delayed
follow-up. That creates operational lag and makes it harder to understand why a response did or
did not happen.

Automation in a CMMS cannot be hidden or careless. It must be:

- Tenant-scoped
- Role-aware
- Testable
- Easy to disable
- Observable
- Idempotent
- Safe from notification spam
- Clear about why an alert or report was produced

This showcase treats automation as an enterprise workflow layer. Rules are configured through
admin-reviewed settings, tested with dry-run previews, and executed through controlled action
planning.

## What I Built

I built a public-safe case study around four connected automation surfaces.

### Automation Rules

Preset-based event rules for operational alerts and optional work-order actions.

Admins can start from a known pattern such as `Inventory: Low stock`, review the metric and
threshold, dry-run a sample event, and save the rule disabled before activation.

### Andon Rules

Tenant-level threshold tuning for yellow and red operational states.

The Andon surface keeps operational escalation simple: a waiting-parts yellow threshold, red
priority keywords, notification controls, snooze behavior, and runtime status.

### Notifications

Email delivery settings for work-order, inventory, and equipment events.

The notification design emphasizes safety: master enablement, per-event toggles, recipient
validation, delivery health, and clear skipped-send reasons.

### Auto Reports

Scheduled report delivery with recipients, schedule windows, enablement controls, test send, and
delivery health.

The design keeps reporting configuration visible instead of hiding scheduled delivery behavior
inside a background task.

The design keeps admin control in the foreground. Rules can start disabled, be dry-run against
sample payloads, and expose preview results before they affect real users.

## High-Level Architecture

![Automation control pipeline](assets/automation-pipeline.png)

The architecture is organized into five layers:

- **Operational events:** inventory, work orders, equipment, PM, and report schedules
- **Rule configuration:** presets, thresholds, severity, priority, recipients, schedule windows
- **Evaluation services:** validation, trigger matching, dry-run preview, Andon classification
- **Action layer:** alerts, optional work-order actions, email notifications, report delivery
- **Guardrails:** tenant isolation, role access, disabled-first rollout, idempotency, sanitized
  logs

This separation keeps event detection, rule evaluation, action planning, delivery, and
observability easier to test independently.

## End-to-End Workflow

An admin selects a preset such as `Inventory: Low stock`.

The UI fills metric, entity type, operator, threshold, severity, and priority. The admin can
adjust the settings before saving.

The admin dry-runs the rule against a sample event. The system returns a preview:

- `wouldCreateAlert`
- `wouldCreateWorkOrder`
- `wouldSendEmail`
- `matchedRuleIds`
- `reason`

![Dry-run rule evaluation before activation](assets/dry-run-preview.png)

The admin saves the rule disabled first. After review, the admin enables the rule.

Incoming operational events are evaluated through tenant and rule filters. Matching events
create alerts, optional work-order actions, or email/report delivery depending on configuration.

## Data Flow

```mermaid
flowchart LR
    A[Operational Event] --> B[Tenant Context]
    B --> C[Rule Lookup]
    C --> D[Validation and Trigger Match]
    D --> E{Dry Run?}
    E -->|Yes| F[Preview Result]
    E -->|No| G[Action Planner]
    G --> H[Alert Record]
    G --> I[Optional Work Order Action]
    G --> J[Email Notification]
    G --> K[Report Delivery]
    H --> L[Runtime Status and Logs]
    I --> L
    J --> L
    K --> L
```

The setup loop and runtime loop share the same evaluation model:

- In dry-run mode, the system returns preview fields and avoids side effects.
- In runtime mode, the system creates a controlled action plan and records metadata.

![Automation guardrails and rollout boundaries](assets/automation-guardrails.png)

## Technical Highlights

- **Tenant-aware boundaries:** Rules, thresholds, notification settings, and report schedules
  are scoped to a tenant before evaluation.
- **Role-aware configuration:** Rule changes should be limited to users with permission to
  manage automation settings.
- **Preset-driven setup:** Admins start from known CMMS patterns instead of hand-building
  brittle event logic.
- **Disabled-first rollout:** New rules can be saved disabled, then activated after dry-run
  review.
- **Dry-run previews:** Sample events can be evaluated before the system creates alerts, sends
  emails, or opens work-order actions.
- **Idempotent alert planning:** Duplicate event delivery should not create duplicate open
  alerts for the same rule and entity.
- **Notification safety:** Recipient validation, enable switches, snooze controls, and
  per-event toggles reduce email noise.
- **Auto-report scheduling:** Report delivery separates schedule windows, recipients,
  enablement, test send, and delivery health.
- **Public-safe observability:** Runtime logs should capture metadata, statuses, IDs, and error
  reasons without storing raw private operational payloads.

## Engineering Constraints

This feature was designed around constraints that matter in enterprise CMMS software:

- Automation must be easy to preview before it changes operational behavior.
- Tenant and role boundaries must apply before rule lookup and evaluation.
- Notification settings must reduce accidental email spam.
- Runtime status must explain whether a rule matched, skipped, failed, or produced an action.
- Delivery systems need clear skipped reasons for invalid recipients, disabled settings, and
  snoozed notifications.
- Public documentation must avoid real emails, tenant IDs, work-order records, production URLs,
  credentials, and private event payloads.

## Screenshots

### Automation Rule Builder

![Automation rule builder mockup](screenshots/automation-rule-builder.png)

What it demonstrates:

- **Product workflow:** Admins configure presets, triggers, actions, safety controls, dry-run
  preview, and runtime status in one reviewable flow.
- **Engineering decision:** Rule setup is disabled-first and dry-run capable before activation.
- **Technical capability:** The UI surfaces tenant-aware configuration, duplicate-safe planning,
  and preview-only results.

### Automation Architecture

![Tenant-aware CMMS automation architecture](assets/automation-hero.png)

What it demonstrates:

- **Product workflow:** Operational events become alerts, notifications, optional work-order
  actions, Andon status, and report delivery.
- **Engineering decision:** Presets, rule builder, dry run, tenant filters, and idempotency sit
  between raw events and outcomes.
- **Technical capability:** Tenant isolation, role access, recipient validation, and sanitized
  logs are treated as part of the automation system.

### Dry-Run Evaluation

![Dry-run evaluation preview](assets/dry-run-preview.png)

What it demonstrates:

- **Product workflow:** Admins can test automation with sample event payloads before activation.
- **Engineering decision:** Dry-run mode returns preview fields without creating alerts, emails,
  or work orders.
- **Technical capability:** Matching logic is reusable across preview and runtime execution.

### Guardrails and Rollout Boundaries

![Automation guardrails and rollout boundaries](assets/automation-guardrails.png)

What it demonstrates:

- **Product workflow:** Automation can be reviewed, enabled, snoozed, or blocked through visible
  operational controls.
- **Engineering decision:** Tenant isolation, role filters, disabled-first rollout, recipient
  validation, and metadata-only logs reduce operational risk.
- **Technical capability:** Runtime observability explains status, outcomes, and skipped reasons
  without exposing raw private data.

## Selected Code Walkthrough

The selected snippets are in
[code-samples/selected-snippets.md](code-samples/selected-snippets.md). They use sanitized,
representative TypeScript examples to explain implementation patterns:

- Preset-based rule drafts that start disabled
- Dry-run evaluation before actions are written
- Idempotent alert creation
- Andon threshold classification
- Notification recipient validation and safe delivery planning

## What This Project Demonstrates

This project demonstrates practical engineering ability across several layers:

- CMMS domain modeling
- Multi-tenant SaaS architecture
- Event-driven rule evaluation
- Admin-safe automation rollout
- Dry-run and preview workflows
- Operational alert design
- Andon threshold management
- Notification safety and recipient validation
- Auto-report scheduling and delivery health
- Idempotency and duplicate-safe action planning
- Public-safe observability and documentation

## Why This Is Different from a Basic Rules Demo

A basic rules demo checks a condition and runs an action. This project models the surrounding
enterprise behavior that makes automation safe to use in a CMMS.

It starts from operational presets, keeps configuration tenant-scoped, supports disabled-first
rollout, exposes dry-run previews, separates alert creation from notification delivery, adds
Andon threshold tuning, and makes report schedules visible to admins.

That difference matters because CMMS automation can affect real operational workflows. A rule
must be understandable, testable, reversible, observable, and safe from duplicate or noisy
outputs.

## Future Improvements

- Add approval workflow for high-impact automation rules.
- Add version history for rule changes and threshold updates.
- Add duplicate-suppression windows for noisy event streams.
- Add richer audit logs for enable, disable, snooze, dry-run, and test-send actions.
- Add queue-backed delivery retries for email and report jobs.
- Add typed event schemas for inventory, work orders, equipment, and PM workflows.
- Add golden-event regression tests for each preset.
- Add building-level or department-level rule scope controls.
- Add rule explanations that show which condition matched and why an action was skipped.

## Repository Structure

```text
.
|- README.md
|- docs/
|  |- architecture.md
|  |- implementation.md
|  |- design-decisions.md
|  |- data-flow.md
|  `- future-improvements.md
|- diagrams/
|  |- architecture.mmd
|  |- data-flow.mmd
|  `- sequence-flow.mmd
|- assets/
|  |- automation-hero.png
|  |- automation-pipeline.png
|  |- dry-run-preview.png
|  |- automation-guardrails.png
|  |- automation-hero.svg
|  |- automation-pipeline.svg
|  |- automation-data-flow.svg
|  |- automation-boundary.svg
|  `- README.md
|- screenshots/
|  |- automation-rule-builder.png
|  `- README.md
|- code-samples/
|  |- README.md
|  `- selected-snippets.md
|- CHANGELOG.md
|- LICENSE
`- .gitignore
```

## Security and Privacy Notes

This repository is public-safe by design.

- Private product branding is not used.
- No customer names, tenant IDs, production URLs, credentials, private emails, or real work
  records are included in the written documentation.
- Screenshots and generated visuals use sanitized or conceptual examples.
- Screenshot guidance requires masking emails, workspace names, timestamps, IDs, and
  operational records before any future real product screenshot is published.
- Code snippets use sanitized representative examples and avoid private implementation details.
- Logging is described as metadata-oriented and should avoid raw operational payloads.

## Summary

This showcase presents CMMS automation as a controlled operational workflow layer. It explains
how admins can configure, preview, and operate event-driven rules for alerts, Andon status,
notifications, and scheduled reports while respecting tenant boundaries, notification safety,
idempotency, and public-safe observability.

## License

MIT. See [LICENSE](LICENSE).
