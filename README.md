# 🔮 Daily Tarot Card Bot

Telegram bot template for sending a random daily tarot card every morning with an image, meaning, and short reflection.

> Repository status: the demo card dataset, SQL schema and an inactive, disconnected [n8n scaffold](n8n/workflow-placeholder.json) are provided. The features below describe the intended delivery workflow; scheduled sends and delivery-history handling are not verified end to end. Complete the [setup checklist](docs/setup-checklist.md) using test recipients before activating a schedule.

> This project is for entertainment and self-reflection purposes only. It does not provide professional, medical, legal, financial, or psychological advice.

## 🇬🇧 Short Description

**Daily Tarot Card Bot** is a simple Telegram automation project.

Every morning, the bot selects a random tarot card, sends the card image, explains the meaning, and gives the user a short reflection for the day.

The project is designed as a portfolio-ready automation template built with **Telegram Bot API, n8n, PostgreSQL, and scheduled workflows**.

---

## 🇷🇺 Краткое описание

**Daily Tarot Card Bot** — это простой Telegram-бот с ежедневной картой Таро.

Целевой сценарий: каждое утро бот выбирает случайную карту, отправляет изображение, краткое значение и небольшой текст для размышления. В текущем репозитории есть демо-данные и неактивная заготовка workflow; автоматическую рассылку необходимо настроить и проверить.

Проект подготовлен как портфолио-шаблон автоматизации на базе **Telegram Bot API, n8n, PostgreSQL и scheduled workflows**.

---

## 🖼️ Demo Screenshots

### Daily tarot card message

![Daily tarot card message](docs/screenshots/01-daily-card-message.png)

### n8n workflow overview

![n8n workflow overview](docs/screenshots/02-n8n-workflow.png)

### PostgreSQL subscribers table

![PostgreSQL subscribers table](docs/screenshots/03-postgresql-subscribers.png)

More details: [`docs/demo-screenshots.md`](docs/demo-screenshots.md)

---

## ✨ Features

- Daily scheduled tarot card delivery
- Random card selection
- Card image + caption
- Short meaning and reflection
- PostgreSQL user and delivery history
- Safe demo configuration
- No payments or paid subscriptions
- No personal predictions stored publicly

---

## 🧩 Architecture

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

More details: [`docs/architecture.md`](docs/architecture.md)

---

## 🛠️ Tech Stack

- Telegram Bot API
- n8n
- PostgreSQL
- Scheduled workflow
- JSON card dataset
- Image URLs / local assets

---

## 📁 Repository Structure

```text
daily-tarot-card-bot/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── docs/
│   ├── architecture.md
│   ├── setup-checklist.md
│   ├── security.md
│   ├── legal-disclaimer.md
│   ├── demo-screenshots.md
│   └── screenshots/
│       ├── 01-daily-card-message.png
│       ├── 02-n8n-workflow.png
│       └── 03-postgresql-subscribers.png
├── sql/
│   ├── 001_schema.sql
│   ├── 002_demo_data.sql
│   └── 003_queries.md
├── n8n/
│   ├── workflow-notes.md
│   └── workflow-placeholder.json
├── bot/
│   ├── telegram-message-examples.md
│   └── tarot-cards-demo.json
└── assets/
    └── README.md
```

---

## ⚙️ Setup Outline

1. Create a Telegram bot.
2. Create PostgreSQL database.
3. Run [`sql/001_schema.sql`](sql/001_schema.sql). Load [`sql/002_demo_data.sql`](sql/002_demo_data.sql) only in an isolated demo database; verify the active demo cards before testing delivery.
4. Import the n8n workflow locally.
5. Configure Telegram credentials locally.
6. Configure the schedule trigger.
7. Add active users.
8. Test daily card delivery.

---

## 🔐 Security Notes

Never commit:

- Telegram bot token
- real `chat_id` values
- real `user_id` values
- `.env` files with real values
- n8n credentials
- production webhook URLs
- private user messages

Use `.env.example` with placeholders only.

See: [`docs/security.md`](docs/security.md)

---

## ⚖️ Disclaimer

This bot is for entertainment and self-reflection only.

It does not provide professional, medical, legal, financial, psychological, or spiritual guarantees.

See: [`docs/legal-disclaimer.md`](docs/legal-disclaimer.md)

---

## 📌 Project Tagline

**English:**  
Telegram bot that sends a random daily tarot card with an image, meaning and short reflection.

**Russian:**  
Telegram-бот, который каждое утро отправляет случайную карту Таро с картинкой, значением и коротким советом дня.

## Maintenance checklist

These items describe planned checks rather than completed verification. Record the synthetic draw or delivery fixture, observed outcome, and tested commit when checking an item; mark checks not performed as untested.

Maintenance note: verify every active demo card has both a readable caption and a usable image fallback.

Maintenance note: confirm disabled subscribers are excluded immediately before each scheduled send.

Maintenance note: confirm demo image URLs remain reachable before portfolio demonstrations.

Maintenance note: verify the documented delivery time uses an explicit timezone to avoid daylight-saving drift.

Maintenance note: verify a retried scheduled run does not send a second daily card to users already marked delivered.

Maintenance note: confirm delivery history records failures separately from successful sends for easier retry checks.

Maintenance note: verify retry logic targets only failed deliveries and never resends previously successful ones.

Maintenance note: test schedule changes with a demo subscriber before applying a new delivery timezone to production.

Maintenance note: keep a text-only fallback ready so a broken card image does not block the daily message.

Maintenance note: confirm each demo card ID is unique and maps to exactly one caption and image reference.

Maintenance note: keep documented card dataset paths synchronized with the current demo asset layout.

Maintenance note: confirm demo subscriber screenshots use synthetic IDs and names only before portfolio publication.

Maintenance note: verify every referenced demo card asset exists before recording screenshots or publishing examples.

Maintenance note: confirm overlapping schedule triggers cannot deliver two cards to the same demo subscriber for one local calendar day.

Maintenance note: verify a timezone change does not shift the same subscriber into two sends within one local date.

Maintenance note: validate the demo card dataset parses cleanly and contains no duplicate normalized card names before publishing a new portfolio build.

Maintenance note: confirm a freshly reset demo delivery history starts at zero successful sends before the next scheduled portfolio test.

Maintenance note: verify the delivery store enforces at most one successful card record per subscriber and local calendar date.

Maintenance note: after a scheduled demo run, verify the reported success/failure totals exactly match the persisted delivery-history rows.

Maintenance note: verify a synthetic dry-run with an unavailable image fallback records a safe failure without creating a success-history row.

Maintenance note: reconcile an ambiguous provider result against the original delivery identity before any retry is attempted.

Maintenance note: persist the delivery identity before sending so a restart can reuse the same idempotency key instead of issuing a blind second delivery.

Maintenance note: match provider acknowledgement to the stored delivery identity and idempotency key; reconcile timeouts before retrying the same subscriber and local date.

Maintenance note: verify recovery and retries after ambiguous delivery results keep one success record and one user-visible card for each subscriber and local date; reconcile unresolved outcomes before retrying.

Maintenance note: verify recovery reuses the original provider delivery identity before retrying an ambiguous result.

Maintenance note: verify one provider acknowledgement produces one success record per subscriber and local date after recovery.

Maintenance note: verify an ambiguous provider acknowledgement is reconciled against subscriber and local-date identity before retry.

Maintenance note: verify a provider timeout is reconciled before retry so one subscriber/date receives only one visible card.

Maintenance note: verify a subscriber crossing a timezone date boundary receives exactly one card for each resolved local date.

Maintenance note: verify a permanent blocked-user response disables further delivery attempts without creating a retry loop.

Maintenance note: verify concurrent scheduler workers cannot create duplicate delivery intents for the same subscriber and local date.

Maintenance note: verify invalid or missing subscriber timezone data falls back deterministically without creating duplicate daily deliveries.

Maintenance note: document the local-time boundary used to decide whether today's card has already been delivered after a restart.

Maintenance note: document when delivery is recorded relative to Telegram acknowledgement so retries cannot duplicate a daily card.

Maintenance note: document how blocked users are removed from active delivery attempts while preserving non-sensitive delivery history.

Maintenance note: document the scheduler-lock strategy that prevents duplicate daily deliveries when multiple workers start.

Maintenance note: document delivery behavior across daylight-saving transitions and other local timezone offset changes.

Maintenance note: document aggregate reporting for partial delivery failures without exposing subscriber identifiers.

Maintenance note: verify a content-generation timeout never marks the daily card as delivered before a message is accepted.

Maintenance note: document content length and formatting validation performed before a generated daily card is sent.

- Document the deterministic fallback used when generated card content fails validation; use synthetic empty, oversized, and malformed responses to select a versioned local fallback for the original card and language, record the validation category, and avoid a second draw or unbounded provider retry.

- Document how scheduled delivery behaves when a user's timezone setting is missing or invalid.

- Document how retries preserve one-card-per-day semantics after an interrupted delivery attempt.

- Document how blocked-user responses are recorded without repeatedly retrying permanent delivery failures.

- Document the default delivery window and how missed sends are handled after scheduler downtime; use synthetic restarts inside and beyond the local window to define deliver, defer, or skip decisions, preserving the stable daily-draw key and at most one acknowledged delivery per subscriber date.

- Document how content-generation retries avoid sending different card interpretations for the same daily draw; use a synthetic provider timeout before and after a validated response to specify storage under the stable draw key, reuse of the first accepted interpretation, and suppression of alternate text after delivery is acknowledged.

- Document the procedure for resuming scheduled sends after maintenance without duplicating already delivered cards.

- Document how a user's delivery preference change is applied when a daily message is already queued; use synthetic time, language, and format changes before and after queueing to define which settings are revalidated at send time while preserving the original daily-draw identifier and one-delivery limit.

- Document delivery-metric scope using synthetic production-labelled, test, and manual-preview events; specify which enter success, failure, and attempt totals, and apply the same exclusions to rate denominators so previews cannot inflate reported delivery performance.

- Document how queued daily messages are cancelled when a user opts out before delivery.

- Document scheduler health for zero eligible recipients using a synthetic empty selection and a mocked selection failure; distinguish a completed no-op run from a failed lookup, recording no delivery successes in either case and never treating an unavailable recipient query as an empty audience.

- Document the stable daily-draw identifier used to preserve one interpretation across generation and delivery retries; define its synthetic subscriber alias, local draw date, and deck version components, creation point, immutability rules, and reuse across provider retries without exposing production identifiers.

- Document how scheduler clock corrections are handled without skipping or duplicating a user's daily delivery; simulate forward and backward jumps around a synthetic local delivery window, preserve the stable daily-draw key, and record the expected deliver, defer, or skip decision with at most one acknowledged send.

- Document retention and cleanup rules for daily-draw identifiers after their retry window has expired; use synthetic active, expired, and unresolved deliveries to define cleanup eligibility, preserving deduplication evidence until no permitted retry or reconciliation can resend the same draw.

- Document delayed-card handling across local midnight with synthetic queued and already-delivered draws; define expiry or deferred delivery explicitly, preserve the original draw-date key, and specify interaction with the new day's schedule without relabelling yesterday's card as today's draw.

- Document how delivery metrics use stable attempt identifiers so retries do not inflate failure counts; replay synthetic timeout, retry, late acknowledgement, and permanent failure events under one delivery identity to define attempt, delivery, success, and terminal-failure counters plus their denominator rules.

- Document the content-template version recorded with each daily draw for consistent retry behavior; use a synthetic queued draw followed by a template update to specify whether retries reuse saved rendered content or its pinned template version, and define an explicit unresolved outcome when neither is available instead of silently regenerating the message.

- Document how a language preference change is applied when today's card is generated but not yet delivered; use a synthetic pending draw to define translation selection or fallback, preserve its card identifier and local-date key, and verify a language edit does not create a second draw.

- Document the generation-provider version recorded with a daily card so later retries remain auditable; use a synthetic draw to define provider and model-version fields, record unavailable versions explicitly, and reuse saved content on delivery retry without storing credentials or claiming exact regeneration.

- Document how missed-delivery recovery respects a timezone change made after the original delivery window; use a synthetic missed job and an already-delivered local-date record to define skip or reschedule behavior in the new timezone without replaying a card already acknowledged.

- Document how scheduler-run identifiers correlate duplicate wake-ups in metrics without exposing subscriber information; use two synthetic wake-ups for one scheduled job to distinguish run identifiers from the stable delivery key, recording aggregate duplicate counts without subscriber identifiers as metric labels.

- Document the safe content fallback used when a card record is missing optional metadata at delivery time; use synthetic absent attribution or subtitle fields to define omission without fabricated values, while treating a missing card title or meaning as invalid required content rather than optional metadata.

- Document scheduled-date validation around daylight-saving transitions so each subscriber receives at most one daily card; use synthetic skipped and repeated local times in a named timezone to define gap handling, repeated-hour selection, and a stable local-date delivery key.

- Document accessible text-only delivery when a card image asset is missing or fails validation; use synthetic missing and invalid assets to specify a complete card title and meaning in the text fallback, preserve the selected card, and verify only one delivery is acknowledged.

- Document how an opt-out received during queued delivery cancels unsent daily-card messages; use a synthetic queued job paused before send to specify a final subscription check, cancellation status, and restart persistence without attempting to recall already delivered messages.

- Document deck-version migration so a content refresh does not repeat a subscriber's card for the same local date; use synthetic delivered and pending records across a deck upgrade to define version assignment, preserve delivery-day deduplication, and handle removed card identifiers explicitly.

- Document locale fallback behavior when a card translation is incomplete or unavailable at send time; use synthetic missing-title and missing-body cases to define a complete fallback language, preserve the selected card and delivery-day key, and avoid sending mixed-language fragments.

- Document quiet-hour handling when a subscriber's delivery window crosses local midnight; use a synthetic overnight interval to define inclusive and exclusive boundaries, next eligible local time, and whether a deferred card is skipped or delivered once after quiet hours end.

