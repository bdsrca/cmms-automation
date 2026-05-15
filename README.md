# Tenant-Aware CMMS Automation Rules and Operational Notifications

This repository is a public-safe technical showcase of an automation feature for an enterprise
maintenance management system.

The goal is not to present a generic rules demo. The goal is to show how a CMMS can turn
operational events such as low stock, waiting parts, equipment downtime, work-order lifecycle
changes, and scheduled report windows into controlled alerts, email notifications, and
admin-reviewed automation outcomes.

No private product branding, customer data, production URLs, credentials, tenant IDs, or real
operational records are included.

![Tenant-aware CMMS automation architecture][automation-hero]

## Project Snapshot

**Project type:** Technical portfolio case study  
**Domain:** CMMS, maintenance operations, multi-tenant SaaS, event automation  
**Primary users:** Maintenance admins, planners, supervisors, technicians, and operations leads  
**Core idea:** Convert operational events into tenant-scoped rules, alerts, work-order actions,
notification settings, Andon thresholds, and scheduled report delivery.

Core capabilities:

- Tenant-aware automation rule setup
- Preset-driven rule creation with draft and disabled states
- Dry-run testing before a rule is enabled
- Event trigger evaluation for inventory and operational events
- Optional alert creation and work-order action configuration
- Andon threshold tuning for yellow and red operational signals
- Email notification settings for work orders, inventory, and equipment
- Auto-report scheduling with recipient and delivery controls
- Public-safe observability without exposing raw private operational data

## Why This Matters

Maintenance teams often respond to repeated conditions: a part drops below minimum stock, a work
order reaches a critical status, equipment changes to down, or a weekly report needs to reach a
supervisor. Without automation, teams rely on manual checks, tribal knowledge, and delayed
follow-up.

Automation in a CMMS has to be careful. A rule should be tenant-scoped, reviewable, testable,
and easy to disable. Notifications should not spam users. Reports should have clear schedules
and recipient controls. Alerts should explain why they fired.

This showcase treats automation as an enterprise workflow layer rather than a hidden script. The
feature gives admins controlled setup, safe defaults, previewable outcomes, and visible
operational status.

## What I Built

I built a public-safe showcase around four connected automation surfaces:

- **Automation Rules:** Preset-based event rules for alerting and optional work-order creation.
- **Andon Rules:** Minimal tenant-level threshold tuning for yellow and red operational states.
- **Notifications:** Email delivery settings for work orders, inventory, and equipment events.
- **Auto Reports:** Scheduled report delivery controls with recipients, schedule windows, and
  optional AI-ready summaries.

The design emphasizes admin control. Rules can start disabled, be dry-run against sample
payloads, and expose preview results before they affect real users.

## High-Level Architecture

![Automation pipeline from events to alerts and notifications][automation-pipeline]

The architecture is split into five layers:

- **Operational events:** inventory, work orders, equipment, PM, and report schedules.
- **Rule configuration:** presets, thresholds, severity, priority, recipients, and schedule
  windows.
- **Evaluation services:** validation, trigger matching, Andon classification, and dry-run
  preview.
- **Action layer:** alerts, optional work orders, emails, report delivery, and runtime status.
- **Guardrails:** tenant isolation, role access, disabled-by-default rollout, idempotency, and
  sanitized logs.

## End-to-End Workflow

An admin starts from a preset such as `Inventory: Low stock`. The UI fills the metric, entity
type, operator, threshold, severity, and priority. The admin can dry-run the rule against a
sample event, review the preview, and save the rule in a disabled state.

When the rule is enabled, incoming events are evaluated through tenant and rule filters. Matching
events can create alerts, optionally open work-order actions, or trigger email delivery depending
on the rule configuration.

Andon and notification settings follow the same principle: expose small, reviewable controls
that let admins tune operational behavior without editing code.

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
    J --> L
    K --> L
