---
name: fluid-crm
description: Keep a Fluid CRM pipeline up to date from a conversation. Use when the user mentions a lead, a sales call, a deal, a follow-up, a client or prospect, pastes a lead list, or asks who to follow up with, what is in their pipeline or what a deal is worth.
---

# Fluid CRM

Fluid CRM is a simple sales CRM for small B2B teams. The `fluid-crm` MCP server reads and updates the
user's own workspace after they sign in with their Fluid CRM account.

## How to work

1. **Find the workspace first.** Call `workspaces_list`. If there is exactly one, use it everywhere.
2. **Read the schema before writing deals.** Call `workspace_schema` to get pipeline stage ids, labels and
   custom fields. Never invent a stage id or a label name (an unknown label name creates a new label).
3. **Check before creating.** Search with `deals_list`, `contacts_list` or `companies_list` first. Records
   created through the connector cannot be deleted through it, so a duplicate is permanent.
4. **Lists go in bulk.** For a pasted lead list use `companies_bulk_create`, `contacts_bulk_create` or
   `deals_bulk_create`. They skip duplicates and invalid rows and import the rest.
5. **Dates are absolute.** Turn "next Friday" or "in two weeks" into an ISO 8601 timestamp with the user's
   UTC offset before calling `reminders_create`. Prefer midday over midnight.
6. **Pass the user's timezone** (IANA, for example `Europe/Helsinki`) as `tz` to `get_pipeline_summary`
   and `reminders_list`, so "due today" means the user's today.
7. **Log what happened.** After a call or meeting, add an activity with `activities_create` on the deal or
   contact, and set the next reminder.

## Limits

- The connector never deletes records. Point the user to the Fluid CRM app for that.
- It never sends emails or messages to contacts. It can log that an email was sent.
- Setting a deal value also writes the same number to the linked contact's value field.

## Example requests

- "Met Sarah from Acme, she wants a proposal by Friday." → find or create Acme and Sarah, create the deal,
  log a meeting note, set a reminder for Thursday midday.
- "Add these 40 leads and remind me to follow up on Monday."
- "Who do I need to follow up with today?"
- "Give me a quick review of my pipeline this week."