- Document bounded retry behavior after a subscriber blocks the bot so failed daily deliveries do not loop indefinitely; mock an explicit blocked-bot rejection separately from a transient timeout to specify terminal delivery status, retry limits, and reactivation only after a new subscriber interaction.

- Document how a pending scheduled delivery is re-evaluated when the subscriber changes timezone before it is sent; use a synthetic move across midnight to define the delivery-day key, next eligible time, and treatment of an already delivered card without sending twice.

- Document deduplication of Telegram update identifiers after a restart so commands are not processed twice; replay one synthetic update identifier before and after restart to specify persistence and retention behavior and verify the command handler records only one execution.

- Document validation of card image references during content updates so scheduled messages never contain broken media; check synthetic valid, missing, and wrong-type references before release, and specify that validation failure preserves the previously active card content.

- Document rollback steps for a card-content release when validation fails after scheduled delivery begins; use a synthetic active release with one invalid card to specify how remaining deliveries stop, the prior content version is restored, and already delivered cards are not resent.

- Document localization checks for escaped Markdown and message-length limits before new card text is released; use synthetic non-Latin text, emoji, and formatting punctuation just below, at, and above the configured limit to specify validation outcomes without silently truncating card meaning.

- Document fallback behavior when a cached Telegram media identifier is no longer valid at delivery time; mock an explicit invalid-media rejection and specify fallback selection separately from an ambiguous timeout so retries do not blindly duplicate a daily card.

- Document subscriber deduplication when importing or migrating scheduling data between environments; use synthetic duplicate subscriber keys with conflicting timezone or opt-out values to define conflict resolution, preserve opt-out, and verify only one active schedule remains.

- Document scheduler lease ownership so parallel workers cannot send the same subscriber's daily card twice; simulate two workers contending for one synthetic delivery and specify that only the lease owner may send while a former owner cannot act after lease expiry.

- Document subscription-consent timestamps without retaining unnecessary message content or profile details; use a synthetic opt-in event to specify timestamp format, consent source, and fields intentionally omitted from public diagnostics.

- Document validation of subscriber timezones against canonical IANA identifiers before scheduling deliveries; include valid, unknown, and missing timezone values in synthetic subscriber fixtures and state the expected validation or fallback outcome for each.

- Document deterministic card-selection seeds for test environments without exposing or reusing production subscriber identifiers; record the test seed and deck version, then verify repeated runs select the same card from the unchanged demo deck.

- Document delivery fallback when Telegram rejects scheduled media because the uploaded file exceeds current size limits; simulate the rejection with synthetic subscriber data and verify the text-only fallback preserves the original daily draw and records success only after acknowledgement.

- Document how an on-demand daily-card request is reconciled with a scheduled delivery for the same subscriber and local date; race two synthetic requests to verify both resolve to the same selected card, create one delivery-day record, and never send a second card after either path succeeds.

- Document how a queued daily-card delivery reacts when the subscriber changes language before send time; use synthetic pending and already-delivered cases to define final preference revalidation, preserve the selected card and local-date key, and prevent mixed-language content or duplicate delivery.

- Document immutable card-revision identifiers for delivery audits when text or artwork changes without a deck-version bump; use synthetic pre- and post-edit content to specify revision hashing, preserve the delivered revision record, and avoid storing subscriber data in the identifier.

- Document scheduler behavior when the host wall clock moves forward or backward during a delivery window; use synthetic clock jumps to preserve one stable subscriber-local date key, bound overdue processing, and prevent duplicate or prematurely skipped cards.

- Document which Telegram chat types may create subscriptions and request daily cards; use synthetic private, group, supergroup, and channel updates to define supported behavior, prevent accidental group subscriptions, and avoid exposing subscriber preferences in shared chats.

- Document handling of stale or replayed inline-button callbacks from earlier bot messages; use synthetic callback identifiers, message revisions, and subscriber states to specify safe acknowledgement, no duplicate draw or subscription change, and a current-action prompt where needed.

- Document operator-triggered resend behavior for a failed daily delivery; use synthetic current, expired, already-successful, and unsubscribed delivery records to require the original idempotency key, recheck consent, and prevent a manual action from creating a second draw.

- Document delivery-state handling when a subscriber blocks the bot before a scheduled card and later unblocks it; use synthetic forbidden, restored, and still-unavailable sends to define subscription status, bounded retry, and whether the missed card expires without generating a second draw.

- Document behavior when deck filters leave no eligible card for a subscriber-local day; use synthetic empty, one-card, and restored-deck cases to return a neutral unavailable status, preserve the daily idempotency key, and avoid selecting an excluded card or rerolling repeatedly.

- Document card-image validation before delivery; use synthetic valid, corrupt, oversized, wrong-content-type, and dimension-mismatched assets to select the documented text fallback, preserve the original daily draw, and avoid repeatedly fetching an invalid image.

- Document escaping and parse-mode validation for card titles, meanings, and attribution before Telegram delivery; use synthetic Markdown and HTML metacharacters, malformed entities, and plain text to prevent formatting failures, preserve the original draw, and fall back to readable unformatted content.

- Document Telegram message-length validation after escaping and localization; use synthetic boundary, over-limit, multi-byte, and entity-heavy card text to split or select the documented concise fallback without cutting an entity, changing the draw, or sending duplicate fragments.

- Document delivery reconciliation when Telegram accepts a card but the client loses the response before persisting success; use synthetic confirmed, rejected, timeout, and unknown outcomes to retain one delivery key, avoid immediate blind resend, and expose an operator-reviewable uncertain status without drawing again.

- Document handling of an invalid, removed, or unresolvable subscriber timezone; use synthetic valid, aliased, unknown, and temporarily unavailable zone data to pause scheduling with a neutral correction prompt, preserve prior delivery history, and avoid silently falling back to server time.

- Document validation and fallback when a localized deck entry is missing required title, meaning, or attribution fields; use synthetic complete, partial, empty, and malformed translations to select the documented readable fallback, preserve the original card and delivery-day key, and avoid mixing languages or rerolling the draw.

- Document recovery when a queued delivery references a deck or card revision that is no longer available; use synthetic present, archived, missing, and hash-mismatched revisions to preserve the original draw and delivery-day key, fail visibly without rerolling, and allow resend only from a verified immutable revision.

- Document revalidation when a subscriber changes deck or card-filter preferences after a daily draw is queued but before delivery; use synthetic unchanged, narrowed, emptied, and restored preferences to preserve one delivery-day key, suppress an ineligible queued card without rerolling silently, and define the next eligible draw explicitly.

- Document Telegram bot-token rotation while scheduled deliveries are queued; use synthetic current, overlap, retired, invalid, and unknown-outcome credentials to pause new sends during cutover, preserve delivery idempotency keys, resume only after a non-sensitive capability check, and never record token values in logs or fixtures.

- Document delivery-history reconciliation after a database restore; use synthetic current, stale, future-dated, duplicated, and partially restored records to preserve acknowledged delivery-day keys, quarantine ambiguous rows, avoid replaying cards, and resume scheduling only after the restored snapshot is validated.

- Document subscriber data-erasure handling across preferences, queued deliveries, and delivery history; use synthetic pending, delivered, failed, and repeated requests to stop future sends, remove or anonymize fields according to the retention policy, preserve only non-identifying operational evidence, and never regenerate a deleted draw.

- Document atomic activation of a new deck or content version across parallel scheduler workers; use synthetic old, staged, activated, rolled-back, and mixed-cache states to pin each daily draw to one verified version, prevent mixed title/artwork delivery, and keep already acknowledged cards unchanged.

- Document immutable media references for card artwork served through a cache or CDN; use synthetic current, stale-cached, missing, hash-mismatched, and rolled-back assets to bind each queued draw to one verified artwork revision, fail visibly without rerolling, and keep acknowledged deliveries unchanged.

- Document recovery when a stored Telegram media `file_id` is rejected or no longer reusable; use synthetic valid, expired, wrong-bot, missing, and transient-error cases to retry only from the same verified artwork revision, preserve the delivery-day key, avoid rerolling the card, and keep media bytes out of logs.

- Document scheduler leadership leases with fencing across parallel workers; use synthetic current-leader, expired-lease, delayed-worker, split-brain, and handoff cases to ensure only the newest fenced worker can queue a daily card, preserve delivery-day idempotency, and prevent duplicate draws or sends.

- Document subscription recovery after a user unblocks the Telegram bot; use synthetic still-blocked, unblocked-without-command, explicit-resubscribe, duplicate-resubscribe, and stale-queue cases to require fresh consent, avoid backfilling missed cards, preserve future delivery idempotency, and keep prior content private.

- Document scheduler behavior when worker clocks differ from the authoritative database or queue clock; use synthetic aligned, fast, slow, corrected, and unavailable-time cases to derive one delivery-day boundary, fence premature or late claims, preserve idempotency keys, and avoid duplicate or skipped cards.

- Document delivery formatting when card text exceeds Telegram photo-caption or message-length limits; use synthetic short, boundary, oversized, multilingual, and markup-heavy content to split deterministically, preserve one delivery-day key and artwork revision, avoid duplicate sends, and never truncate attribution silently.

- Document idempotent handling of repeated subscribe and unsubscribe commands; use synthetic first, duplicate, delayed, reordered, and concurrent commands to converge on one explicit subscription state, cancel or retain queued deliveries according to the final confirmed choice, and avoid exposing prior card history in responses.

- Document queue backpressure when a provider outage creates a large delivery backlog; use synthetic short, prolonged, recovered, expired-day, and partial-drain cases to bound concurrency, prioritize still-valid daily cards deterministically, suppress stale catch-up sends, and preserve one delivery-day idempotency key per subscriber.

- Document delivery-time changes while a daily-card job is already queued; use synthetic earlier, later, timezone-shifted, concurrent-change, stale-worker, and send-in-progress cases to version the schedule, cancel or supersede only the prior pending job, preserve one delivery-day idempotency key, and avoid duplicate or catch-up sends.

- Document Telegram flood-control handling for daily-card delivery; use synthetic per-chat, global, missing-`retry_after`, repeated-429, recovered, and expired-day cases to respect authoritative backoff, bound retries with jitter, preserve one delivery-day idempotency key, and suppress stale catch-up sends.

- Document versioning of card interpretations and translations when editorial content changes; use synthetic unchanged, corrected, locale-specific, partially published, cached, and queued-delivery cases to bind each draw to one reviewed content revision, avoid mixed-language messages, and preserve historical delivery meaning without exposing subscriber data.

- Document synchronization of Telegram bot-command menus across private-chat scope and supported locales; use synthetic current, stale, missing-translation, removed-command, partial-update, and rollback cases to publish one reviewed command set, preserve working text commands during failure, and keep subscriber identifiers out of deployment diagnostics.

- Document verifiable card-selection randomness without storing subscriber-linked draw inputs; use synthetic fixed-test, production-entropy, repeated-seed, concurrent-draw, unavailable-source, and statistical-smoke fixtures to keep deterministic tests separate from production, prevent accidental seed reuse, and preserve one unbiased draw per delivery-day key.

- Document accessible text alternatives for card artwork and visual symbolism; use synthetic concise, multilingual, missing, oversized, revised, and image-send-fallback cases to provide one reviewed non-divinatory description alongside the same card revision, preserve message-length limits, and avoid including subscriber or draw metadata in accessibility text.

- Document whether daily card draws permit immediate repeats or apply a reviewed repeat window; use synthetic single-card, full-deck, boundary-window, concurrent-draw, history-missing, and policy-change cases to preserve unbiased selection within the documented rule, avoid unbounded subscriber history, and bind the decision to one delivery-day key.

- Document rotation of the Telegram webhook secret token with an explicit overlap and cutoff policy; use synthetic current, previous-within-overlap, retired, missing, malformed, duplicate-delivery, and rollback cases to authenticate each update once, reject silent fallback, preserve delivery idempotency, and keep secret values and subscriber identifiers out of logs.

- Document permanent Telegram delivery failures such as blocked bot, deactivated account, or missing chat; use synthetic success, transient-error, blocked, chat-not-found, restored, and duplicate-result cases to stop future sends only after an authoritative permanent response, preserve delivery-day idempotency, and keep chat identifiers out of diagnostics.

- Document provenance and usage-rights review for card artwork and other delivery assets; use synthetic owned, licensed, public-domain, attribution-required, expired-license, replaced, and provenance-unknown records to publish only reviewed assets, bind attribution to the asset revision, preserve a text-only fallback, and avoid embedding subscriber or source-account data.

- Document Telegram photo-caption and message-length limits for localized card deliveries; use synthetic exact-boundary, oversized-translation, long-attribution, escaped-markup, Unicode, and text-fallback cases to apply one deterministic reviewed truncation or split policy, preserve the same card revision and delivery-day key, and avoid duplicate sends.

- Document cache invalidation for revised or replaced remote card images; use synthetic unchanged, same-URL-new-content, versioned-URL, missing, corrupt, oversized, and stale-CDN fixtures to validate the reviewed asset revision before send, fall back to the matching text content without redrawing, and preserve one delivery-day idempotency key.

- Document temporary subscription pause and resume behavior without deleting delivery history; use synthetic immediate-pause, scheduled-pause, already-queued, expired-pause, manual-resume, timezone-change, and concurrent-command cases to suppress future sends atomically, preserve delivery-day idempotency, avoid catch-up cards, and keep subscriber identifiers out of diagnostics.

- Document schedule re-evaluation when the timezone database changes future UTC offsets; use synthetic unchanged-zone, rule-change, removed-alias, queued-delivery, restart, and subscriber-timezone-update cases to retain the intended local delivery window, supersede only affected future jobs, preserve one delivery-day key, and avoid duplicate or catch-up cards.

- Document retirement of a supported delivery language or translation set; use synthetic active, deprecated, partially-translated, queued-delivery, subscriber-unreachable, fallback-accepted, and fallback-declined cases to notify before cutoff, bind each send to one complete reviewed locale, preserve the selected card and delivery-day key, and avoid mixed-language output.

