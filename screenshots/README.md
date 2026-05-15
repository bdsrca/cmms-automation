# Screenshots

This folder is reserved for sanitized screenshots.

The screenshots shared during planning show useful product surfaces, but they should be reviewed
before being committed to a public repository because they may include demo emails, timestamps,
workspace labels, or other identifiers.

## Recommended Screenshots To Add

1. `automation-rule-builder.jpg` - Preset selection, metric, threshold, severity, dry run, and
   disabled rule creation.
2. `andon-rules.jpg` - Waiting-parts threshold, red priority keywords, notification recipients,
   snooze controls, and runtime status.
3. `notifications.jpg` - Delivery health, master enable switch, event toggles, and recipient
   validation.
4. `auto-reports.jpg` - Schedule window, report recipients, delivery controls, and test-send
   behavior.

## What Each Screenshot Should Demonstrate

- **Automation Rule Builder:** Product workflow for safe rule creation and dry-run preview.
- **Andon Rules:** Engineering decision to keep operational thresholds tenant-scoped and
  inspectable.
- **Notifications:** Technical capability for recipient validation, delivery health, and
  noise-reduction toggles.
- **Auto Reports:** Separation of report schedule, recipient configuration, enablement, and
  delivery testing.

## Sanitization Checklist

- Replace personal emails with generic recipient labels such as `ops_recipient`.
- Replace workspace or tenant names with `tenant_demo`.
- Crop or mask timestamps if they are not needed.
- Remove user names, customer names, real IDs, production URLs, and private operational records.
- Avoid screenshots that show raw event payloads or real work-order descriptions.
