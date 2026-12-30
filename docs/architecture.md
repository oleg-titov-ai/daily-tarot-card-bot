# 🧩 Architecture

Daily Tarot Card Bot's reference architecture is built around subscription and scheduled delivery. The [n8n workflow notes](../n8n/workflow-notes.md) describe the public demo node sequence and reflection prompt; the diagram below is the intended delivery flow, not a completed end-to-end verification.

---

## Main Flow

```text
Schedule Trigger
        ↓
Select Active Users
        ↓
Pick Random Tarot Card
        ↓
Load Card Image + Meaning
        ↓
Send Telegram Photo + Caption
        ↓
Save Delivery History
```

---

## Components

### Schedule Trigger

The intended schedule runs every morning at a configured time. The inactive [workflow placeholder](../n8n/workflow-placeholder.json) specifies hour 8 but no explicit workflow timezone. Verify the effective timezone before enabling a connected scheduler.

Illustrative target schedule (not the checked-in trigger setting):

```text
09:00 Europe/Amsterdam
```

---

### Active Users

The bot sends cards only to users marked as active.

The intended subscription flow activates a user after an explicit subscription action. The disconnected placeholder's `Upsert Demo Subscriber` node inserts a fixed synthetic chat ID with `ON CONFLICT (chat_id) DO NOTHING`; it does not bind the incoming Telegram identity or reactivate an existing inactive subscriber. Before connecting it, define subscribe, unsubscribe and explicit re-subscribe behavior and verify that an inactive synthetic subscriber stays excluded until reactivated intentionally.

---

### Tarot Card Dataset

Cards can be stored in:

- PostgreSQL table;
- JSON file;
- local assets folder;
- external image URL source.

Public demo data should contain only example cards and public image URLs.

---

### Random Card Selection

The intended workflow chooses one random card per user per day; the same card may appear again on another day. The checked-in `Random Tarot Card` node currently picks from four hard-coded card names and returns only a `card` field. It does not query the active-card table, preserve recipient context, or persist the selection. Those behaviors require implementation and demo verification before scheduling.

---

### Telegram Delivery

The bot sends:

- card image;
- card name;
- short meaning;
- reflection / advice for the day;
- entertainment disclaimer.

---

### Delivery History

The [demo schema](../sql/001_schema.sql) defines `tarot_daily_deliveries` with a unique `(subscriber_id, delivery_date)` key. This prevents duplicate history rows for a non-null subscriber on a date, but does not by itself prevent duplicate Telegram sends. The schema allows `subscriber_id` to be null and defaults `status` to `sent`; a stored row alone is not evidence that a known recipient received a message. Require a valid subscriber and an explicit delivery outcome in the future connected workflow. Before deployment, coordinate delivery attempts around the same local-date key and verify the retry behavior in an isolated demo.

The foreign keys also have different retention behavior: deleting a subscriber removes that subscriber's delivery history, while deleting a card retains delivery rows and sets `card_id` to `NULL`. Define the intended retention and reporting behavior before enabling deletion workflows; verify it only using synthetic subscribers and cards.