- Document optional subscriber feedback through Telegram reactions without changing the historical draw; use synthetic positive, negative, removed, changed, duplicate, delayed, unsupported, and blocked-user reactions to record at most one current feedback state for the delivered revision, avoid rerolling or adjusting future randomness silently, and keep subscriber identifiers out of analytics exports.

- Document subscriber reporting of incorrect, offensive, or mismatched card content without altering the completed draw; use synthetic translation-error, wrong-image, accessibility issue, duplicate-report, withdrawn-report, blocked-user, and revised-content cases to bind the report to one reviewed revision, avoid automatic rerolls, minimize retained free text, and keep subscriber identifiers out of editorial exports.

- Document rollback of a published card-content revision after editorial review; use synthetic current, previous, partially-deployed, cached, translated, reported, and concurrent-publish cases to restore one approved revision atomically, keep completed draws bound to their original revision, invalidate only affected caches, and retain a non-personal audit trail.

- Document scheduled publication and embargo handling for reviewed card content; use synthetic future-release, expired-embargo, timezone-boundary, early-worker, delayed-worker, concurrent-publish, and rollback cases to expose only approved revisions after the intended instant, keep completed draws stable, invalidate affected caches deterministically, and retain no subscriber data in editorial logs.

- Document retirement of a card or artwork from future draws without rewriting delivery history; use synthetic active, retired, already-selected, cached, translated, reactivated, and concurrent-draw cases to exclude only future selections after an approved revision, keep completed draws reproducible, invalidate affected caches deterministically, and retain a non-personal editorial audit record.

- Document deck-integrity validation before publishing a reviewed content revision; use synthetic duplicate-card-ID, missing-image, orphaned-translation, invalid-weight, retired-reference, checksum-mismatch, and valid-deck cases to reject ambiguous selection pools atomically, keep the prior approved deck active, preserve completed draws, and record only non-personal validation results.

- Document the reviewed policy for uniform or weighted card selection; use synthetic equal-weight, zero-weight, invalid-weight, changed-weight, retired-card, boundary-random, and repeated-draw fixtures to validate one published selection pool, avoid silent personalization or outcome manipulation, preserve completed draws, and record only non-personal aggregate checks.

- Document stable card identifiers when titles, translations, or artwork filenames change; use synthetic unchanged, renamed, aliased, conflicting-alias, retired, missing-legacy-ID, and rollback cases to migrate one reviewed deck revision without creating duplicate logical cards, preserve completed draws and reports, reject ambiguous mappings, and retain only non-personal migration diagnostics.

- Document per-card translation fallback when a reviewed locale revision is incomplete; use synthetic complete, missing-title, missing-meaning, missing-alt-text, stale-translation, retired-card, and restored cases to select one documented fallback without mixing incompatible revisions, keep completed draws stable, mark unavailable localized content clearly, and retain no subscriber identifiers in editorial diagnostics.

- Document expiry, withdrawal, or replacement of an artwork or text-content license; use synthetic active, expiring, expired, withdrawn, replacement-pending, cached, and completed-draw cases to stop future use at the reviewed boundary, keep completed delivery records referentially stable, remove affected public cache entries, preserve required attribution history, and retain no subscriber data in license diagnostics.

- Document migration of reviewed card images between asset hosts or storage paths; use synthetic unchanged, moved, redirected, missing, checksum-changed, cached-old, and rollback cases to publish one approved mapping atomically, verify asset identity before cache replacement, keep completed draws referentially stable, avoid leaking storage credentials or private URLs, and retain only non-personal migration diagnostics.

- Document card-image format and dimension validation before publishing a deck revision; use synthetic supported, wrong-aspect, oversized, undersized, malformed, animated, transparent, and checksum-mismatch fixtures to reject ambiguous assets atomically, keep the prior approved image active, preserve completed draws, provide reviewed accessible text, and record only non-personal validation results.

- Document a locale-readiness gate before enabling a new delivery language; use synthetic complete, missing-title, missing-meaning, missing-alt-text, stale-attribution, mixed-revision, and approved-fallback fixtures to publish only one reviewed complete locale, keep the prior language set active on failure, preserve existing draw identifiers, and retain no subscriber data in editorial diagnostics.

- Document validation of public attribution links attached to card artwork or interpretation sources; use synthetic reachable, redirected, moved, malformed, insecure, unavailable, and private-address destinations to publish only reviewed stable public references, avoid server-side fetching of unsafe targets, keep the approved text-only fallback, preserve completed draws, and retain no subscriber identifiers in link diagnostics.

- Document editorial handling for card interpretations that may touch sensitive or distressing themes; use synthetic neutral, flagged, revised, locale-mismatch, missing-warning, stale-cache, and approved-fallback fixtures to publish only reviewed non-diagnostic wording, keep the entertainment disclaimer visible, preserve the selected card and delivery-day key, and retain no subscriber identifiers in review logs.

- Document screen-reader-friendly ordering for card title, concise artwork description, meaning, reflection, and disclaimer; use synthetic image-success, text-only, localized, long-description, emoji-heavy, missing-section, and retry fixtures to keep essential text understandable without visual cues, preserve one card revision and delivery-day key, and retain no subscriber identifiers in accessibility checks.

- Document right-to-left locale rendering for card title, meaning, reflection, attribution, and disclaimer; use synthetic RTL-only, mixed RTL/LTR, numerals, punctuation, link, long-text, and fallback-language fixtures to keep one reviewed readable message order, avoid direction-control leakage from content, preserve the selected card and delivery-day key, and retain no subscriber identifiers in rendering diagnostics.

- Document validation of zero-width and bidirectional Unicode control characters in reviewed card content; use synthetic ordinary, intentional-RTL, hidden-control, mismatched-isolate, confusable-title, localized-link, and plain-text-fallback fixtures to preserve approved directionality, reject deceptive rendering before publication, keep one card revision and delivery-day key, and retain no subscriber data in diagnostics.

- Document grapheme-safe length handling for localized card messages and captions; use synthetic combining marks, emoji sequences, skin-tone modifiers, flags, RTL text, exact-boundary, and oversized content to split or fall back only at valid user-perceived character boundaries, preserve attribution and disclaimer text, keep one card revision and delivery-day key, and avoid duplicate sends.

- Document versioning of the entertainment disclaimer across supported delivery locales; use synthetic current, stale, missing-translation, partially-published, queued-before-change, fallback, and rollback cases to bind each send to one complete reviewed disclaimer revision, avoid mixing legal text between languages, preserve completed delivery history, and retain no subscriber data in editorial logs.

- Document stable card identity across localized display titles; use synthetic same-title-across-locales, renamed-title, duplicate-title, missing-translation, fallback-language, queued-before-rename, and rollback cases to key selection and delivery history only by immutable reviewed IDs, allow presentation labels to change independently, avoid duplicate sends, and retain no subscriber data in editorial diagnostics.

- Document versioning of a translation glossary for recurring tarot terms across supported locales; use synthetic current, renamed-term, conflicting-translation, missing-entry, locale-fallback, queued-before-change, and rollback cases to bind each published card revision to one reviewed glossary version, preserve intentional nuance, avoid mixing terminology within a message, and retain no subscriber data in editorial diagnostics.

- Document publication controls for tarot deck text or artwork with time-bounded usage rights; use synthetic active, near-expiry, expired, renewed, partially-covered, queued-before-expiry, and rollback cases to bind each asset revision to reviewed rights metadata, prevent new sends after the allowed boundary, preserve completed delivery history without republishing content, and retain no subscriber data in rights diagnostics.

- Document integrity verification for reviewed card text, artwork, attribution, and disclaimer assets; use synthetic matching-checksum, changed-text, replaced-image, missing-asset, line-ending-only, localized-variant, and approved-revision cases to bind publication to one reviewed manifest, reject unexplained changes before sending, preserve completed delivery history, and retain no subscriber data in integrity diagnostics.

- Document retiring a card or card revision from future selection without rewriting prior deliveries; use synthetic active, scheduled-retirement, immediate-retirement, queued-before-change, replacement-card, rollback, and missing-asset cases to exclude only reviewed future draws, preserve immutable card IDs and completed delivery history, avoid silently substituting content for an already selected day, and retain no subscriber data in editorial diagnostics.

- Document validation of card-selection weights when a deck supports weighted draws; use synthetic uniform, positive-weight, zero-weight, negative, missing, non-numeric, extreme-skew, and revised-deck cases to require one reviewed normalized distribution, keep immutable card IDs authoritative, reject invalid manifests before publication, preserve already selected daily draws, and use no real subscriber data in distribution checks.

- Document a deck-activation readiness check before a new manifest revision can serve daily draws; use synthetic complete, missing-card-ID, duplicate-ID, missing-localized-text, missing-asset, expired-rights, invalid-weight, and corrected-revision cases to require the reviewed expected card set and dependencies atomically, keep the prior active revision on failure, preserve queued draws, and use no subscriber data in validation.

- Document upright or reversed card orientation as immutable daily-draw state when reversals are enabled; use synthetic upright, reversed, feature-disabled, probability-boundary, restart, duplicate-request, localized-meaning, and deck-revision cases to select orientation once with the card and delivery-day key, preserve matching interpretation text across retries and fallbacks, avoid redrawing on missing reversed content, and use no subscriber data in tests.

- Document delivery-date stability when the runtime timezone database is updated; use synthetic unchanged-zone, offset-correction, future-rule-change, removed-alias, daylight-saving transition, queued-before-update, restart, and rollback cases to keep completed delivery-day keys immutable, recompute only reviewed future schedules from canonical zone IDs, avoid duplicate draws, and retain no subscriber location details in diagnostics.

- Document optional content warnings for card artwork or interpretations that include reviewed sensitive themes; use synthetic no-warning, localized-warning, missing-translation, revised-content, queued-before-revision, text-only-fallback, and retry cases to bind each warning to the same immutable card revision, present it before the affected material without changing the daily draw, preserve completed delivery history, and retain no subscriber data in editorial checks.

- Document explicit card-ID mapping when migrating content between deck editions; use synthetic unchanged-card, renamed-card, revised-artwork, split-meaning, merged-card, missing-map, duplicate-target, and rollback cases to require one reviewed mapping manifest, preserve completed deliveries against their original edition, avoid silently reusing IDs for semantically different cards, keep queued draws stable, and retain no subscriber data in migration diagnostics.

- Document detection and review of duplicate or near-duplicate card artwork before deck publication; use synthetic exact-duplicate, resized, recompressed, cropped, color-adjusted, intentionally-shared, missing-asset, and corrected-manifest cases to flag similarity for human review without treating a perceptual match as proof, preserve immutable card IDs and approved revisions, keep the prior deck active on ambiguity, and use no subscriber data in checks.

- Document validation of card-artwork dimensions, aspect ratio, orientation, and supported file format before publication; use synthetic expected-size, oversized, undersized, wrong-ratio, rotated, animated, malformed, and corrected-asset cases to bind each approved asset to one immutable card revision, reject ambiguous fallbacks atomically, keep the prior deck active, preserve queued draws, and use no subscriber data in checks.

- Document a visual-accessibility review for card artwork and overlaid text contrast; use synthetic high-contrast, low-contrast, grayscale, dark-background, light-background, color-dependent-symbol, localized-overlay, and corrected-asset cases to require a reviewed readable fallback without altering the selected card or interpretation, bind approval to one immutable asset revision, keep the prior deck active on failure, and use no subscriber data in checks.

- Document scheduled activation and deactivation windows for reviewed deck editions; use synthetic immediate, future-start, expired, overlapping-editions, timezone-boundary, queued-before-switch, failed-activation, and rollback cases to select one active manifest deterministically, preserve already queued and completed draws against their original edition, keep the prior approved deck on failure, and retain no subscriber data in scheduling diagnostics.

- Document an editorial preview mode for draft card revisions that cannot create a subscriber draw or delivery record; use synthetic draft-text, draft-artwork, localized-preview, missing-asset, expired-rights, repeated-preview, approved-revision, and preview-to-production cases to mark output visibly as non-production, preserve immutable card IDs without consuming a delivery-day key, keep preview events out of delivery metrics, and use no subscriber data.

- Document a non-production randomness health check for the daily card selector; use synthetic fixed-seed-test-only, uniform-deck, weighted-deck, repeated-card, excluded-card, invalid-weight, restart, and large-sample fixtures to verify deterministic test expectations and distribution boundaries without promising unique draws, logging production seeds, or using subscriber history, while keeping immutable card IDs and the active manifest authoritative.

- Document an optional recent-card cooldown policy without rewriting completed draws; use synthetic cooldown-disabled, within-window, outside-window, single-card-deck, all-cards-excluded, weighted-deck, restart, and manifest-change cases to apply one reviewed deterministic eligibility rule before random selection, fall back explicitly when no card is eligible, preserve the completed delivery-day key, avoid promising unique draws, and retain no subscriber history in diagnostics.

- Document pre-deployment integrity checks for card images and their manifest; use synthetic valid, missing-file, duplicate-reference, checksum-mismatch, wrong-format, unreadable, extra-file, and restored-asset cases to verify the reviewed deck version before delivery, select an explicit neutral fallback without redrawing a completed day, keep card meaning and image mapping stable, fail safely on ambiguity, and avoid subscriber information in asset diagnostics.

- Document Telegram caption and message-length handling for card delivery; use synthetic short, exact-boundary, overlong-meaning, multibyte, escaped-markup, missing-caption, image-fallback, and retry cases to measure the final encoded text, split only at reviewed semantic boundaries, preserve card identity and completed delivery-day state, avoid a redraw after formatting failure, and include no subscriber content in diagnostics.

- Document pre-deployment translation completeness checks for every enabled deck locale; use synthetic complete, missing-name, missing-meaning, stale-key, duplicate-key, unsupported-locale, fallback-available, and fallback-missing cases to bind each card ID to one reviewed text set, use an explicit documented fallback without redrawing a completed day, reject ambiguous releases, and include no subscriber information in localization diagnostics.

