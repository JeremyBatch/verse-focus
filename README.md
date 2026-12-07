# Verse Focus

A personal KJV reader for iPhone: one verse per screen, swipe up for the next, focus bolding on every word, and playlists for memorizing.

## Put it on your iPhone (free, about 5 minutes)

1. Sign in at github.com and create a **new public repository** named `verse-focus`.
2. On the repository page, click **Add file → Upload files** and drag in every file from this folder. Click **Commit changes**.
3. Go to **Settings → Pages**. Under "Branch," choose `main` and `/ (root)`, then click **Save**.
4. After a minute or two the page shows your address, something like `https://YOUR-NAME.github.io/verse-focus/`.
5. On your iPhone, open that address **in Safari**, tap **Share → Add to Home Screen**, then tap **Add**.
6. Open it from the new Home Screen icon. The first launch downloads the Bible text (about 4 MB). After that it works offline.

Start using it from the Home Screen icon, not from Safari. iOS keeps the Home Screen app's saved data separate from Safari's, so playlists you make in a Safari tab won't show up in the app.

## Using it

- **Swipe up / down**: next and previous verse
- **Tap the book name** (top left): choose a book, then a chapter, then a verse
- **Double-tap a verse**: save it to Favorites
- **Press and hold a verse**, or tap **Playlist**: add it to one or more playlists
- **Playlists icon** (top right): play, shuffle, or practice a playlist; add verses, reorder, rename
- **Memorize**: cycles between off, first letters, and blanks. Tap the verse to peek.
- **Settings**: bolding strength, text size, serif or sans, light or dark, playlist backup

## Backups

Playlists are stored only on your phone. Use **Settings → Export** now and then to save a backup file to the Files app. Use **Import** to restore or merge one.

## Notes

- Text: King James Version (public domain), loaded from the open `thiagobodruk/bible` dataset on GitHub. To host the text yourself, add that file to this folder as `kjv.json` and the app will use it first.
- Focus bolding is a homemade approximation of fixation-point reading. It is not affiliated with Bionic Reading®.
- To publish an update, upload the changed files to the repository again. The app picks them up the next time it opens online.
