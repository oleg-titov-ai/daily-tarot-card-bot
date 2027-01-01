# n8n Workflow Notes

This file describes a safe public version of the real workflow from the uploaded n8n export.

The original workflow included production-specific fields and credentials. Do not publish the original export as-is.

---

## Real Workflow Summary

The uploaded workflow contains two branches:

```text
Telegram Trigger
        ↓
Send subscribe message
        ↓
Upsert subscriber in PostgreSQL
```

```text
Schedule Trigger
        ↓
Select subscribers from PostgreSQL
        ↓
Pick random tarot card
        ↓
Generate short card description with LLM
        ↓
Build Rider-Waite image URL
        ↓
Send Telegram photo + caption
```

---

## Sensitive Fields Removed From Public Version

Remove before publishing:

- Telegram credential IDs;
- PostgreSQL credential IDs;
- OpenRouter / LLM credential IDs;
- webhook IDs;
- instance ID;
- version ID;
- production workflow ID;
- real table names if they expose private infrastructure.

---

## Public Demo Workflow Nodes

Recommended safe demo node names:

```text
Telegram Trigger
Send Subscribe Message
Upsert Demo Subscriber
Daily Schedule Trigger
Select Active Subscribers
Random Tarot Card
Generate Card Meaning
Prepare Telegram Photo Payload
Send Daily Card
```

In the intended subscription branch, persist and confirm the subscriber state before sending a success acknowledgement. The historical node order above places the message first, and the inactive [workflow placeholder](workflow-placeholder.json) has no connections; neither establishes that a welcome message corresponds to a stored active subscription. Test a failed synthetic database operation without sending a success message.

The inactive [workflow placeholder](workflow-placeholder.json) selects one of four hard-coded card names in `Random Tarot Card`, but `Prepare Telegram Photo Payload` returns a fixed Sun image, demo chat ID and generic caption independently of the selection. This is an illustrative payload, not a working card-to-image mapping. Before a connected demo, use the same selected card record for the localized title, image and caption; verify two distinct synthetic selections produce matching output without sending anything to a real subscriber.

The placeholder's `Select Active Subscribers` query returns chat IDs for active rows only. It does not carry the database subscriber ID, establish an ordering, or recheck activity before the send. For a connected workflow, preserve the recipient identity throughout selection, card generation and delivery persistence; verify the handoff with two distinct synthetic subscribers and ensure a newly paused recipient is skipped.

Before enabling a demo schedule, use the [delivery test checklist](../docs/setup-checklist.md#5-delivery-test) to verify duplicate protection and delivery history with synthetic subscribers. The [demo schema](../sql/001_schema.sql) has a unique `(subscriber_id, delivery_date)` pair, but `subscriber_id` is nullable and `status` defaults to `sent`. A connected implementation must require a valid subscriber, record the intended delivery date and explicitly persist the actual send outcome rather than rely on that default. The disconnected workflow scaffold does not implement delivery history persistence or guarantee idempotent retries.

---

## Prompt Used For Card Meaning

```text
You are a tarot-style reflection writer.
Card of the day: {{ card }}.

Write a short daily reflection in Russian.
Format:
- exactly 3 short paragraphs;
- emotional but not manipulative;
- no predictions treated as facts;
- no medical, legal, financial or psychological advice;
- include 2-3 emojis per paragraph.
```

---

## Rider-Waite Images

The workflow uses public Wikimedia Commons `Special:FilePath` links.

Example:

```text
https://commons.wikimedia.org/wiki/Special:FilePath/RWS_Tarot_19_Sun.jpg
```

---

## Safety Note

This bot should be presented as entertainment and self-reflection only.