- Document a reviewed license and attribution manifest for every distributed deck asset; use synthetic complete, missing-author, missing-license, incompatible-use, stale-source-link, duplicate-asset, replaced-image, and unknown-origin cases to bind each card ID and image version to explicit reuse terms, block ambiguous releases without changing completed draws, render required attribution consistently, and include no subscriber information in licensing diagnostics.

- Document pre-deployment checks for card-image dimensions, orientation, and color profile; use synthetic approved, oversized, undersized, portrait-swapped, unexpected-profile, transparent-edge, corrupted-header, and fallback cases to bind each card ID to one reviewed renderable asset, reject ambiguous releases without redrawing a completed day, use an explicit neutral fallback when permitted, and include no subscriber information in media diagnostics.

- Document reviewed accessible text for each card image and interactive control; use synthetic complete, missing-description, duplicate-description, wrong-card mapping, overlong-text, unsupported-locale, button-without-label, and fallback cases to bind concise non-sensitive descriptions to stable card IDs, preserve card meaning without promising an interpretation outcome, avoid redrawing a completed day, and include no subscriber information in accessibility diagnostics.

- Document safe Telegram markup rendering for card names, meanings, captions, and buttons; use synthetic plain, Markdown-special, HTML-special, nested-style, multibyte, overlong-after-escaping, malformed-template, and fallback cases to escape only at the final reviewed rendering boundary, preserve semantic text and stable card identity, retry without formatting rather than redraw a completed day, prevent unintended links or mentions, and include no subscriber content in diagnostics.

- Document delivery acknowledgement and idempotency after Telegram accepts a card message; use synthetic accepted, timeout-before-response, timeout-after-acceptance, duplicate-response, deleted-message, retry, fallback-text, and restart cases to persist one reviewed delivery-day key before any retry, reconcile uncertain sends without drawing another card, treat message identifiers as operational metadata with bounded retention, and include no subscriber or card-reading text in diagnostics.

- Document lifecycle handling for cached Telegram file identifiers used by card images; use synthetic valid-cache, expired-or-rejected, wrong-card mapping, replaced-asset, deck-version-change, upload-timeout, duplicate-upload-response, and restart cases to bind each cached identifier to a reviewed card and asset checksum, invalidate safely on mismatch, retry the same completed draw with the canonical asset, and include no subscriber or delivery text in cache diagnostics.

- Document privacy-safe auditing of the card-selection process; use synthetic fixed-test-source, production-entropy, invalid-range, weighted-deck, excluded-card, restart, concurrent-draw, and completed-day cases to verify unbiased index mapping and one stable result per delivery key, keep test determinism separate from production randomness, never log raw entropy or subscriber identifiers, avoid redraws after downstream failure, and report only aggregate health signals.

- Document deck-version migration with a reviewed changelog for added, renamed, replaced, and retired cards; use synthetic metadata-only, image-replacement, meaning-correction, card-addition, card-retirement, ID-collision, interrupted-deploy, and rollback cases to keep stable IDs where semantics are unchanged, map completed delivery days to their original version, never redraw historical results, reject ambiguous manifests, and include no subscriber information in migration diagnostics.

- Document secure callback payloads for Tarot-bot buttons such as details, reflection prompts, or sharing controls; use synthetic valid-current, stale-message, repeated-tap, altered-payload, wrong-user, wrong-delivery-day, unsupported-action, and expired cases to bind opaque payloads to one reviewed server-side action and stable card ID, acknowledge without drawing again, avoid exposing interpretation text in payloads, preserve completed delivery state, and include no subscriber identifiers in diagnostics.

- Document versioning for reflection prompts associated with stable card IDs; use synthetic wording-correction, translation-update, prompt-addition, prompt-retirement, missing-locale, stale-button, interrupted-deploy, and rollback cases to keep completed delivery days linked to their original prompt version, avoid drawing another card, reject ambiguous mappings, provide a safe fallback, and include no subscriber information in migration diagnostics.

- Document explicit link-preview suppression for optional external references in card interpretations; use synthetic no-link, one-link, multiple-link, malformed-URL, localized-link, edited-caption, retry, and unsupported-client cases to keep the reading text intact, avoid unintended preview fetches, never encode subscriber data in URLs, preserve the completed delivery state, provide a plain-text fallback, and include no subscriber identifiers in diagnostics.

- Document deterministic deck ordering independent of filesystem or object-store enumeration; use synthetic shuffled-files, mixed-case names, added-card, retired-card, duplicate-stable-ID, missing-manifest-entry, interrupted-deploy, and rollback cases to build the active deck only from the reviewed manifest, preserve stable card IDs and completed delivery history, reject ambiguous ordering, never redraw an existing delivery day, and include no subscriber information in diagnostics.

- Document delivery behavior when a subscriber changes timezone while travelling; use synthetic eastward-change, westward-change, date-line-crossing, repeated-change, stale-device-zone, change-near-delivery, failed-send, and rollback cases to apply the new reviewed timezone only to future delivery windows, preserve one completed card per delivery day, avoid immediate duplicate draws, keep stable card IDs and history, and include no subscriber location or identifiers in diagnostics.

- Document Unicode entity offsets for captions containing emoji, combining marks, or non-Latin text; use synthetic plain-text, emoji-prefix, combining-character, Cyrillic, right-to-left, truncated-caption, retry, and unsupported-markup cases to calculate offsets in the transport API's required units, fall back safely to unformatted text, preserve the selected card and completed delivery state, never redraw after formatting failure, and include no subscriber information in diagnostics.

- Document operator-initiated resend of a completed daily card without drawing again; use synthetic same-chat, changed-chat, missing-image, stale-file-reference, repeated-resend, delivery-already-present, transport-failure, and unauthorized-request cases to reuse the original stable card ID and interpretation version, preserve one result per delivery day, make retries idempotent, fall back safely when media is unavailable, and include no subscriber identifiers in diagnostics.

- Document rate-limited delivery retries using authoritative Retry-After guidance; use synthetic short-delay, long-delay, missing-header, malformed-delay, repeated-limit, partial-send, process-restart, and recovered cases to schedule one bounded retry without redrawing the card, preserve the stable card ID and completed-delivery decision, avoid synchronized retry bursts, fall back to reviewed limits when guidance is absent, and include no subscriber identifiers in diagnostics.

- Document delivery recovery after planned maintenance without bulk backfilling missed cards; use synthetic maintenance-before-window, overlap-window, full-day-outage, multiple-missed-days, timezone-change, subscriber-paused, repeated-restart, and recovered cases to issue at most the reviewed current-day result, preserve one stable card ID per completed delivery day, never draw historical cards automatically, keep retries idempotent, and include no subscriber identifiers in diagnostics.

- Document preview or test delivery without committing a subscriber's daily result; use synthetic text-only, image-preview, missing-asset, formatting-failure, transport-failure, repeated-preview, production-chat-blocked, and unauthorized-request cases to use a reviewed synthetic card fixture, never consume randomness or create delivery history, clearly label non-production output, keep retries bounded, and include no subscriber identifiers or real chat destinations in diagnostics.

- Document scheduler leader election so only one process commits a daily delivery; use synthetic single-worker, simultaneous-start, stale-lease, lease-renewal-failure, graceful-handoff, crashed-leader, delayed-worker, and recovered cases to acquire one bounded lease before drawing, preserve the stable card ID after commitment, keep retries idempotent, never redraw during leadership changes, and include no subscriber identifiers in lease or diagnostic records.

- Document recovery from an unreadable or inconsistent delivery ledger without redrawing cards; use synthetic truncated-record, checksum-mismatch, duplicate-entry, missing-index, stale-replica, interrupted-repair, read-only-storage, and recovered cases to quarantine the damaged snapshot, rebuild only from independently verified committed records, preserve stable card IDs and one result per delivery day, stop automatic sends when certainty is unavailable, and include no subscriber identifiers in repair diagnostics.

- Document scheduling behavior when the host wall clock moves backward or forward unexpectedly; use synthetic small-correction, large-forward-jump, rollback-within-day, rollback-across-date, suspended-host, queued-delivery, process-restart, and recovered cases to compare canonical delivery-day keys against durable history, use monotonic time for retry intervals, never redraw or backfill from a clock jump alone, stop when date certainty is unavailable, and include no subscriber identifiers in diagnostics.

- Document subscriber data-deletion requests without creating or redrawing cards; use synthetic active, paused, already-deleted, queued-delivery, failed-delivery, duplicate-request, partial-storage-failure, and recovered cases to cancel future sends, remove or irreversibly detach subscriber-linked records according to the reviewed retention policy, preserve no content for convenience, make retries idempotent, and include no subscriber identifiers or deleted content in diagnostics.

- Document correcting formatting in an already delivered daily-card message without creating a new result; use synthetic text-spacing, broken-markup, caption-overflow, image-unchanged, edit-window-expired, message-missing, repeated-correction, and unauthorized-request cases to reuse the original stable card ID and interpretation version, edit in place only when safely supported, fall back to a clearly linked correction without redrawing, keep retries idempotent, and include no subscriber identifiers in diagnostics.

- Document content-version pinning for daily-card jobs already queued during a deployment; use synthetic unchanged-release, interpretation-updated, image-updated, template-updated, queued-before-deploy, worker-restart, rollback, and missing-version cases to bind each committed card ID to one reviewed interpretation and asset version, never mix revisions or redraw after commitment, stop ambiguous sends, keep retries idempotent, and include no subscriber identifiers in diagnostics.

- Document subscriber-requested export of their delivery history without creating or redrawing cards; use synthetic empty-history, single-day, multi-day, paused, deleted-record, timezone-change, repeated-request, partial-storage-failure, and unauthorized-request cases to include only reviewed subscriber-linked delivery metadata and permitted content, preserve stable card IDs and delivery-day keys, generate no new result, expire exported artifacts predictably, and include no subscriber identifiers or export contents in diagnostics.

- Document fair scheduling across large delivery batches without changing card selection; use synthetic small-batch, mixed-timezone, slow-chat, repeated-rate-limit, permanently-failed-chat, newly-due-chat, worker-restart, and recovered cases to bound per-chat work, prevent one destination from starving others, preserve each stable card ID and delivery-day key, keep retries idempotent, never reorder for subscriber attributes, and include no subscriber identifiers in queue diagnostics.

- Document maintenance or service announcements separately from daily-card delivery; use synthetic planned-outage, recovered-service, localized-notice, repeated-notice, subscriber-paused, subscriber-deleted, transport-failure, and unauthorized-trigger cases to use a distinct announcement identity, never create or consume a card draw or delivery-day key, respect current subscription and consent rules, keep retries bounded, and include no subscriber identifiers or card-reading content in diagnostics.

- Document delivery when a requested translation or locale pack is missing at send time; use synthetic complete-locale, missing-card-text, missing-template, unsupported-locale, stale-cache, queued-before-removal, fallback-approved, and no-safe-fallback cases to keep the committed card ID and interpretation version unchanged, use only one reviewed fallback chain, never mix languages silently or redraw, stop ambiguous sends, keep retries idempotent, and include no subscriber identifiers in diagnostics.

- Document content-provider refusal or safety-filter outcomes without drawing a replacement card; use synthetic accepted, refused-before-text, partial-response, invalid-structure, repeated-refusal, provider-timeout, reviewed-neutral-fallback, and no-safe-fallback cases to preserve the committed card ID and delivery-day key, never expose provider diagnostics to subscribers, use only an approved card-neutral service message when appropriate, keep retries bounded and idempotent, and include no subscriber identifiers or reading content in diagnostics.

- Document restoration of subscription and scheduling state from a validated backup without replaying cards; use synthetic current, stale, partially-restored, duplicate-subscriber, future-dated, deleted-subscriber, queued-delivery, timezone-rule-change, and recovered cases to preserve explicit consent and completed delivery-day keys, quarantine ambiguous rows, create no new draw during recovery, rebuild only reviewed future jobs, keep retries idempotent, and include no subscriber identifiers or reading content in diagnostics.

- Document validation of card-image attachment metadata before delivery; use synthetic matching, filename-extension-mismatch, media-type-mismatch, signature-mismatch, unsupported-format, oversized-dimensions, truncated-asset, stale-cache, and corrected-asset cases to bind the attachment to the committed reviewed asset version, never send ambiguous bytes or redraw a replacement card, use only an approved card-neutral service message when needed, keep retries idempotent, and include no subscriber identifiers or image contents in diagnostics.

- Document transport delivery-receipt updates separately from card selection and scheduling; use synthetic accepted, delivered, read-where-supported, failed, delayed, duplicated, out-of-order, unknown-message, and corrected-receipt cases to update only the matching delivery attempt under one reviewed state machine, never redraw or resend from a receipt alone, preserve the committed card ID and delivery-day key, keep processing idempotent, and include no subscriber, message, or reading content in diagnostics.

- Document transport message, caption, and attachment-size limits before daily-card delivery; use synthetic below-limit, exact-boundary, text-over-limit, caption-over-limit, asset-over-limit, combined-payload-over-limit, localized-expansion, stale-limit-cache, and corrected-payload cases to validate the pinned reviewed content before sending, never truncate interpretation silently or redraw a card, use only an approved card-neutral service message when needed, keep retries idempotent, and include no subscriber identifiers or content in diagnostics.

- Document Telegram chat migration handling without replaying a daily card; use synthetic old-chat, migrate-to-new-chat, migrate-from-old-chat, delayed-update, duplicate-update, queued-before-migration, delivery-in-flight, conflicting-target, and unauthorized cases to move only the reviewed delivery destination mapping, preserve the committed card ID and delivery-day key, never copy consent or history to an unverified chat, keep retries idempotent, and include no subscriber, chat, message, or reading content in diagnostics.

