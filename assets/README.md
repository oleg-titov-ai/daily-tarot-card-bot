# Assets

This folder is reserved for optional local demo assets.

The public demo workflow uses Wikimedia Commons `Special:FilePath` image URLs for Rider-Waite-Smith tarot cards instead of storing card images directly in the repository.

Example:

```text
https://commons.wikimedia.org/wiki/Special:FilePath/RWS_Tarot_19_Sun.jpg
```

## Important

Do not upload card images unless you are sure the license allows public redistribution.

For portfolio usage, the [demo card dataset](../bot/tarot-cards-demo.json) references remote image filenames rather than distributing image binaries. Linking an image does not establish permission to reuse it in a bot message or screenshot; review the source file page for reuse terms and attribution requirements separately from availability.

The current JSON map contains 78 card names mapped to filenames; its `image_url_template` supplies the URL pattern by substituting `{image_file}` with the selected filename. The [SQL demo seed](../sql/002_demo_data.sql) stores the filename and full URL for only 26 cards (22 major arcana and four aces). Verify the selected name and resolved URL together; a non-empty filename alone does not establish that the image matches the selected card. A static comparison confirms the 26 seeded names, filenames and URL mappings agree with the JSON map. The remaining 52 JSON entries are not seeded by that script; do not describe a fresh SQL demo as a complete deck. This comparison checks the repository files only, not remote image availability or reuse rights.

Before a demo, verify that each referenced image URL resolves to the intended image. Keep the text-only fallback marked untested until its behavior has been verified in the local workflow.