```

![Automation evaluation and action data flow][automation-data-flow]

This creates two feedback loops:

- The setup loop helps admins create and test automation safely.
- The runtime loop turns events into traceable alerts, notifications, and report outcomes.

## Technical Highlights

- **Tenant-aware boundaries:** Rules, thresholds, notification settings, and report schedules are
  scoped to a tenant so one workspace cannot affect another.
- **Preset-driven setup:** Admins start from known operational patterns instead of building
  brittle rules from scratch.
- **Disabled-first rollout:** New rules can be saved disabled, then enabled after a dry run.
- **Dry-run preview:** Sample events can be evaluated before the system creates alerts or sends
  emails.
- **Andon threshold tuning:** Red and yellow operational states can be tuned with small,
  inspectable settings.
- **Notification safety:** Recipient validation, master enable switches, snooze windows, and
  per-event toggles reduce accidental email noise.
- **Report scheduling:** Auto reports separate schedule windows, recipients, enablement, and
  delivery health.
- **Privacy-conscious logging:** Runtime status should track metadata, outcomes, and error
  states without storing private operational payloads in public logs.

## Engineering Constraints

This feature was designed around CMMS constraints that matter in production-oriented systems:

- Automation should be easy to test before it changes operational behavior.
- Tenant and role boundaries should apply before a rule is evaluated.
- Notifications should be explicit, validated, and easy to pause.
- Rules should be observable enough to explain why an alert or report was produced.
- Disabled states, snooze states, and delivery health should be visible to admins.
- Public documentation should avoid real emails, tenant IDs, production URLs, and private work
  records.

![Automation security and rollout boundaries][automation-boundary]

## Example Use Cases

- A storeroom lead creates a low-stock rule that raises an alert when inventory quantity drops
  below minimum.
- A supervisor tunes waiting-parts Andon thresholds so aging work orders become visible sooner.
- An admin enables work-order created and closed email notifications for a shared distribution
  list.
- A reliability lead configures equipment-down notifications for an operations group.
- A planner schedules weekly work-order update reports with recipient validation and delivery
  health checks.
- An operations manager dry-runs a rule before enabling it for a tenant.

## Screenshots

Screenshots used for this showcase should be sanitized before publishing. The current repository
uses diagrams and screenshot guidance because raw screenshots may contain demo emails,
timestamps, workspace labels, or other identifiers that should be reviewed before public use.

Recommended screenshots:

- **Automation Rule Builder:** Shows preset selection, metric, operator, threshold, severity,
  work-order action toggle, dry run, and disabled rule creation.
- **Andon Rules:** Shows yellow threshold, red priority keyword tuning, notification recipients,
  snooze controls, and runtime status.
- **Notifications:** Shows master email enablement, per-event toggles, recipient validation, and
  delivery health.
- **Auto Reports:** Shows schedule windows, per-report recipients, enablement, test send, and
  delivery status.

See [screenshots/README.md](screenshots/README.md) for the public-safety checklist.

## Selected Code Walkthrough

The selected snippets are in
[code-samples/selected-snippets.md](code-samples/selected-snippets.md). They use sanitized,
representative TypeScript examples to explain the implementation patterns behind the showcase:

- Preset-based rule drafts that start disabled
- Dry-run evaluation before actions are written
- Idempotent alert creation
- Andon threshold classification
- Notification recipient validation and safe delivery planning

## What This Project Demonstrates

This project demonstrates practical engineering ability across several layers:

- CMMS workflow modeling
- Multi-tenant SaaS architecture
- Event-driven automation design
- Admin-safe rule configuration
- Dry-run and preview workflows
- Notification and report delivery controls
- Operational observability
- Privacy-conscious documentation
- Public-safe technical storytelling

## Why This Is Different from a Basic Rules Demo

A basic rules demo usually checks a condition and runs an action. This feature does more.

It starts from operational presets, keeps rules tenant-scoped, supports disabled-first rollout,
offers dry-run previews, separates alerting from notification delivery, exposes Andon threshold
tuning, and makes report schedules visible to admins.

That difference matters because CMMS automation affects real operational workflows. A rule must
be understandable, testable, reversible, and observable.

## Future Improvements

- Add approval workflow for high-impact automation rules.
- Add version history for rule changes and threshold updates.
- Add duplicate-suppression windows for noisy event streams.
- Add richer audit logs for enable, disable, snooze, and test-send actions.
- Add queue-backed delivery retries for email and report jobs.
- Add rule templates for PM, compliance, and equipment reliability workflows.
- Add golden-event test cases to validate rule behavior over time.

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
|  |- automation-hero.svg
|  |- automation-pipeline.svg
|  |- automation-data-flow.svg
|  |- automation-boundary.svg
|  `- README.md
|- screenshots/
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
  records are included.
- Screenshot guidance requires masking demo emails, workspace names, timestamps, IDs, and any
  operational records before publication.
- Code snippets use sanitized representative examples and avoid private implementation details.
- Logging is described as metadata-oriented and should avoid raw operational payloads.

## Summary

This showcase presents CMMS automation as a controlled operational workflow layer. It explains
how admins can configure, preview, and operate event-driven rules for alerts, Andon status,
notifications, and scheduled reports while respecting tenant boundaries and public-safety
constraints.

## License

MIT. See [LICENSE](LICENSE).

[automation-hero]: assets/automation-hero.svg
[automation-pipeline]: assets/automation-pipeline.svg
[automation-data-flow]: assets/automation-data-flow.svg
[automation-boundary]: assets/automation-boundary.svg