- Document stale, repeated, or out-of-order inline-keyboard callbacks without creating a card delivery; use synthetic current-button, expired-button, duplicated-callback, reordered-callback, message-deleted, subscriber-paused, subscriber-deleted, concurrent-device, and unauthorized cases to validate one opaque action identity against current subscription state, apply settings changes idempotently, never draw, resend, or consume a delivery-day key from the callback alone, and include no subscriber, callback, message, or reading content in diagnostics.

- Document corrections to reviewed card text or imagery after a delivery has already completed; use synthetic typo-only, interpretation-change, image-replacement, legal-removal, subscriber-paused, subscriber-deleted, original-message-missing, repeated-correction, and unauthorized cases to preserve the original committed card ID and delivery-day key, require an explicit reviewed correction policy, never redraw or silently edit historical meaning, send at most one clearly identified correction when allowed, and include no subscriber identifiers or reading content in diagnostics.

- Document partial or out-of-order transport results when a card is delivered as a media group; use synthetic all-accepted, first-item-failed, later-item-failed, partial-accepted, reordered-result, duplicate-result, timeout-after-acceptance, worker-restart, and corrected-status cases to bind every part to one delivery attempt and committed card ID, never redraw or resend the whole group blindly, reconcile before retrying only missing parts under an approved policy, preserve the delivery-day key, and include no subscriber, message, asset, or reading content in diagnostics.

- Document loss or restoration of chat permissions required to send card text or media; use synthetic all-allowed, text-denied, media-denied, link-preview-denied, permission-restored, stale-permission-cache, queued-before-change, duplicate-update, and unauthorized cases to trust current transport authorization, never downgrade content silently, redraw a card, or consume a delivery-day key on a rejected send, preserve the committed card ID, reconcile before bounded retry, and include no subscriber, chat, permission, or reading content in diagnostics.

- Document destination chats that block and later unblock the bot without replaying missed cards; use synthetic blocked-before-send, blocked-after-acceptance, transport-forbidden, chat-not-found, permission-restored, subscriber-paused, subscriber-deleted, delayed-update, and repeated-update cases to mark delivery state from authoritative transport results, never redraw, backfill automatically, or consume an unconfirmed delivery-day key, resume only under current consent and scheduling rules, keep retries bounded, and include no subscriber, chat, message, or reading content in diagnostics.

- Document subscriber-requested redelivery of a missed or inaccessible daily card without creating a new draw; use synthetic confirmed-failed, blocked-then-restored, message-deleted, delivered-but-unread, same-day-request, later-day-request, repeated-request, subscriber-paused, subscriber-deleted, and unauthorized cases to require an authoritative existing committed card ID and delivery-day key, never redraw or overwrite current-day state, redeliver at most once under a reviewed policy, keep processing idempotent, and include no subscriber identifiers or reading content in diagnostics.

- Document subscription pause, deletion, or consent withdrawal while a daily-card delivery is queued or in flight; use synthetic paused-before-claim, deleted-before-send, withdrawn-after-claim, transport-accepted-before-withdrawal, retry-pending, worker-restart, delayed-state-update, repeated-command, and unauthorized cases to revalidate current subscription state at the last safe boundary, cancel unsent work exactly once, never redraw or schedule retries after withdrawal, preserve authoritative delivery results and the committed card ID, and include no subscriber identifiers or reading content in diagnostics.

- Document duplicate, delayed, replayed, and out-of-order delivery-status webhooks; use synthetic accepted-then-delivered, delivered-before-accepted, duplicate-delivered, failed-then-corrected, unknown-message, expired-signature, replay-after-retention, worker-restart, and malformed cases to authenticate and bind each event to one known delivery attempt, apply only valid monotonic or explicitly corrected transitions, never redraw or resend from webhook order alone, preserve the committed card ID and delivery-day key, and include no subscriber, message, signature, or reading content in diagnostics.

- Document subscriber timezone changes while a daily-card job is queued or in flight; use synthetic same-day, local-day-advanced, local-day-reversed, DST-boundary, queued-before-change, claimed-before-change, transport-accepted, retry-pending, repeated-change, and unauthorized cases to bind the committed card to its original delivery-day key, recompute only future unscheduled jobs after the change, never redraw, double-send, or erase an authoritative delivery result, keep retries idempotent, and include no subscriber identifiers, timezone values, or reading content in diagnostics.

- Document subscriber language or locale changes while a daily-card job is queued or in flight; use synthetic same-locale, supported-change, unsupported-change, missing-pack, queued-before-change, claimed-before-change, transport-accepted, retry-pending, repeated-change, and unauthorized cases to keep the committed card ID, interpretation version, and delivery-day key unchanged, use only a reviewed locale fallback at the last safe rendering boundary, recompute only future unscheduled jobs, never redraw or double-send, and include no subscriber identifiers, locale values, or reading content in diagnostics.

- Document invalid or expired cached Telegram media identifiers without changing the committed card; use synthetic valid-id, invalid-id, expired-id, wrong-media-type, stale-cache, upload-accepted, upload-timeout, duplicate-retry, and missing-reviewed-asset cases to bind cached transport media to the pinned reviewed asset version, re-upload only the same verified bytes when allowed, never redraw or substitute another card, preserve the delivery-day key, keep retries idempotent, and include no subscriber, media, asset, or reading content in diagnostics.

- Document remote card assets that change or truncate while being fetched for delivery; use synthetic stable-content, ETag-change, content-length-mismatch, checksum-mismatch, partial-download, redirected-resource, stale-CDN-cache, retry-same-version, and missing-reviewed-copy cases to bind retrieval to the pinned reviewed asset identity, validate complete bytes before upload, never send partial content or substitute another card, preserve the committed card ID and delivery-day key, keep retries idempotent, and include no subscriber, URL, asset, or reading content in diagnostics.

- Document ambiguous send or media-upload outcomes when the transport may have accepted a request but the response is lost; use synthetic rejected-before-acceptance, accepted-response-lost, upload-accepted-send-failed, send-accepted-timeout, duplicate-retry, message-found, message-not-found, worker-restart, and expired-reconciliation-window cases to retain one delivery-attempt identity, reconcile before retrying, never redraw or blindly resend, preserve the committed card ID and delivery-day key, and include no subscriber, message, media, or reading content in diagnostics.

- Document detection of delivery-day or idempotency-key collisions across subscribers, destinations, or content versions; use synthetic same-subscriber-same-day, different-subscriber, different-chat, different-day, different-card-version, truncated-key, hash-collision-simulation, repeated-worker, and corrected-key cases to bind every key to one complete immutable delivery scope, reject mismatched reuse before drawing or sending, never merge subscriber state or overwrite an authoritative result, preserve committed card IDs and delivery history, and include no subscriber, key, message, or reading content in diagnostics.

- Document retention cleanup for temporary downloads, uploads, exports, and delivery artifacts without deleting authoritative card history; use synthetic active-delivery, completed-delivery, retry-pending, export-in-progress, expired-export, orphaned-temp-file, shared-reviewed-asset, cleanup-restart, and repeated-cleanup cases to classify each artifact by one reviewed lifecycle and stable reference, never remove pinned source assets, committed card IDs, delivery-day keys, or active work, make cleanup idempotent, and include no subscriber identifiers, paths, media, export, or reading content in diagnostics.

- Document Telegram message-formatting and parse-mode failures without altering the selected card or delivery identity; use synthetic valid-HTML, valid-Markdown, unmatched-marker, reserved-character, oversized-entity, unsupported-entity, caption-format-error, plain-text-fallback, repeated-worker, and corrected-template cases to validate rendered payloads before sending, fall back only to one reviewed content-equivalent plain-text form, preserve committed card IDs and idempotency keys, and include no subscriber, message, template, or reading content in diagnostics.

- Document Telegram link-preview options as part of the immutable delivery payload; use synthetic no-link, approved-link, unapproved-link, preview-disabled, preview-position-changed, template-edited, repeated-worker, transport-retry, unsupported-option, and plain-text-fallback cases to validate one reviewed preview policy before sending, never enable previews implicitly or fetch destination content during delivery, preserve committed card IDs and idempotency keys, and include no subscriber, URL, message, template, or reading content in diagnostics.

- Document Telegram `protect_content` as part of the immutable delivery payload; use synthetic enabled, disabled, missing-default, configuration-change, queued-before-change, repeated-worker, transport-retry, unsupported-destination, corrected-template, and redelivery cases to resolve one reviewed protection policy before sending, never silently weaken protection on fallback or alter the selected card, preserve committed card IDs and idempotency keys, and include no subscriber, destination, message, configuration, or reading content in diagnostics.

- Document Telegram silent-delivery and notification settings as part of the immutable delivery payload; use synthetic notification-enabled, silent-enabled, missing-default, quiet-hours, configuration-change, queued-before-change, repeated-worker, transport-retry, unsupported-destination, and redelivery cases to resolve one reviewed subscriber-facing policy before sending, never change notification behavior implicitly on fallback or alter the selected card, preserve committed card IDs and idempotency keys, and include no subscriber, destination, schedule, message, configuration, or reading content in diagnostics.

- Document Telegram topic and direct-message-topic routing identifiers as part of the immutable delivery destination; use synthetic main-chat, forum-topic, direct-message-topic, missing-topic, deleted-topic, closed-topic, migrated-chat, configuration-change, repeated-worker, and transport-retry cases to resolve one reviewed destination before drawing or sending, never fall back silently to the parent chat or another topic, preserve committed card IDs and idempotency keys, and include no subscriber, chat, topic, message, configuration, or reading content in diagnostics.

- Document Telegram paid-broadcast options and per-message Star cost as an explicit delivery policy; use synthetic disabled, explicitly-enabled, missing-budget, budget-exhausted, duplicate-worker, partial-batch, transport-retry, cost-change, unsupported-destination, and fallback-to-standard-throughput cases to require a reviewed budget and immutable delivery scope before spending, never enable paid delivery implicitly or redraw cards on fallback, preserve committed card IDs and idempotency keys, and include no subscriber, payment, balance, destination, message, or reading content in diagnostics.

- Document Telegram `message_effect_id` as an optional immutable delivery attribute; use synthetic no-effect, approved-effect, unavailable-effect, unsupported-chat, configuration-change, queued-before-change, duplicate-worker, transport-retry, plain-delivery-fallback, and redelivery cases to resolve one reviewed effect policy before sending, never select effects dynamically from subscriber data or redraw the card when an effect fails, preserve committed card IDs and idempotency keys, and include no subscriber, effect, destination, message, configuration, or reading content in diagnostics.

- Document Telegram reply parameters as part of the immutable delivery destination; use synthetic standalone-message, approved-reply, missing-target, deleted-target, cross-chat-target, topic-mismatch, configuration-change, duplicate-worker, transport-retry, and standalone-fallback cases to resolve one reviewed reply policy before drawing or sending, never reply to a different message or expose quoted content implicitly, preserve committed card IDs and idempotency keys, and include no subscriber, chat, topic, target, message, configuration, or reading content in diagnostics.

- Document Telegram business-connection routing as part of the immutable delivery identity; use synthetic no-business-connection, approved-connection, unknown-connection, disabled-connection, wrong-owner, configuration-change, queued-before-change, duplicate-worker, transport-retry, and direct-bot-fallback cases to resolve one reviewed sender and destination before drawing or sending, never switch identities silently or expose business-message context, preserve committed card IDs and idempotency keys, and include no subscriber, business, connection, destination, message, configuration, or reading content in diagnostics.

- Document Telegram message and caption entity offsets using UTF-16 code-unit semantics before delivery; use synthetic ASCII, Cyrillic, emoji, combined-emoji, variation-selector, combining-mark, right-to-left, overlapping-entity, out-of-range-entity, and plain-text-fallback cases to validate one immutable rendered payload, never shift entities by Unicode code points or bytes, fall back only to reviewed content-equivalent plain text without redrawing the card, preserve committed card IDs and idempotency keys, and include no subscriber, entity, message, template, or reading content in diagnostics.

- Document Telegram media-presentation flags such as `show_caption_above_media` and `has_spoiler` as immutable delivery attributes; use synthetic caption-below, caption-above, spoiler-enabled, spoiler-disabled, unsupported-media, configuration-change, queued-before-change, duplicate-worker, transport-retry, and plain-delivery-fallback cases to resolve one reviewed presentation policy before sending, never change visibility implicitly on fallback or redraw the card, preserve committed card IDs and idempotency keys, and include no subscriber, media, destination, message, configuration, or reading content in diagnostics.

- Document upload filename, MIME type, and media content-type metadata as part of the reviewed delivery artifact; use synthetic safe-filename, missing-extension, mismatched-extension, mismatched-MIME, generic-binary-type, Unicode-name, path-like-name, oversized-name, duplicate-worker, and transport-retry cases to derive one non-sensitive normalized attachment identity without changing card bytes or delivery scope, never include subscriber data or local paths in filenames, preserve committed card IDs and idempotency keys, and include no subscriber, filename, path, media, message, or reading content in diagnostics.

- Document media dimensions, EXIF orientation, rotation, and aspect-ratio validation before card delivery; use synthetic portrait, landscape, square, rotated-90, mirrored-orientation, missing-dimensions, oversized-dimensions, mismatched-decoder-metadata, duplicate-worker, and transport-retry cases to normalize one reviewed visual artifact without changing the selected card or cropping meaning-bearing content silently, preserve committed card IDs and idempotency keys, and include no subscriber, filename, path, media, metadata, message, or reading content in diagnostics.

- Document cryptographic checksums for immutable card media and rendered delivery artifacts; use synthetic expected-digest, missing-digest, mismatched-digest, algorithm-version-change, transformed-image, metadata-only-change, cache-hit, duplicate-worker, transport-retry, and approved-regeneration cases to verify exact reviewed bytes before upload, never substitute or redraw a card on mismatch or use weak checksums as authority, preserve committed card IDs and idempotency keys, and include no subscriber, digest, filename, path, media, message, or reading content in diagnostics.

