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

A user becomes active after starting the Telegram bot.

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

The [demo schema](../sql/001_schema.sql) defines `tarot_daily_deliveries` with a unique `(subscriber_id, delivery_date)` key. This prevents duplicate history rows for a subscriber on a date, but does not by itself prevent duplicate Telegram sends. Before deployment, coordinate delivery attempts around the same local-date key and verify the retry behavior in an isolated demo.
