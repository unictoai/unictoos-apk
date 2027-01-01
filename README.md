# unictoos — Android APK releases

<p align="center"><img src="docs/logo.jpeg" alt="unictoos logo" width="160"></p>

<p align="center"><b>Movies, shows & anime. All in one app.</b></p>

This repository hosts **official unictoos APK downloads**, the app's remote config files, the addon store page, and catalog data. It does not contain the unictoos app source code.

## Download

➡️ **[Download the latest APK](https://github.com/unictoai/unictoos-apk/releases/latest)**

- Android 7.0+ · arm64 · Free
- Website: https://unictoos.netlify.app

## Install

1. Download the APK asset shown on the latest release page (the exact file name is listed there).
2. Open it and allow "Install unknown apps" for your browser if asked.
3. Install and open unictoos.

## Content sources

The APK itself ships with no content providers bundled in it. Sources available in the app are configured separately from the APK. Users should add only lawful sources they have the right to use, through the app's own add-source flow. unictoos does not host third-party content.

## Verify your download

If a release lists a SHA-256 checksum, compare it with your download before installing. Only install APKs from this page or the official website.

## Addon Store

Browse addons for unictoos. As of 2027-01-01 the store lists 72 addons; listings were checked on 2026-10-19 (HTTPS, valid manifest, no adult content found then) and have not been re-verified since. Third-party addons can change or stop working. Two listings that pointed to a deleted repository were removed on 2027-01-01.
Visit the store: **https://unictoai.github.io/unictoos-apk/**

## For developers

Want to build a content addon for unictoos? Read the **[Addon Developer Guide](ADDON_DEVELOPER_GUIDE.md)** — it covers both addon types (Stremio JSON and Vega modules), the exact formats, and the ground rules.

## Remote catalogs — dates and counts

- **Live TV:** `config/livetv-catalog.m3u` contains 1,758 channel entries in 93 groups (published 2026-12-26). The app may show 1,757 visible channels after its own filtering, de-duplication, and auto-hide rules, so the file count and the visible count can differ by design. Not every stream is re-tested, and channels can stop working without notice.
- **Title index:** `config/catalog.json` is a snapshot generated on 2026-10-21 (38,706 titles). Ratings and vote counts in it are from that date, not current.
- **unictoos Charts:** `docs/catalog/` is a snapshot of the Netflix Top 10 week of 2026-10-18, last generated on 2026-10-23. It is not a current chart until the generator is run again; catalog names in the manifest carry that week so the date is visible in the app.

## License

© 2026-2027 unictoai. All rights reserved. The APK may be installed for personal, non-commercial use. The app source code is proprietary and not published.
