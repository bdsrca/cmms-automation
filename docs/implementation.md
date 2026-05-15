# Implementation Notes

This repository is a documentation-first public showcase. The implementation examples are
sanitized and representative of the automation patterns shown in the screenshots and diagrams.

## Rule Setup

Automation setup starts from presets. A preset provides a metric, entity type, operator,
default threshold, severity, and action defaults. Admins can adjust the values before saving.

New rules should start disabled. This reduces rollout risk because a saved rule does not
immediately create alerts, emails, or work-order actions.

## Dry Run

Dry-run evaluation accepts a sample event and returns a preview result. It should use the same
matching logic as runtime evaluation but skip writes and external delivery.

This lets admins answer two questions before enabling a rule:

- Would this event match the rule?
- What actions would the system plan?

## Andon Settings

Andon rules are intentionally small. A tenant can tune a yellow waiting-parts threshold and red
priority keywords. The system should keep runtime status visible so admins can understand
whether notifications are enabled, snoozed, scoped, or skipped.

## Notifications

Notification settings include a master switch, per-event toggles, recipient fields, and
delivery health. The UI should validate recipient lists and allow teams to use shared
distribution lists instead of personal emails.

## Auto Reports

Auto reports separate report enablement, schedule timing, recipients, and test sends. This
makes scheduled delivery reviewable without hiding it inside a background job.

## Observability

Logs and status fields should focus on metadata:

- tenant scope
- rule ID
- event type
- matched or skipped outcome
- delivery attempt state
- error code or reason

They should not store raw private work-order descriptions, SOP text, customer names, or
production URLs.