- Document Telegram `file_id` reuse against an immutable card-media identity; use synthetic valid-current-file-id, expired-file-id, wrong-card-file-id, wrong-bot-file-id, corrected-file-id, source-digest-change, cache-miss, duplicate-worker, transport-retry, and fresh-upload-fallback cases to reuse only a reviewed mapping from committed card version and digest to remote media reference, never trust a file ID by shape or substitute a different card silently, preserve committed card IDs and idempotency keys, and include no subscriber, file ID, digest, filename, path, media, message, or reading content in diagnostics.

- Document animated-versus-static media validation before card delivery; use synthetic expected-static, unexpected-animation, approved-animation, excessive-frame-count, excessive-duration, zero-duration, malformed-frame, decoder-disagreement, duplicate-worker, and transport-retry cases to deliver only the reviewed media form bound to the committed card version, never flatten, animate, substitute, or redraw a card silently, preserve card IDs, media digests, and idempotency keys, and include no subscriber, frame, filename, path, media, message, or reading content in diagnostics.

- Document stripping of unapproved embedded metadata from card media before delivery; use synthetic clean-image, EXIF-camera-data, GPS-tags, author-field, comment-field, ICC-profile, XMP-block, unknown-metadata-block, duplicate-worker, and transport-retry cases to produce one reviewed derivative whose visible card content and committed media identity remain unchanged, never retain location or creator metadata by default or alter color meaning silently, preserve card IDs, source and delivery digests, and idempotency keys, and include no subscriber, metadata value, filename, path, media, message, or reading content in diagnostics.

- Document generation and validation of card-media thumbnails or previews separately from the authoritative delivery artifact; use synthetic expected-preview, missing-preview, wrong-card-preview, stale-preview, cropped-meaningful-content, aspect-ratio-mismatch, digest-mismatch, duplicate-worker, transport-retry, and preview-not-supported cases to bind any optional preview to the committed card version without replacing or altering the full card image, never derive subscriber-specific preview content, preserve card IDs, source and preview digests, and idempotency keys, and include no subscriber, filename, path, media, message, or reading content in diagnostics.

- Document alpha-channel and transparency handling for card media before delivery; use synthetic fully-opaque, expected-transparent, unexpected-transparent, partially-transparent, hidden-RGB-data, premultiplied-alpha, unsupported-alpha-format, background-flattening-required, duplicate-worker, and transport-retry cases to preserve the reviewed visual artifact against one explicit background policy, never reveal hidden pixels or flatten, recolor, substitute, or redraw a card silently, preserve card IDs, source and delivery digests, and idempotency keys, and include no subscriber, pixel, filename, path, media, message, or reading content in diagnostics.

- Document lossy-compression and re-encoding limits for card media before delivery; use synthetic original-lossless, approved-JPEG-quality, excessive-compression, repeated-reencode, chroma-subsampling-change, banding, text-artifact, decoder-disagreement, duplicate-worker, and transport-retry cases to preserve legible symbols and the reviewed visual meaning under one explicit quality threshold, never silently recompress, sharpen, recolor, substitute, or redraw a card, preserve card IDs, source and delivery digests, and idempotency keys, and include no subscriber, quality value, filename, path, media, message, or reading content in diagnostics.

- Document image bit depth, channel layout, and palette handling before card delivery; use synthetic 8-bit-RGB, 8-bit-RGBA, 16-bit-RGB, grayscale, grayscale-alpha, indexed-palette, palette-with-transparency, unsupported-channel-count, decoder-disagreement, duplicate-worker, and transport-retry cases to convert only through one reviewed deterministic media profile without shifting visible symbolism or discarding meaningful detail silently, never substitute or redraw a card, preserve card IDs, source and delivery digests, and idempotency keys, and include no subscriber, pixel, palette, filename, path, media, message, or reading content in diagnostics.

- Document decoder resource limits for malformed or adversarial card media before delivery; use synthetic normal-image, excessive-pixel-count, decompression-bomb, deeply-nested-metadata, truncated-stream, malformed-chunk, oversized-dimension, excessive-frame-count, decoder-timeout, duplicate-worker, and transport-retry cases to stop processing under one reviewed byte, pixel, frame, memory, and time budget without selecting a different card, never bypass decoder limits or persist partial output, preserve committed card IDs and idempotency keys, and include no subscriber, resource value, filename, path, media, message, or reading content in diagnostics.

- Document visual-identity checks for card artwork using reviewed dimensions, cryptographic digests, and optional perceptual comparison; use synthetic exact-match, expected-derivative, wrong-card-artwork, duplicate-artwork-under-two-IDs, near-duplicate-crop, recolored-copy, mirrored-copy, threshold-boundary, duplicate-worker, and transport-retry cases to flag suspicious mappings without treating a perceptual hash as authority or changing the committed selection, never substitute or redraw a card automatically, preserve card IDs, versioned source digests, and idempotency keys, and include no subscriber, hash, filename, path, media, message, or reading content in diagnostics.

- Document deterministic downscaling and resampling for card media variants; use synthetic no-resize, proportional-downscale, prohibited-upscale, odd-dimension, text-heavy-artwork, thin-line-artwork, alpha-edge, approved-filter, unsupported-filter, duplicate-worker, and transport-retry cases to create only reviewed derivatives that retain legible symbols and the committed card meaning, never crop, sharpen, recolor, substitute, or redraw a card silently, preserve card IDs, source and derivative digests, algorithm version, and idempotency keys, and include no subscriber, dimension, filename, path, media, message, or reading content in diagnostics.

- Document the reviewed choice between sending card media as a Telegram photo or document; use synthetic photo-supported, document-required-for-lossless-bytes, oversized-photo, unsupported-photo-format, preview-available, caption-equivalent, wrong-mode-cache-entry, duplicate-worker, transport-retry, and explicit-fallback cases to preserve the committed card bytes and user-visible meaning under one deterministic mode policy, never switch modes merely to bypass validation or substitute, recompress, or redraw a card silently, preserve card IDs, source and delivery digests, and idempotency keys, and include no subscriber, file, mode, path, media, message, or reading content in diagnostics.

- Document Telegram caption length, entity-boundary, and truncation behavior for card deliveries; use synthetic short-caption, exact-limit, over-limit, UTF-16-boundary, emoji-boundary, entity-crosses-limit, multiline-caption, localized-caption, duplicate-worker, transport-retry, and explicit-no-caption-fallback cases to produce one reviewed complete caption without cutting formatting, card meaning, or safety text silently, never drop required text merely to force delivery or change the selected card, preserve card IDs and idempotency keys, and include no subscriber, caption, entity, locale, media, message, or reading content in diagnostics.

- Document deterministic color-space and transfer-function handling for card media before delivery; use synthetic tagged-sRGB, untagged-assumed-profile, Display-P3, CMYK, grayscale-gamma, embedded-ICC, conflicting-profile-tags, unsupported-profile, decoder-disagreement, duplicate-worker, and transport-retry cases to convert only through one reviewed versioned profile while preserving visible symbolism and contrast, never discard profiles, recolor, substitute, or redraw a card silently, preserve card IDs, source and delivery digests, and idempotency keys, and include no subscriber, profile bytes, filename, path, media, message, or reading content in diagnostics.

- Document reviewed safe areas, edge padding, and crop boundaries for card media variants; use synthetic full-bleed-artwork, padded-artwork, symbols-near-edge, text-near-edge, asymmetric-border, transparent-edge, thumbnail-crop, platform-preview-crop, duplicate-worker, and transport-retry cases to ensure optional derivatives retain every meaning-bearing symbol and label within one versioned content boundary, never crop, extend, mirror, substitute, or redraw a card silently, preserve card IDs, source and derivative digests, and idempotency keys, and include no subscriber, boundary geometry, filename, path, media, message, or reading content in diagnostics.

- Document Unicode normalization and directional-control handling for card captions before delivery; use synthetic NFC, NFD, mixed-normalization, combining-mark-boundary, zero-width-character, bidirectional-control, confusable-character, emoji-sequence, localized-caption, duplicate-worker, and transport-retry cases to preserve reviewed wording and entity offsets under one explicit text-normalization policy, never silently change card meaning, reorder safety text, or log the caption, preserve card IDs and idempotency keys, and include no subscriber, caption, code point, locale, entity, media, message, or reading content in diagnostics.

- Document caption accessibility for screen readers while preserving concise card meaning; use synthetic plain-caption, decorative-emoji, meaning-bearing-emoji, repeated-symbol, ambiguous-abbreviation, localized-caption, right-to-left-caption, entity-formatting, no-caption, duplicate-worker, and transport-retry cases to provide one reviewed text equivalent without narrating visual details that change the reading or exposing subscriber context, never replace required safety text or the selected card, preserve card IDs and idempotency keys, and include no subscriber, caption, accessibility label, locale, entity, media, message, or reading content in diagnostics.

- Document versioned localization and fallback for card captions without mixing incomplete translations; use synthetic requested-locale-present, requested-locale-missing, regional-fallback, default-fallback, stale-translation-version, partial-translation, mixed-language-caption, right-to-left-locale, duplicate-worker, transport-retry, and explicit-no-caption cases to select one complete reviewed text version while preserving card meaning and required safety wording, never machine-translate or combine fragments silently or change the selected card, preserve card IDs and idempotency keys, and include no subscriber, caption, locale, translation, entity, media, message, or reading content in diagnostics.

- Document safe escaping and parse-mode fallback for dynamic Telegram captions; use synthetic plain-text, Markdown-metacharacters, HTML-like-text, nested-formatting, Unicode-punctuation, user-supplied-label, over-limit-caption, malformed-entity, retry-with-plain-text, and duplicate-send cases to preserve the intended visible wording under one reviewed caption policy, never execute markup, expose private prompts, or resend media after an ambiguous delivery result, keep publication idempotent, and exclude user, chat, reading, prompt, file, message, and delivery identifiers from routine logs.

- Document accessible reading order for a published card image, caption, and action buttons; use synthetic image-with-caption, caption-only-fallback, localized-caption, long-caption, inline-keyboard, no-buttons, screen-reader-navigation, delayed-media, duplicate-update, and retry cases to present the card name and essential interpretation before optional actions under one reviewed structure, never rely on image-only text, expose private prompts, or resend after an ambiguous delivery result, keep publication idempotent, and exclude user, chat, reading, prompt, file, message, accessibility-setting, and delivery identifiers from routine logs.

- Document concise, localized action-button labels and confirmation boundaries for card publications; use synthetic draw-again, share-result, view-meaning, close, localized-label, long-translation, duplicate-button, stale-button, delayed-callback, and retry cases to expose one unambiguous action per control under a reviewed layout, require confirmation for any action that could replace or republish a reading, never encode private prompts or user data in callback text or repeat delivery after an ambiguous result, keep callbacks idempotent, and exclude user, chat, reading, prompt, button, callback, message, and delivery identifiers from routine logs.

- Document expiry and rejection of stale action-button callbacks after a newer card reading replaces the visible state; use synthetic current-reading, previous-reading, duplicate-callback, delayed-callback, callback-after-close, callback-after-redraw, callback-from-forwarded-message, missing-state, concurrent-taps, and retry cases to apply an action only to the exact authoritative reading version under one reviewed policy, never mutate or republish a newer reading from an older button or expose private prompts in callback data, keep responses idempotent, and exclude user, chat, reading, prompt, button, callback, message, and delivery identifiers from routine logs.

- Document prompt callback acknowledgement and bounded processing time for Telegram action buttons; use synthetic immediate-success, slow-render, duplicate-tap, delayed-callback, expired-callback, callback-after-redraw, worker-restart, transient-error, nonretryable-error, and ambiguous-send cases to acknowledge once within a reviewed deadline and complete at most one authoritative action, never leave an indefinite client spinner, expose private prompts in callback responses, or republish media after an uncertain result, keep callbacks idempotent, and exclude user, chat, reading, prompt, button, callback, timing, message, and delivery identifiers from routine logs.

- Document a compact versioned schema and strict size limit for Telegram button `callback_data`; use synthetic current-version, previous-supported-version, unknown-version, missing-field, extra-field, oversized-payload, malformed-encoding, tampered-value, stale-reading-version, and duplicate-callback cases to resolve only one reviewed server-side action reference without embedding private prompts or user data, never infer missing values, execute unknown versions, or mutate a newer reading from an older payload, keep callbacks idempotent, and exclude user, chat, reading, prompt, button, callback, message, and delivery identifiers from routine logs.

- Document authoritative ordering and deduplication of Telegram webhook updates by `update_id` without assuming contiguous delivery; use synthetic increasing-ids, duplicate-id, delayed-lower-id, skipped-id, restart-from-checkpoint, parallel-workers, malformed-update, unsupported-update, callback-before-message-state, and retry cases to process each supported update at most once under one reviewed durable checkpoint policy, never discard a valid newer update solely because an earlier ID is absent or replay a published reading after ambiguous completion, keep handlers idempotent, and exclude user, chat, reading, prompt, update, message, callback, and delivery identifiers from routine logs.

- Document bounded handling of repeatedly failing or unsupported Telegram webhook updates without blocking newer updates; use synthetic malformed-update, unsupported-update-type, deterministic-handler-failure, transient-handler-failure, repeated-delivery, newer-valid-update, worker-restart, checkpoint-before-failure, checkpoint-after-quarantine, and manual-review cases to isolate only a minimal non-sensitive failure reference after one reviewed retry budget, never store private message payloads in a dead-letter record, skip an update silently, or replay published readings, keep checkpoint advancement and handlers idempotent, and exclude user, chat, reading, prompt, update, message, callback, failure-payload, and delivery identifiers from routine logs.

- Document graceful webhook-worker shutdown and draining during deployment or maintenance; use synthetic idle-worker, one-in-flight-update, multiple-in-flight-updates, callback-in-flight, media-send-in-flight, deadline-reached, worker-crash-during-drain, duplicate-redelivery, replacement-worker-started, and restart-from-checkpoint cases to stop admission, complete or safely abandon each update under one reviewed deadline, and resume from durable idempotency state, never acknowledge unfinished work as complete, publish a reading twice, or persist private payloads in shutdown logs, and exclude user, chat, reading, prompt, update, message, callback, worker, and delivery identifiers from routine logs.

