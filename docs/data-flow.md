# Data Flow

The automation flow has two modes: setup and runtime.

## Setup Flow

1. Admin opens the automation settings page.
2. Admin selects a preset.
3. UI fills metric, entity type, operator, threshold, severity, and priority.
4. Admin dry-runs a sample event.
5. Evaluator returns a preview result.
6. Admin saves the rule disabled.
7. Admin enables the rule after review.

## Runtime Flow

1. Operational event enters with tenant context.
2. System loads enabled rules for that tenant.
3. Evaluator validates event shape and applies trigger matching.
4. Matching rule creates an action plan.
5. Action plan may create an alert, queue email, schedule report delivery, or prepare a
   work-order action.
6. Runtime status and metadata logs are updated.

## Mermaid Source

See [../diagrams/data-flow.mmd](../diagrams/data-flow.mmd).
