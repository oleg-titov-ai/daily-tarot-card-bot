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

Before a demo, verify that each referenced image URL resolves to the intended image. Keep the text-only fallback marked untested until its behavior has been verified in the local workflow.
