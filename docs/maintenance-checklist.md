# Maintenance checklist

The checked-in [workflow placeholder](../n8n/workflow-placeholder.json) is inactive and has no node connections; the scheduling and delivery checks below are pending acceptance criteria for a connected synthetic demo, not recorded test results. Before connecting it, review the [workflow notes](../n8n/workflow-notes.md), verify the absence of real Telegram identifiers and keep any test destinations isolated.

Verify the configured timezone and daylight-saving behavior before enabling scheduled delivery in a new environment.

Test one scheduled run with an unavailable image to confirm the fallback message is delivered only once.

Confirm a paused or unsubscribed recipient is excluded before each scheduled batch begins.

Review delivery logs after retries to confirm each recipient receives no more than one daily card.

Check generated captions for readability and Telegram length limits before deployment so scheduled messages do not fail unexpectedly.

Verify retry delays are bounded and use backoff so a temporary Telegram outage does not create a rapid request loop.

In a connected demo, compare repeated card-and-caption combinations separately from duplicate sends. The [demo delivery schema](../sql/001_schema.sql) uses a subscriber/date key, not a unique card or caption key; a repeated random choice on a different day is not proof of duplicate delivery. Verify retries against the intended subscriber and delivery date.

Restart the scheduler in a test environment and confirm a missed run is not replayed twice.

Confirm the scheduler records a clear success or failure result for each completed daily batch.

Verify an empty eligible-recipient list completes cleanly without sending test or fallback messages.

Confirm invalid or missing card media is logged without exposing recipient identifiers or bot credentials.

Confirm a partially failed batch can resume without re-sending cards already marked as delivered.