# Crawl Sheet

A character sheet for D&D-style games, with a little Dungeon Crawler Carl flavour (views, achievements, loot boxes). It works offline and can be installed on an iPhone home screen. Everything is stored on the device.

## Put it on GitHub Pages

1. Create a new **public** repo on GitHub, for example `crawl-sheet`.
2. Upload everything in this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`) to the root of the repo. You can drag and drop it via **Add file → Upload files**.
3. Go to **Settings → Pages**. Under Source, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`. Save.
4. After about a minute the site is live at `https://<your-username>.github.io/crawl-sheet/`.

## Put it on your iPhone

1. Open the link in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. It now opens full screen, like an app, and works offline.

## Updating

After changing a file, bump `CACHE` in `sw.js` (for example `crawlsheet-v2`) so phones pick up the new version. You may need to close and reopen the app twice.

## Backups

The data lives in the browser storage of that one phone. Use 👥 → **Export** now and then to save a `.json` backup, for example to iCloud Drive. You can also send that file to someone else, and they can load it with **Import**.