- Document HTTP request-method and body-size boundaries for the Telegram webhook before JSON parsing; use synthetic valid-POST, GET-request, PUT-request, empty-body, exact-size-boundary, oversized-body, declared-length-mismatch, chunked-body, unsupported-content-type, authenticated-malformed-body, and retry cases to accept only one reviewed bounded POST shape with the configured secret-token policy, never parse or log oversized or unsupported payloads, fall back to query parameters, or acknowledge unfinished work as complete, keep update handling idempotent, and exclude user, chat, reading, prompt, update, message, headers, body, and delivery identifiers from routine logs.

- Document trusted reverse-proxy boundaries for Telegram webhook requests without treating client network metadata as identity; use synthetic direct-request, single-approved-proxy, multiple-approved-proxies, untrusted-forwarded-header, conflicting-forwarded-chain, missing-forwarded-header, proxy-restart, secret-token-valid, secret-token-invalid, and retry cases to derive transport diagnostics only from one reviewed proxy configuration while authenticating by the configured webhook secret policy, never allow forwarded headers to bypass authentication, rate-limit unrelated users by a shared proxy address, or log precise client addresses, keep update handling idempotent, and exclude user, chat, reading, prompt, update, message, header, network, and delivery identifiers from routine logs.

- Document TLS certificate renewal and rotation for the Telegram webhook endpoint; use synthetic current-certificate, renewed-same-key, renewed-new-key, overlap-window, expired-certificate, not-yet-valid-certificate, incomplete-chain, hostname-mismatch, proxy-certificate-change, failed-deployment, and rollback cases to keep one reviewed valid public chain active throughout rotation, never disable certificate verification, expose private keys, accept hostname mismatch, or acknowledge updates through an unverified endpoint, preserve webhook idempotency across reconnects, and exclude user, chat, reading, prompt, update, certificate, key, hostname, network, and delivery identifiers from routine logs.

- Document separate liveness and readiness endpoints for webhook deployments without consuming or simulating Telegram updates; use synthetic process-live, dependency-ready, dependency-degraded, startup-not-ready, shutdown-not-ready, stale-worker, queue-backlog, database-unavailable, repeated-probe, and unauthorized-detail-request cases to expose only one reviewed coarse status for orchestration, never include webhook secrets, bot tokens, prompts, readings, user data, update payloads, or treat a successful probe as update acknowledgement, keep probes side-effect free and bounded, and exclude user, chat, reading, prompt, update, message, dependency, network, and delivery identifiers from routine logs.

- Document rotation of the Telegram webhook secret token with a bounded overlap window; use synthetic current-secret, next-secret-staged, overlap-active, old-secret-during-overlap, old-secret-after-cutover, next-secret-before-activation, invalid-secret, duplicate-update-across-cutover, failed-deployment, rollback, and delayed-retry cases to authenticate each request against one reviewed rotation state before update handling, never log either secret, accept an unbounded overlap, use source addresses as authentication, or acknowledge an unauthenticated update, preserve webhook idempotency across rotation, and exclude user, chat, reading, prompt, update, message, secret, header, network, and delivery identifiers from routine logs.

- Document periodic `getWebhookInfo` configuration-drift checks without exposing operational secrets; use synthetic expected-url, unexpected-url, expected-certificate-state, unexpected-certificate-state, expected-max-connections, changed-max-connections, allowed-updates-drift, pending-update-growth, last-error-present, transient-API-failure, and repeated-check cases to compare only reviewed non-sensitive settings and raise one bounded maintenance signal, never log the webhook URL path, secret token, certificate contents, Telegram error payloads, user data, or automatically overwrite configuration from an unauthenticated observation, keep checks side-effect free, and exclude user, chat, reading, prompt, update, message, secret, URL, certificate, network, and delivery identifiers from routine logs.

- Document blue-green or rolling webhook deployment cutover with bounded draining of the previous worker set; use synthetic old-version-active, new-version-not-ready, new-version-ready, cutover-started, in-flight-update, duplicate-delivery-across-versions, old-worker-draining, drain-timeout, rollback, delayed-retry, and cutover-complete cases to keep one reviewed webhook configuration and idempotent update ledger authoritative throughout deployment, never acknowledge before durable acceptance, run two independent side-effect paths, discard in-flight updates, or expose deployment details through user responses, and exclude user, chat, reading, prompt, update, message, version, worker, network, and delivery identifiers from routine logs.

- Document safe use of Telegram `drop_pending_updates` during explicit recovery or environment reset procedures; use synthetic normal-deploy, accidental-flag, approved-reset, unapproved-reset, empty-queue, nonempty-queue, queue-size-unknown, reset-during-in-flight-update, duplicate-command, failed-setWebhook, rollback, and post-reset-check cases to require one reviewed operator decision and recorded coarse reason before intentionally discarding pending delivery, never enable the flag for routine deployment, hide data loss, expose update contents, or assume dropped updates were processed, preserve idempotency for accepted work, and exclude user, chat, reading, prompt, update, message, operator, queue, network, and delivery identifiers from routine logs.

- Document HTTP keep-alive, connection reuse, and idle-timeout behavior for Telegram webhook delivery; use synthetic fresh-connection, reused-connection, idle-timeout, peer-close, half-closed-connection, request-after-timeout, concurrent-requests, slow-client, proxy-reuse, deployment-drain, duplicate-retry, and clean-shutdown cases to authenticate and process each request independently under one reviewed connection policy, never bind authentication or idempotency state to a TCP connection, acknowledge an incomplete request, hold resources without bounds, or log connection-level identifiers, preserve update idempotency across reconnects, and exclude user, chat, reading, prompt, update, message, connection, proxy, network, and delivery identifiers from routine logs.

- Document reverse-proxy request buffering and streaming boundaries for Telegram webhook delivery; use synthetic buffering-enabled, buffering-disabled, small-complete-body, body-at-limit, slow-stream, truncated-stream, client-disconnect, proxy-disk-spill, upstream-timeout, concurrent-requests, duplicate-retry, and clean-shutdown cases to authenticate only after reviewed headers are available and process only a complete bounded body, never acknowledge partial content, parse while limits remain unknown, retain request bodies in reusable proxy storage longer than required, or expose buffered payloads in diagnostics, preserve update idempotency across retries, and exclude user, chat, reading, prompt, update, message, body, proxy, network, and delivery identifiers from routine logs.

- Document HTTP/2 stream lifecycle and downgrade behavior for Telegram webhook delivery through supported proxies; use synthetic HTTP2-request, concurrent-streams, stream-reset-before-body, stream-reset-after-body, GOAWAY-before-request, GOAWAY-after-acceptance, flow-control-stall, header-compression-error, HTTP1-downgrade, duplicate-retry, deployment-drain, and clean-shutdown cases to authenticate and process each complete request independently under one reviewed protocol policy, never share authentication or idempotency state between streams, acknowledge partial content, retry side effects from transport state alone, or log stream identifiers, preserve update idempotency across reconnects and downgrades, and exclude user, chat, reading, prompt, update, message, stream, proxy, network, and delivery identifiers from routine logs.

- Document Telegram webhook request `Content-Encoding` handling and explicit rejection of unsupported compressed bodies; use synthetic identity-encoding, missing-header, gzip-body, deflate-body, multiple-encodings, unknown-encoding, compressed-expansion, truncated-compressed-body, proxy-decompressed-body-with-stale-header, duplicate-retry, and clean-shutdown cases to accept only the reviewed uncompressed bounded JSON contract unless compression is explicitly supported end to end, never guess an encoding, parse partially decoded data, bypass body-size limits, acknowledge a rejected body, or expose compressed bytes in diagnostics, preserve update idempotency across retries, and exclude user, chat, reading, prompt, update, message, encoding, body, proxy, network, and delivery identifiers from routine logs.

- Document strict Telegram webhook `Content-Type` media type and parameter validation; use synthetic application-json, application-json-with-utf8-charset, uppercase-media-type, extra-benign-parameter, wrong-charset, text-json, text-plain, missing-header, duplicate-conflicting-header, malformed-parameter, bounded-valid-body, and duplicate-retry cases to accept only the reviewed JSON media contract before parsing, never sniff content types, guess a charset, accept conflicting headers, acknowledge a rejected request, or expose bodies in diagnostics, preserve update idempotency across retries, and exclude user, chat, reading, prompt, update, message, media-type, header, body, network, and delivery identifiers from routine logs.

- Document `Transfer-Encoding` and `Content-Length` ambiguity rejection for Telegram webhook requests; use synthetic content-length-only, valid-chunked-if-supported, both-headers-present, duplicate-content-length-same, duplicate-content-length-conflict, unsupported-transfer-coding, malformed-chunk-size, truncated-final-chunk, extra-bytes-after-body, proxy-normalized-request, duplicate-retry, and clean-shutdown cases to accept only one reviewed unambiguous bounded body framing contract, never guess message boundaries, prefer one conflicting header silently, parse partial or surplus bytes, acknowledge a rejected request, or expose body data in diagnostics, preserve update idempotency across retries, and exclude user, chat, reading, prompt, update, message, framing, header, body, proxy, network, and delivery identifiers from routine logs.

### `Expect: 100-continue` handling

For webhook requests that use `Expect: 100-continue`, apply authentication and header-level size checks before accepting the body when the server stack permits it. Treat the interim response only as transport negotiation, enforce a bounded body timeout, and acknowledge a Telegram update only after the complete request has passed normal validation.

### HTTP request-target validation

Accept the webhook only in the reviewed origin-form path expected by the deployment. Reject absolute-form, authority-form, asterisk-form, unexpected query components, and path-normalization ambiguities before update parsing; do not redirect or acknowledge them, and keep diagnostics free of user-controlled target values.

### HTTP/3 early-data replay protection

Reject webhook requests delivered as TLS early data or HTTP `0-RTT` unless the deployment has an explicitly reviewed replay-safe policy. A replayed request must not generate another reading or consume quota; preserve update idempotency across protocol fallback and never treat transport acceptance as Telegram update acknowledgement.

### Webhook method allowlist

Accept only the configured webhook delivery method, normally `POST`, and reject `GET`, `HEAD`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, and `TRACE` without parsing update data. Return a bounded method error without redirecting, creating a reading, consuming quota, or reflecting user-controlled headers in the response.

### Webhook host validation

Validate the effective `Host` against a fixed deployment allowlist before reading the webhook body. Trust `Forwarded` or `X-Forwarded-Host` only from reviewed proxies, reject duplicates and conflicting values, and never use an untrusted host to build redirects, links, cache keys, or Telegram acknowledgements.

### Hop-by-hop header sanitation

At each trusted proxy boundary, remove or reject hop-by-hop fields named by `Connection`, including unreviewed `Keep-Alive`, `Proxy-Connection`, `TE`, `Trailer`, and `Upgrade` combinations. Do not forward conflicting framing hints to the application, parse update data from trailers, or acknowledge a request whose effective header set is ambiguous.

### HTTP/2 pseudo-header validation

For HTTP/2 webhook delivery, require one well-formed `:method`, `:scheme`, `:authority`, and `:path` set in the correct position, consistent with the reviewed endpoint. Reject duplicates, forbidden connection fields, authority/Host conflicts, and unexpected protocol forms before reading update data or acknowledging Telegram.

### HTTP/3 QPACK limits

Apply bounded QPACK table, blocked-stream, header-count, and decoded-size limits before processing an HTTP/3 webhook request. Reject decompression errors, excessive dynamic references, duplicate security fields, and header expansion beyond the reviewed budget without parsing the update body or acknowledging Telegram.

### PROXY protocol trust boundary

Accept PROXY protocol v1 or v2 metadata only from explicitly configured load balancers and before the HTTP parser starts. Reject malformed, duplicated, or unexpected headers, never trust advertised client addresses for authentication, and do not expose source addresses in routine logs or Telegram responses.

### Mutual-TLS trust boundary

If mutual TLS is enabled for webhook ingress, validate the client certificate chain, intended usage, trusted issuer, validity window, and revocation policy at the terminating edge. Forward only a signed, bounded verification result from reviewed proxies; never trust a user-supplied certificate header or expose certificate details in logs.

### JSON structural limits

Before mapping a Telegram update, enforce bounded JSON depth, object-member count, array length, string size, and numeric range, and require the documented top-level object shape. Reject duplicate members and malformed surrogate pairs without partial processing, quota use, reading generation, or sensitive payload logging.

## Transport check — TLS SNI and Host consistency

At the TLS edge, map Server Name Indication to an allowlisted webhook host and require the forwarded authority or `Host` value to resolve to the same canonical route. Reject missing, conflicting, or unrecognized names before parsing a Telegram update, never use SNI as application identity or authorization, and keep names and request details out of routine diagnostics.

## Transport check — TLS ALPN negotiation

At the webhook edge, allow only reviewed application protocols advertised through ALPN and route each negotiated protocol to a parser with matching framing rules. Reject absent, unknown, or downgraded negotiation before reading a Telegram payload, never infer application authorization from ALPN, and record only a normalized protocol outcome without request or client identifiers.

## Transport check — certificate revocation status

At the webhook TLS terminator, define a bounded certificate-revocation policy using stapled OCSP or another reviewed mechanism, including explicit behavior for revoked, stale, malformed, missing, and temporarily unavailable status. Reject confirmed revocation, avoid unbounded network checks on the request path, never treat revocation status as application authorization, and keep certificate details out of routine logs.

## Transport check — TLS cipher-suite policy

At the webhook edge, allow only reviewed cipher suites and protocol versions that provide authenticated encryption and supported key exchange. Reject legacy, null, export, or unexpectedly downgraded negotiation before reading a Telegram payload, keep the policy consistent across replicas, and record only the normalized protocol and policy outcome without client or certificate identifiers.

