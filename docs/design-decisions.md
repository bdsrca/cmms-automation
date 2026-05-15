# Design Decisions

## Presets Instead of Blank Rules

**Decision:** Start rule creation from operational presets such as low stock, work-order status,
or equipment down.

**Why:** Presets encode known CMMS event patterns and reduce configuration errors.

**Risk reduced:** Admins are less likely to create rules with mismatched metrics, entity types,
or action defaults.

## Disabled-First Rule Creation

**Decision:** New rules can be saved disabled.

**Why:** Automation should be reviewable before it affects operational workflows.

**Risk reduced:** A draft or test rule cannot accidentally send emails or create work-order
actions immediately after saving.

## Dry-Run Preview

**Decision:** The evaluator supports preview mode.

**Why:** Admins need to understand what a rule would do before enabling it.

**Risk reduced:** Preview mode catches bad thresholds, wrong operators, missing recipients, and
unexpected event shape before runtime.

## Separate Alerting From Notification Delivery

**Decision:** Alert records, work-order actions, email notifications, and reports are modeled as
separate outputs.

**Why:** A rule match does not always mean every downstream action should run.

**Risk reduced:** The system can create a visible alert without sending email noise or opening a
work order unless explicitly configured.

## Metadata-Oriented Logging

**Decision:** Runtime logs should record metadata and outcomes rather than raw private payloads.

**Why:** Operators need troubleshooting information, but public-safe and privacy-conscious
systems should avoid duplicating sensitive operational text.

**Risk reduced:** Logs remain useful without becoming an uncontrolled copy of private CMMS data.
