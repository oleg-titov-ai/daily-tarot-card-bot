# Useful SQL Queries

Useful queries for local testing against the isolated demo schema and [`002_demo_data.sql`](002_demo_data.sql) fixtures. Do not publish live subscriber identifiers or message histories.

---

## Active Subscribers

```sql
SELECT
    id,
    chat_id,
    username,
    first_name,
    is_active,
    created_at
FROM tarot_subscribers
WHERE is_active = TRUE
ORDER BY created_at DESC;
```

---

## Random Active Card

```sql
SELECT
    id,
    name_ru,
    image_file,
    image_url,
    suit
FROM tarot_cards
WHERE is_active = TRUE
ORDER BY random()
LIMIT 1;
```

---

## Today's Deliveries

The left joins preserve existing delivery rows when related data is absent. In the demo schema, deleting a card sets its delivery-history `card_id` to null, so the displayed card name can be blank; deleting a subscriber instead cascades to associated history rows. A missing row is therefore not evidence that a delivery never occurred. The delivery row ID breaks ties when several rows share the same creation timestamp, giving a stable review order within the same result set.

```sql
SELECT
    d.delivery_date,
    s.username,
    s.first_name,
    c.name_ru AS card,
    d.status,
    d.created_at
FROM tarot_daily_deliveries d
LEFT JOIN tarot_subscribers s ON s.id = d.subscriber_id
LEFT JOIN tarot_cards c ON c.id = d.card_id
WHERE d.delivery_date = CURRENT_DATE
ORDER BY d.created_at DESC, d.id DESC;
```

---

## Delivery Status Summary

For an isolated demo, inspect counts without exposing subscriber identifiers, captions, or raw error messages. These are stored row counts, not proof that Telegram accepted the messages. The demo schema uses a text `status` column with default `sent` and no constraint limiting status values. Review unexpected status groups explicitly rather than counting them as successful deliveries. `CURRENT_DATE` uses the database session timezone.

```sql
SELECT status, COUNT(*) AS delivery_rows
FROM tarot_daily_deliveries
WHERE delivery_date = CURRENT_DATE
GROUP BY status
ORDER BY status;
```

---

## Save Demo Delivery

This creates a synthetic history row only; it does not send a Telegram message. The unique subscriber/date key makes repeated inserts for the same demo subscriber and database date a no-op. The query also inserts zero rows if that subscriber is missing or inactive, or if no active card exists. Check the inserted row count and existing demo history before treating a successful SQL statement as a newly recorded delivery. `CURRENT_DATE` follows the database session timezone; compare it with the intended workflow timezone before testing a daily schedule.

```sql
INSERT INTO tarot_daily_deliveries (
    subscriber_id,
    card_id,
    delivery_date,
    caption,
    status
)
SELECT
    s.id,
    c.id,
    CURRENT_DATE,
    'Demo tarot card caption',
    'sent'
FROM tarot_subscribers s
CROSS JOIN tarot_cards c
WHERE s.chat_id = 'DEMO_CHAT_ID'
  AND s.is_active = TRUE
  AND c.is_active = TRUE
ORDER BY random()
LIMIT 1
ON CONFLICT (subscriber_id, delivery_date) DO NOTHING;
```

---

## Disable Subscriber

Run this only for the synthetic demo subscriber. It changes the active flag but does not erase existing delivery history. Rerunning the [demo seed](002_demo_data.sql) explicitly sets the synthetic subscriber back to active and also reactivates the listed cards; it does not clear delivery rows. To test unsubscribe behavior, inspect the active list after the update without reloading the seed, and keep any pre-existing delivery history distinct from new test sends.

```sql
UPDATE tarot_subscribers
SET
    is_active = FALSE,
    updated_at = now()
WHERE chat_id = 'DEMO_CHAT_ID';
```
