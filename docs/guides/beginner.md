---
title: "Beginner Guides"
description: "Quick fixes and everyday tasks"
collapsible: guides
toc: false
---

# Beginner Guides

### An artist, genre or album name gets split {#separator-blacklist}

An artist like "Tyler, The Creator" showing as two artists? The comma separator is splitting it.

1. Open [`⚙️ Configure Separators ↗`](/settings/2-indexer-settings/#separators) and pick a type (Artists / Genres / Albums).
2. Type the full name (the preview shows how it gets split) and tap Blacklist.

### Some artworks are wrong {#wrong-artworks}

Two different tracks share the same filename, so they share the same artwork.

1. Enable [`⚙️ Configure Unique Artwork Hash ↗`](/settings/2-indexer-settings/#unique-artwork-hash), artworks will be identified by the track's full path instead.
2. Clear the image cache and refresh, see [`⚙️ Open Clear Caches ↗`](/settings/8-advanced-settings/#clear-caches).

### Some tracks in an album are missing artwork {#album-artworks}

1. Enable [`⚙️ Configure Group Artworks by Album ↗`](/settings/2-indexer-settings/#group-artworks-by-album), the whole album shares one artwork (turn off Unique Artwork Hash first).

No artwork in the files at all? Put a `cover.jpg` (or `folder.jpg`) in the album folder, tracks without embedded artwork use it.

### Namida feels slow {#slow-app}

1. Set Performance Mode to High performance. [`⚙️ Configure Performance Mode ↗`](/settings/8-advanced-settings/#performance-mode)
2. Feels better? Turn the effects you miss back on one by one from the same dialog (to find the slow one).
3. Still slow?
   - Remove the Wallpaper (High performance keeps it). [`⚙️ Configure Wallpaper ↗`](/settings/4-customization-settings/#general)
   - Show fewer items per row in media pages (from the grid icon).
   - Keep Enable Artwork Cache on (artworks load faster). [`⚙️ Configure Artwork Cache ↗`](/settings/2-indexer-settings/#artwork-cache)

::: callout info
Switching back to Balanced or Good looking doesn't bring back the effects and visualizers (turn them on again yourself).
:::

### Free up storage {#free-storage}

1. Open Settings -> Advanced (each Clear tile shows how much its cache uses). [`⚙️ Open Clear Caches ↗`](/settings/8-advanced-settings/#clear-caches)
2. Press Clear Video Cache or Clear Audio Cache, then Choose (what's safest to delete comes first).
3. Set a lower limit from the wheel on the same tile (it applies the next time you open Namida).
4. Turn off "Keep cached versions" in the download file options (otherwise every download also keeps a copy in the cache). [`🎉 Downloads ↗`](/features/youtube/#downloads)
5. Library artworks take a lot? Use Compress Images instead of clearing them. [`⚙️ Open Compress Images ↗`](/settings/8-advanced-settings/#compress-images)
6. Still need space? Turn off Enable Artwork Cache, then press Clear (artworks will load slower). [`⚙️ Configure Artwork Cache ↗`](/settings/2-indexer-settings/#artwork-cache)

::: callout warning
Don't use "Clear storage" in the Android app settings (it deletes your history and playlists too). "Clear cache" there is safe.
:::

### Stop after the current track {#stop-after-track}

1. Open the current track's dialog (tap the player info text / tap the menu in a track tile / long press the video card).
2. Choose "Stop after this track".

Stop after this track can also be an artwork gesture, a notification button on Android, or `Ctrl` + `Space` on desktop. `🆕 v8.2.0` [`⚙️ Configure Artwork Gestures ↗`](/settings/4-customization-settings/#miniplayer-customization) [`🎉 Shortcuts feature ↗`](/features/shortcuts/#playback)

### Change or fix lyrics {#change-lyrics}

1. Long press the lyrics icon in the player.
2. From there you can pick an LRC file, search for other lyrics, or change the lyrics offset if they are early or late. Tap the lyrics you want and press Save to use them (the ones in use are marked Active).
3. To fix the text or the timing of single lines, press their edit icon, see [`🎉 Lyrics Editor ↗`](/features/lyrics-editor/).
4. To save them inside the file, press Embed from their ⋮ menu.
   - Synced embedded lyrics are used first, change it from "Prefer embedded lyrics" at the top. `🆕 v8.2.0`
5. Wrong lyrics keep getting fetched? Press Ignore from the ⋮ menu of the cached ones, they get hidden and won't be fetched again for this track. `🆕 v8.2.0`
6. To force no lyrics for a track, start its embedded lyrics tag with `IGNORE`, see [`⚙️ Configure Lyrics ↗`](/settings/6-extras-settings/#lyrics).

Added lyrics but the old ones keep showing? A cached copy is winning, see [`📄 I added lyrics but they don't show ↗`](/faq/#lyrics-not-showing).

### Sync lyrics yourself {#sync-lyrics}

`🆕 v8.2.0`

1. Play the track, then long press the lyrics icon in the player.
2. Press Add, paste the lyrics and press Save (or press the edit icon on plain lyrics you already have).
3. Tap the first line, play, and press Sync each time a line starts.
4. Press Save at the top.

For word by word sync, duets, translations and more, see [`🎉 Lyrics Editor ↗`](/features/lyrics-editor/).

### Import your history, favourites and playlists from other apps {#import-data}

Bring your listens, favourites and playlists from YouTube, Last.fm, Spotify, ListenBrainz or Apple Music.

1. Open Settings -> Backup & Restore -> Import data, and pick the source. [`⚙️ Configure Imports ↗`](/settings/7-backup-restore-settings/#import-data)
2. Follow its guide to get your data export, then download it.
3. Choose the export files, then press Import all. Listens and favourites get matched to the tracks in your library.

Playlists come only from a YouTube takeout. For Spotify, Apple Music or other services, move them to YouTube Music instead:

1. Transfer your playlists to YouTube Music with a transfer tool ([TuneMyMusic](https://www.tunemymusic.com), [Soundiiz](https://soundiiz.com), etc).
2. Sign in to the same account in Namida. [`⚙️ Configure Accounts ↗`](/settings/5-youtube-settings/#accounts)
3. Open Playlists in the YouTube tab, your account playlists show there. [`📄 YouTube Playlists Page ↗`](/pages/youtube/#playlists)
4. (Optional) Open a playlist's menu and press "Import playlist" to keep a copy in Namida, which works without signing in. [`🎉 YouTube Playlists feature ↗`](/features/youtube/#playlists)

These playlists play from YouTube, they don't get matched to your library files.

---

<sub>Author: @MSOB7YY<br>Writer: @claude</sub>
