# Configuration Notes

This document summarizes the main configuration choices used by the automation layer.

## Presets

Rule creation starts from operational presets such as low stock, work-order status, equipment
down, or scheduled report delivery.

Presets keep the setup path predictable. They prefill the metric, entity type, operator,
default threshold, severity, and action defaults so admins are not building event logic from a
blank form.

## Disabled-First Rules

New rules can be saved disabled.

This keeps a draft rule from sending notifications, creating alerts, or planning work-order
actions before an admin has reviewed it.

## Dry-Run Preview

Dry-run preview evaluates a sample event through the same condition-matching path used at
runtime.

The output is a preview object with fields such as `matched`, `wouldCreateAlert`,
`wouldCreateWorkOrder`, `wouldSendEmail`, `matchedRuleIds`, and `reason`. No alert, email,
report, or work-order action is created during dry run.

## Separate Outputs

Alert creation, optional work-order action planning, email notification, and report delivery are
treated as separate outputs.

A rule can create an alert without sending an email. A report can have schedule and recipient
settings without being tied to a single alert. This keeps each operational outcome easier to
enable, test, pause, or troubleshoot.

## Metadata-Oriented Runtime Logs

Runtime logs should store metadata and outcomes: rule ID, tenant scope, event type, match
result, delivery status, skipped reason, and error state.

They should not store raw private payloads such as work-order descriptions, customer names,
emails, production URLs, or private operational notes.
