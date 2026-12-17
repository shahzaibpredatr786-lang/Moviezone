# MovieZone Android starter

MovieZone is an independent Android starter app with a premium black/purple Compose UI.

## Current demo features
- Movies / Anime / Web Series category filters
- Search by title and genre
- Language filter chips (Hindi, English, Japanese, Korean, Urdu, Turkish, Arabic, Spanish)
- Title detail view
- In-memory watchlist
- Android phone layout

## Important
This is a UI starter/demo, not a finished streaming service. It contains sample catalog entries and does not include movie files, streaming links, dubbed audio tracks, subtitle files, user accounts, or a connected movie API. Connect only licensed/authorized video sources before enabling playback.

## Build APK in the cloud with GitHub Actions
1. Create a GitHub repository named `MovieZone`.
2. Upload all files in this ZIP to the repository root.
3. Open the repository's **Actions** tab and enable Actions if prompted.
4. Select **Build MovieZone APK** and click **Run workflow** (or push a commit).
5. Open the completed workflow run and download the `MovieZone-debug-apk` artifact.
6. Extract the artifact and install `app-debug.apk` on your Android phone. You may need to allow installation from your browser/file manager.

The workflow uses GitHub-hosted build machines; Android Studio is not needed on your phone.
