# ✅ Setup Checklist

Use this checklist to configure the bot safely.

---

## 1. Telegram Bot

- [ ] Create a Telegram bot using BotFather.
- [ ] Save the bot token locally only.
- [ ] Add the token to local `.env`.
- [ ] Do not commit real bot token.

---

## 2. PostgreSQL

- [ ] Create PostgreSQL database.
- [ ] Run `sql/001_schema.sql`.
- [ ] Load demo cards from `sql/002_demo_data.sql` only in an isolated demo database.
- [ ] Before enabling any schedule, verify the active recipient list and active cards. For demo runs, use only intended test users and the demo card dataset.

---

## 3. n8n Workflow

- [ ] Import the inactive [workflow scaffold](../n8n/workflow-placeholder.json) locally; it lists nodes but has no connections.
- [ ] Configure Telegram credentials locally.
- [ ] Configure PostgreSQL credentials locally.
- [ ] Connect the subscription and daily delivery branches, then test them manually against the isolated demo database and intended test recipients before activating the daily schedule.
- [ ] Verify the workflow timezone before enabling the schedule.
- [ ] Confirm only one active schedule trigger can send the daily batch.
- [ ] Confirm the schedule can be disabled without deleting workflow configuration.
- [ ] Test with demo user.

---

## 4. Tarot Assets

- [ ] Add public demo image URLs or local card assets.
- [ ] Make sure image rights allow public usage.
- [ ] Do not include copyrighted card images unless allowed.
- [ ] Verify a text-only fallback is used when an image asset is unavailable.
- [ ] Check the [demo image map](../bot/tarot-cards-demo.json) for distinct card names and non-empty image filenames. The [database schema](../sql/001_schema.sql) assigns card IDs; neither source contains card meaning text, so verify non-empty localized meanings separately when the caption-generation workflow is connected.
- [ ] Confirm every active demo card references an available image or the documented fallback.
- [ ] Confirm card titles, meanings, and fallback text use the same configured locale.
- [ ] Verify random selection excludes inactive or incomplete card records.
- [ ] Review the demo card dataset for accidental real-user notes or copied private content before portfolio use.

---

## 5. Delivery Test

- [ ] User starts bot.
- [ ] User becomes active.
- [ ] Schedule trigger runs.
- [ ] Random card is selected.
- [ ] Telegram photo + caption is sent.
- [ ] Verify generated captions stay within Telegram's supported caption length.
- [ ] Verify card titles and meanings render correctly with the configured Telegram parse mode.
- [ ] Delivery history is saved.
- [ ] Retry behavior is verified for a temporary Telegram delivery failure.
- [ ] Confirm delivery retries have a finite attempt limit and visible final status.
- [ ] Re-running the same scheduled batch does not send a duplicate card to the same user.
- [ ] Confirm each scheduled batch uses a stable identifier for duplicate protection.
- [ ] Include the stable batch identifier in non-sensitive completion logs for troubleshooting.
- [ ] Confirm a delivery is marked `sent` only after Telegram accepts the message. Pending or failed attempt records may exist before acceptance; they must not be reported as successful sends.
- [ ] Confirm concurrent workers cannot send two cards to the same user for one batch.
- [ ] Confirm the stored `delivery_date` matches the intended workflow-local calendar date and that `created_at` is interpreted as the record creation timestamp, not proof of Telegram acceptance. The demo schema uses `DATE DEFAULT CURRENT_DATE` and `TIMESTAMPTZ DEFAULT now()` respectively; check the database session timezone when displaying timestamps and testing a batch around midnight.
- [ ] Confirm one user's delivery failure does not stop delivery attempts for other active users.
- [ ] Inactive users are excluded from scheduled delivery.
- [ ] Confirm paused subscribers remain excluded after a workflow restart.
- [ ] Recheck user activity immediately before sending so recently disabled users are skipped.
- [ ] An empty active-user list completes without an error or outbound message.
- [ ] Verify delivery audit records contain card and status references but no private message text.
- [ ] Confirm delivery history is queried in deterministic timestamp order during audits.
- [ ] Record total batch duration so unusually slow deliveries are visible during testing.
- [ ] Confirm delivery status moves forward only and a completed send cannot return to pending.
- [ ] Verify the same delivery key cannot create more than one successful audit record.
- [ ] Verify Telegram rate-limit responses pause the batch and resume without duplicate sends.
- [ ] Confirm pending delivery backlog is visible before starting the next scheduled batch.
- [ ] Confirm missing localized text falls back to the documented default locale.
- [ ] Verify an image download timeout uses the documented text-only fallback without blocking the batch.
- [ ] Record sent, skipped, retried, and failed counts in a non-sensitive batch completion summary.
- [ ] Track time from scheduled batch start to Telegram acceptance so abnormal delivery latency is visible.
- [ ] Reconcile the completion summary totals with persisted delivery records after each test batch.
- [ ] Compare the selected recipient count with the expected active-user count before starting a large batch.
- [ ] Confirm retries preserve the original recipient order used for the batch audit.
- [ ] Reconcile the selected recipient count against mutually exclusive terminal outcomes (sent, skipped, failed) after the batch completes. Track retries separately because a retried recipient can later be sent or failed; do not add retry attempts to the recipient total.
- [ ] Record the batch completion timestamp in the configured timezone for later audit comparison.
- [ ] Define how long non-sensitive batch audit summaries are retained.
- [ ] Confirm a new scheduled batch cannot start while the previous batch still holds its delivery lock.
- [ ] Confirm the scheduler and database clocks do not differ enough to misclassify a batch as stale.
- [ ] Confirm a stale batch lock can be recovered safely without resending already successful deliveries.
- [ ] Confirm retries reuse the same persisted recipient/local-date/card delivery identity and provider idempotency key.
- [ ] Confirm the demo subscriber count matches the documented test scenario before capturing screenshots.
- [ ] Confirm batch summaries expose aggregate counts only, never subscriber IDs or chat IDs.
- [ ] Confirm the active demo-card count matches the documented test dataset before a portfolio run.
- [ ] Confirm demo screenshots show only synthetic subscriber and delivery data.
- [ ] Verify the same demo seed produces a reproducible card-selection test when deterministic behavior is required.
- [ ] Confirm a demo batch can be rerun after clearing test state without leaving stale delivery locks.
- [ ] Reset demo delivery history before a new portfolio capture so batch counts start from a known baseline.
- [ ] Confirm the first batch after a demo reset starts with no pending, retried, or failed delivery records.
- [ ] Confirm the demo batch baseline includes zero successful deliveries before capturing a fresh end-to-end walkthrough.
- [ ] Save the aggregate demo batch summary with the walkthrough notes so screenshots can be checked against the recorded totals.
- [ ] Confirm the saved demo batch summary and persisted delivery totals still match after reopening the walkthrough notes.
- [ ] Confirm the next demo run starts from a zeroed aggregate delivery baseline after cleanup.

---

## 6. Before Publishing Publicly

- [ ] Search for tokens.
- [ ] Search for real `chat_id` values.
- [ ] Search for real `user_id` values.
- [ ] Search for webhook URLs.
- [ ] Search for `.env` files.
- [ ] Inspect screenshots manually.