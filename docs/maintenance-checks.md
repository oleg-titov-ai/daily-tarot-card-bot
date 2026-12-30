# Maintenance Checks

Before enabling scheduled delivery:

- Confirm the workflow uses an explicit timezone.
- Verify inactive subscribers are excluded immediately before sending.
- Test the text-only fallback for unavailable images.
- Confirm completion logs contain counts and statuses but no private identifiers.
- Verify a manual retry does not resend messages already marked delivered.
- Confirm generated content is labeled with the intended delivery date before sending.
- Verify delayed jobs outside the configured delivery window are skipped or rescheduled explicitly.
- Confirm a failed content-generation step cannot trigger an empty subscriber broadcast.
- Record the eligible-subscriber count at send start so delivery totals can be reconciled safely.
- Send a preview to a test recipient before enabling a changed production schedule.
- If a no-consecutive-repeat selection policy is implemented, verify it using a synthetic prior delivery. The current [workflow scaffold](../n8n/workflow-notes.md#public-demo-workflow-nodes) does not enforce that policy; a repeated random choice is not by itself evidence of a duplicate delivery.
- Verify preview deliveries are excluded from production delivery metrics.
- Review fallback copy after template changes so it remains complete without generated media.
