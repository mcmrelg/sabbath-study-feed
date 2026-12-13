# Sabbath Study lesson feed

Weekly lesson files for the Sabbath Study app, served with GitHub Pages.

- `index.json` lists the quarters and lessons.
- `lessons/<lesson-id>/verses.json` holds the KJV and NIV text for the lesson's verses.
- `lessons/<lesson-id>/<lang>.json` holds the lesson in each language (en, fil, ceb, es, ja, zh, ko).

Check the files with `node tools/validate-feed.mjs` in the app project before uploading.
