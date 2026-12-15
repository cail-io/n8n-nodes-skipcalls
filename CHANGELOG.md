# Changelog

## 0.2.2

- SkipCalls Trigger: Follow-up Task Created is back in the event list, marked deprecated, so workflows saved with it keep a valid value. It never fires and new subscriptions are refused; use Job Created instead.
- The npm package no longer includes the TypeScript build cache.

## 0.2.1

- SkipCalls Trigger: the agent filter moved into Additional Options, per n8n community node guidelines. Workflows saved with 0.2.0 keep their agent filter.

## 0.2.0

- SkipCalls Trigger: new Job Created, Job Status Changed, Estimate Ready and Estimate Sent events. Follow-up Task Created is removed: SkipCalls no longer creates follow-up tasks (jobs in Needs you replaced them), so it never fired.

## 0.1.0

- SkipCalls node: schedule AI outbound calls, get outbound and incoming calls, list and reply to SMS conversations, list agents and phone numbers. Usable as an AI Agent tool.
- SkipCalls Trigger: instant webhooks for calls, texts, bookings and follow-up tasks, optionally filtered by agent.
