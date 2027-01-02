# Public Demo Notes

Use this note when preparing a public demo of the repository.

## Demo Goals

- Use the [Telegram message examples](../bot/telegram-message-examples.md) to illustrate the intended subscription, daily card, and unsubscribe behavior. The [workflow scaffold](../n8n/workflow-notes.md) is inactive and not connected end to end; a connected walkthrough must verify subscriber state and the actual delivery result with an isolated test recipient before claiming either feature works. Keep the entertainment disclaimer visible.
- For an unsubscribe walkthrough, use a fresh isolated demo database, disable only the synthetic subscriber, and inspect its active flag without reloading the seed. The seed reactivates the sample subscriber and preserves previous delivery rows; distinguish stored history from a new send. Refer to the [SQL examples](../sql/003_queries.md#disable-subscriber) and mark delivery filtering unverified until the connected workflow is tested.
- Explain the automation flow.
- Keep scheduling behavior understandable.
- Use demo values only.
- Keep privacy notes visible.

## Before Sharing

- Check that the README is current.
- Check that examples are generic.
- Check that screenshots do not reveal private chats.
- Check that disclaimer notes are visible.