## Transport check — TLS session resumption

At the webhook edge, resume TLS sessions only under the current protocol, cipher, certificate, host, and reviewed ticket-key policy. Bound ticket lifetime and rotation, reject cross-host, expired, malformed, or policy-stale tickets, require normal Telegram request authentication after resumption, and record only a normalized resumed-or-full-handshake outcome without ticket or client identifiers.

## Transport check — TLS renegotiation policy

Disable legacy TLS renegotiation and reject unexpected post-handshake attempts at the webhook edge. A connection must retain the protocol, cipher, certificate, host, and authorization context established by its reviewed handshake; require a fresh connection when policy changes, apply bounded timeouts, and record only a normalized rejection outcome without client, certificate, or request identifiers.

## Transport check — certificate transparency

For publicly trusted webhook certificates, define how the TLS edge verifies required Certificate Transparency evidence during issuance or deployment checks. Reject missing, malformed, untrusted, or policy-stale proofs before activating a certificate, avoid per-request public-log lookups, require normal Telegram request authentication, and keep certificate, log, host, and client identifiers out of routine diagnostics.

## Transport check — TLS compression policy

Disable TLS-level compression at the webhook edge and reject any unexpected attempt to negotiate it. Keep payload compression governed separately by the reviewed HTTP policy, with bounded decompression and size limits; require normal Telegram request authentication regardless of transport settings, and record only a normalized policy outcome without client, certificate, request, or payload identifiers.

## Transport check — certificate rotation

Rotate webhook TLS certificates with an overlap window that validates the new chain, host names, key usage, validity period, revocation status, and deployment consistency before activation. Keep the prior certificate available only for bounded rollback, remove expired material from every replica, require normal Telegram request authentication throughout, and exclude certificate, key, host, client, and request identifiers from routine diagnostics.

## Transport check — TLS private-key permissions

Store webhook TLS private keys with least-privilege ownership and file or secret-store permissions, exposing them only to the terminating process and reviewed rotation path. Verify startup fails safely on missing, overly broad, malformed, or mismatched key material, prevent keys from entering images, backups, crash reports, or logs, and require normal Telegram request authentication independently of certificate possession.

## Transport check — TLS key logging

Disable TLS session-key logging in production webhook processes, libraries, containers, and diagnostic startup paths. Fail deployment checks when key-log destinations or debugging hooks are unexpectedly enabled, keep development fixtures synthetic and isolated, require normal Telegram request authentication independently of transport secrecy, and prevent secrets, paths, client identifiers, certificate details, and request metadata from entering logs or artifacts.

## Transport check — certificate-chain order

Validate that the webhook TLS deployment presents the leaf certificate first, followed by the required intermediate certificates without duplicates, unrelated roots, loops, or missing issuers. Check host names, key usage, validity, signatures, and trust path before activation, keep rollback bounded, require normal Telegram request authentication, and exclude certificate, host, client, and request identifiers from routine diagnostics.

## Post-handshake TLS authentication

Keep TLS post-handshake client authentication disabled unless a deployment has an explicitly reviewed need for it. Unexpected post-handshake `CertificateRequest` messages should terminate the connection with a bounded diagnostic, and certificate renegotiation must never substitute for Telegram request authentication. This keeps the transport policy predictable across proxies and hosting providers.

## Certificate name-constraints validation

TLS certificate validation must honor permitted and excluded name constraints throughout the verified chain, including constraints applied by private or enterprise roots. Reject a chain when the Telegram webhook hostname falls outside the allowed namespace, and record only a bounded validation category. Do not bypass this check through alternate hostnames, proxy routing, or cached sessions.

## Request charset handling

Accept webhook JSON only when the media type is `application/json` and the payload decodes as strict UTF-8. Reject conflicting, unsupported, or malformed charset declarations before parsing, cap the body size first, and return a bounded client error without echoing payload bytes. Character-decoding failures must not trigger retries that bypass Telegram request authentication or duplicate a reading.

## Response header injection prevention

Construct response status, headers, redirects, and diagnostic identifiers only from fixed application values or strictly validated tokens. Reject carriage returns, line feeds, and other control characters before any value reaches an HTTP header, and never reflect Telegram payload text in header fields. A validation failure should return a bounded error without changing reading state or triggering duplicate delivery.

## HTTP trailer policy

Reject HTTP trailer fields by default on webhook requests unless a specific deployment has an explicit, reviewed need for an allowlisted field. Do not let trailers override content length, transfer metadata, authentication headers, host information, or any value already processed from the header block. Unexpected trailers should produce a bounded client error without parsing the body twice or changing reading state.

## Response MIME-sniffing prevention

Return explicit media types for every webhook response and include `X-Content-Type-Options: nosniff` on any response that might pass through a browser-facing proxy. Keep error bodies plain, bounded, and free of reflected Telegram content, and never rely on content sniffing to choose a parser. Header generation must use fixed application values so malformed input cannot change response interpretation.

## TRACE and CONNECT method policy

Reject HTTP `TRACE` and `CONNECT` at the outermost proxy and application boundary, including alternate casing or method-override attempts. Do not echo request headers or establish tunnels, and return a bounded method error without parsing the webhook body. Rejected methods must not reach Telegram authentication, create a reading, or influence retry and delivery state.

## Response-header disclosure

Keep webhook response headers minimal and generated from fixed application configuration. Avoid detailed `Server`, framework, runtime, internal host, or build-path values; let the trusted edge generate standards-required transport metadata such as `Date` where practical. Diagnostic correlation IDs should be opaque and bounded, and must not encode Telegram identifiers, reading content, timestamps precise enough for tracking, or secrets.

## HTTP request-smuggling prevention

Configure the edge proxy and application server to agree on a single request-framing policy. Reject requests containing conflicting or repeated `Content-Length`, ambiguous `Transfer-Encoding`, obsolete line folding, or TE/CL combinations before Telegram authentication or body parsing. Close the affected connection with a bounded error and never reuse leftover bytes for a second webhook request.

## Webhook response caching policy

Return `Cache-Control: no-store` on webhook responses and operational error pages so intermediaries do not retain acknowledgements, diagnostics, or timing-dependent results. Avoid validators and cache keys derived from Telegram identifiers or reading content, and keep any legacy `Pragma` handling consistent at the edge. Caching behavior must never suppress a required retry or replay a prior response to a different request.

## Webhook CORS policy

Telegram webhook endpoints are server-to-server interfaces and should not enable browser cross-origin access by default. Omit `Access-Control-Allow-Origin` and related credential headers unless a separately reviewed browser endpoint requires them, reject unexpected preflight requests with a bounded method response, and never reflect an arbitrary Origin. CORS handling must not bypass Telegram authentication or create a reading.

## Webhook content-digest handling

Do not require a `Content-Digest` header from Telegram unless the delivery contract explicitly introduces one. If a trusted proxy adds a digest, verify the supported algorithm over the exact received representation before parsing, reject malformed or duplicate digest fields with a bounded response, and avoid logging body-derived values. Digest validation supplements transport and Telegram authentication; it must never create or replay a reading on its own.

## Misdirected-request handling

If the webhook host or TLS routing context does not match the configured public endpoint, return a bounded `421 Misdirected Request` response before reading or parsing the Telegram payload. Do not redirect the request, retry it internally, or reveal alternate hostnames, certificates, tokens, or routing details. Host validation supplements Telegram authentication and must not create, advance, or replay a reading.

## Early-data rejection

Reject webhook requests received as TLS early data with `425 Too Early` unless the complete delivery path explicitly guarantees replay-safe processing. Do not parse the Telegram payload, reserve a reading, or write idempotency state before the request is replayed over a confirmed connection. Keep the response bounded and free of tokens, request contents, routing details, or alternate endpoints.

## Informational-response handling

The webhook service should not emit `103 Early Hints` or other unsolicited informational responses before authenticating and processing a Telegram request. Proxies must ignore upstream hint metadata for application state and must not preload alternate endpoints, assets, or user-specific resources from webhook traffic. Only the final response may affect delivery acknowledgement, and no informational response may reserve, create, or replay a reading.

## Client-Hints policy

Webhook responses should not advertise `Accept-CH`, `Critical-CH`, or related browser Client Hints because Telegram delivery is a server-to-server flow. Ignore unsolicited hint headers for authentication, routing, personalization, and idempotency, and avoid varying caches or logs on device-derived values. A hint must never reserve, create, advance, or replay a reading.

## Proxy-Status handling

Treat `Proxy-Status` as untrusted diagnostic metadata rather than an authentication, routing, or retry signal. Strip or replace inbound values at the trusted edge, emit only bounded internal error classes when operationally needed, and avoid exposing proxy names, IP addresses, tokens, or upstream topology. Proxy diagnostics must never reserve, create, advance, or replay a reading.

## Content-Location policy

Webhook responses should omit `Content-Location` because delivery acknowledgements do not represent retrievable reading resources. Ignore inbound values for authentication, routing, cache keys, and idempotency, and never expose an internal reading URL, user identifier, token, or alternate webhook endpoint through this header. Header handling must not reserve, create, advance, or replay a reading.

## Retry-After validation

Emit `Retry-After` only for intentional, bounded service throttling and prefer a validated delay value over an untrusted forwarded header. Clamp delays to the documented retry window, avoid absolute dates when clock skew would be ambiguous, and never include queue depth, internal timing, tokens, or request details. A retry response must not reserve, create, advance, or replay a reading before Telegram retries.

## Server-Timing policy

Webhook responses should omit `Server-Timing` by default because granular processing durations can reveal internal stages and load. If aggregate timing is required for controlled diagnostics, expose only coarse, allowlisted metric names at the trusted edge and never include reading IDs, tokens, queue depths, hostnames, or user-derived values. Timing metadata must not affect authentication, idempotency, retries, or reading creation.

## Age-header handling

Webhook acknowledgements should not rely on or emit an `Age` header because authenticated Telegram deliveries are not reusable cached representations. Strip untrusted inbound values at the edge, and treat any unexpected response age as a cache-configuration fault rather than evidence of successful processing. Age metadata must not affect authentication, idempotency, retries, or the creation and replay of readings.

## Trailer-header policy

Webhook requests and responses should not use HTTP trailer fields unless the entire trusted delivery path explicitly supports an allowlisted diagnostic use. Reject forbidden or security-sensitive trailer names, do not move authentication or digest decisions into late trailers, and cap declaration and value sizes before reading the body. Trailers must not alter idempotency, reserve a reading, or trigger creation after the main message has been processed.

## Warning-header handling

Webhook requests and acknowledgements should not rely on the deprecated HTTP `Warning` header for authentication, freshness, retry, or cache decisions. Strip untrusted inbound values at the edge and express controlled operational status through documented response codes and bounded internal telemetry instead. Warning metadata must not expose hostnames, tokens, reading identifiers, or trigger creation, advancement, or replay.

## Via-header handling

Treat inbound HTTP `Via` values as untrusted transport metadata rather than authentication, client identity, or routing authority. Replace or strip them at trusted boundaries, emit only the minimum pseudonymous hop information required for controlled diagnostics, and avoid revealing internal hostnames, products, or topology. Via metadata must not affect idempotency, retries, or the creation, advancement, and replay of readings.

## Alt-Svc policy

Webhook responses should omit `Alt-Svc` unless an alternate service is deliberately configured and reviewed. Ignore inbound `Alt-Svc` values, never derive callback hosts, ports, or protocols from them, and keep authentication, replay protection, idempotency, and card delivery bound to the configured endpoint. If alternate routing is enabled later, document its lifetime, rollback path, and synthetic verification cases without logging subscriber data.

## Network Error Logging policy

Webhook and bot-facing responses should omit `NEL`, `Report-To`, and `Reporting-Endpoints` unless a reviewed diagnostics service is deliberately enabled. Never send subscriber identifiers, message contents, callback tokens, or request bodies to a reporting collector, and keep delivery behavior independent of reporting success. If enabled later, use a same-owner endpoint, short retention, bounded sampling, a documented rollback path, and synthetic verification traffic only.

## Cross-domain policy header

Public bot and webhook responses should send `X-Permitted-Cross-Domain-Policies: none` where the hosting stack supports it. Do not publish a permissive legacy cross-domain policy file or let such a file influence webhook authentication, callback routing, replay protection, or card delivery. If a reviewed legacy integration is ever required, document its exact scope, owner, expiry, rollback path, and synthetic verification cases.

## Cache-Status policy

Treat `Cache-Status` as optional infrastructure diagnostics rather than an authorization or delivery signal. If emitted, keep entries bounded and free of subscriber identifiers, callback tokens, message content, internal hostnames, or cache-key material, and never vary tarot-card selection or idempotency behavior from the header. Synthetic verification should confirm that missing, repeated, and intermediary-added values do not affect webhook processing.

## HTTP Priority policy

Treat inbound `Priority` values as transport hints only; they must not affect webhook authentication, replay protection, idempotency, card selection, or subscriber ordering. If the service emits a priority hint, use a small reviewed set for response delivery and never encode subscriber status, message content, callback tokens, or internal queue state in the header. Missing, malformed, repeated, and intermediary-rewritten values should be covered by synthetic tests.

## Sec-Purpose request policy

Treat `Sec-Purpose` and legacy `Purpose` values as navigation hints only, never as authorization, replay, or subscriber identity signals. Prefetch, preview, or speculative requests must not trigger card delivery, consume a daily draw, mutate idempotency state, or enqueue notifications. Missing, malformed, repeated, and intermediary-rewritten values should follow the same authenticated webhook path, with synthetic tests that contain no subscriber data.

## Content-Disposition policy

Webhook acknowledgments and ordinary bot-facing responses should not use `Content-Disposition: attachment`. If a reviewed export endpoint is added, use a fixed safe disposition, a generated non-personal filename, explicit media type, and length limits without reflecting query values, subscriber names, card text, or callback data into header parameters. Missing, malformed, duplicated, and encoded filename values should be covered with synthetic tests and must not affect card delivery.
