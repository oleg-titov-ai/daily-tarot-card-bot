# 🔐 Security Notes

This repository is a public-safe demo / portfolio version of a Telegram tarot bot.

It must never contain real bot credentials, private user identifiers, webhook URLs, or personal user data.

---

## 🚫 Never Commit

Do not commit:

- Telegram bot token
- real Telegram `chat_id` values
- real Telegram `user_id` values
- real `.env` files
- n8n credentials
- production webhook URLs
- PostgreSQL passwords
- PostgreSQL connection strings with passwords
- private user messages
- database backups

---

## ✅ Safe Public Placeholders

Use placeholders like:

```text
DEMO_TELEGRAM_BOT_TOKEN
DEMO_CHAT_ID
DEMO_USER_ID
https://n8n.example.com/webhook/daily-tarot
CHANGE_ME_LOCALLY
```

---

## ✅ Safe Public Data

Safe to publish:

- demo tarot cards;
- card image URLs with verified public-use rights (public accessibility alone does not establish permission to redistribute an image);
- fake users;
- fake delivery history;
- placeholder webhook URLs;
- screenshots with private values hidden.

---

## 🧪 Before Making Repository Public

Search for:

```text
token
secret
password
credential
chat_id
user_id
webhook
.env
postgres
telegram
n8n
```

Also manually inspect screenshots before uploading them.

Confirm demo delivery-history examples use synthetic user identifiers and timestamps that cannot be mistaken for real subscriber activity.

Confirm card-image examples do not embed user-specific filenames, URLs, or private storage paths.

Inspect image metadata and filenames before publication so local usernames or creation paths are not exposed accidentally.

Confirm demo timestamps are clearly synthetic or generic and do not reveal actual subscriber activity windows.

The [demo schema](../sql/001_schema.sql) allows free-text `caption` and `error_message` in delivery history. Treat both as potentially sensitive in a connected deployment: review them separately from user IDs and dates, and use synthetic errors for public examples. For the current portfolio revision, publish the sanitized [workflow placeholder](../n8n/workflow-placeholder.json), not runtime execution snapshots, pinned input data, or provider error responses.

Confirm replacement card images are reviewed for embedded metadata before they are added to portfolio screenshots.

Confirm portfolio asset bundles contain only the card images referenced by the documented demo dataset.

Record the public source or license note for any externally sourced demo image before including it in the repository.

---

## 🧯 If a Secret Was Committed

If a real token, webhook URL, API key, or password was committed:

1. Revoke or rotate it immediately.
2. Replace it locally.
3. Remove it from repository files.
4. Treat the old secret as compromised.

Deleting the file from GitHub history is not enough.
