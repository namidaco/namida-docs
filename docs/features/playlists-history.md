---
title: "Playlists & History"
description: "Flexible playlists and a reliable history system"
---

# Playlists & History

### Playlists {#playlists}

Normal playlists with custom order and the ability to set custom artworks. Also:

- M3U playlists, import them or keep them synced with the original file, so changes made in Namida show up in other apps too. Any playlist can be converted to M3U and back, or exported once. New M3U files only show up if their folder is in the indexer folders (except [Namida Folder](/storage-paths/#namida-folder)`/M3U Playlists` which always loads `🆕 v7.5.0`). Files already linked to a playlist (synced imports and conversions) load from any folder. `🆕 v8.4.0`
  - Sharing a playlist as a file isn't possible, send its M3U file with apps like [Syncthing](https://f-droid.org/en/packages/com.github.catfriend1.syncthingfork/) or [LocalSend](https://localsend.org) instead. Converted playlists are saved in [Namida Folder](/storage-paths/#namida-folder)`/M3U Playlists`. [`📒 Syncing Playlists Guide ↗`](/guides/medium/#sync-playlists)
  - Long press Convert to M3U in the playlist menu to pick where it's saved (folder holding its tracks / any folder). When creating a new playlist as M3U, the folder button next to the switch picks its folder. `🆕 v8.4.0`
  - Exporting selected playlists converts them all at once, or saves unlinked copies to any folder you pick. `🆕 v8.2.0`
  - Between Namida devices, Sync can send your playlists too. [`🎉 Sync feature ↗`](/features/sync/#data)
    - M3U playlists arrive as M3U files in [Namida Folder](/storage-paths/#namida-folder)`/M3U Playlists`, the rest as normal playlists. `🆕 v7.5.0`
- Server playlists, auto import playlists from configured music web servers (Jellyfin, Subsonic/Navidrome and others) on library refresh.
- YouTube playlist downloads can be added to a library playlist, in the same order as the source. `🆕 v7.4.0` [`🎉 Into a Library Playlist ↗`](/features/youtube/#playlist-downloads)
- Custom order for playlists, press the edit icon at the top to enable reordering.
- Custom order for playlist tracks, press the lock icon at the top to enable reordering or removing. If a playlist has active sorters, disable them first to reorder manually.
- Playlists can be searched, and can have moods (which the queue uses when adding tracks by mood). Search matches [tags](#playlist-tags) too.
- Pin a playlist from its menu to keep it at the top. `🆕 v7.8.0`
- Pinned playlists and smart playlists can show on the Home page too, newest pin first. Enable Pinned from its configure button. When more than one type is pinned, chips filter the section (All / Playlists / Smart Playlists, etc). `🆕 v8.2.0`
- Select many playlists with the checklist icon at the top, to act on them at once (tag / pin / play / merge / export / delete). `🆕 v7.8.0`
- M3U playlists keep their comment, moods, tags and sorting. `🆕 v7.8.0`
  - The name, description, moods and tags are also read from and written to the M3U file (`#PLAYLIST`, `#DESCRIPTION`, `#TAGS` for moods and `#CATEGORY` for tags), so other apps can use them. Edits made in Namida and in other apps are both kept. `🆕 v8.4.0`
  - `#PLAYLIST` names the playlist only when Namida first finds the file, names with characters like `/` use the file name instead.
  - Lines written by other apps (like `#UUID` or `#AUTHOR`) stay as they are, `#PLAYLISTSIZE` and `#DURATION` get updated. `🆕 v8.4.0`
- Remove Duplicates is in the playlist menu, under Advanced. `🆕 v7.8.0`
- Adding tracks that are already in a playlist asks what to do (Add all / Add all and remove old ones / Add only missing / Merge + Sort by: Date Added).
- Turn on "Add tracks at the beginning" in the Add to Playlist dialog to add new tracks at the top.
- Add a description from the playlist menu -> Edit (YouTube playlists too), it shows on the playlist page, tap it there to read all of it. `🆕 v8.2.0`

::: callout info
Sorting a playlist's tracks keeps your custom order, clearing all sorters asks whether to restore it. Synced M3U files keep the custom order too. `🆕 v8.2.0`
:::

Also see the [`🎉 YouTube feature ↗`](/features/youtube/#playlists) for how local and YouTube playlists relate.

### Playlist Tags {#playlist-tags}

`🆕 v7.8.0`

Organize your playlists with tags, like `gym`, `chill` or `anime/openings`.

- Add tags from a playlist's menu -> Tags/Moods. Select many playlists to tag them all at once.
- Use a slash to put a tag inside another, like `gym/cardio`. Filtering by `gym` shows those too.
- Tap a tag in the tags row to show only its playlists, or hold it to hide them instead.
- The ⋯ chip has more options (play the shown playlists / save the filter / group the page by tags / manage your tags).
  - When grouped, long press a tag's header to select all its playlists. `🆕 v8.2.0`
- Importing a folder of M3U files tags each playlist with its folder name. [`📄 Playlists Page ↗`](/pages/library/#playlists)

YouTube playlists can be tagged and pinned too. [`📄 YouTube Playlists Page ↗`](/pages/youtube/#playlists)

Tags and pins sync along with their playlists, and smart playlists can pick tracks by tag. [`🎉 Smart Playlists ↗`](/features/smart-playlists/#text-rules)

### Smart Playlists {#smart-playlists}

Playlists built from rules instead of manual picking, they update themselves as your library and history change.

They also have their own full page (reachable from the playlists page), where you can create and reorder them.

All rules, how to combine them, and examples from easy to complex: [`🎉 Smart Playlists feature ↗`](/features/smart-playlists/)

### History {#history}

A reliable and flexible history system. You choose the minimum seconds or percentage that counts as a listen. [`⚙️ Configure Listen Counting ↗`](/settings/3-playback-settings/#count-listen-after)
History can be imported from other services, and listens can be replaced, never deleted.

Open a track's listens dialog to see every single listen. Tap a listen to jump to that exact day in history, or use the button beside it to open Most Played for that time range.
After jumping, arrows at the bottom move between that track's other listens. `🆕 v8.2.0`
A timeline beside the arrows shows its listens per month, tap a month to jump to it. `🆕 v9.0.0`
Press the view icon at the top of the listens dialog to switch between List and Calendar (listens per day and per month), tap a day to jump to it in history. Memory Map in the same menu opens the [map](#memory-map) on that track.

Search the history with the search icon in the years row, only the listens of matching tracks are shown. `🆕 v8.2.0`
Press the group icon at the end of the years row to show repeated listens as one item with their count, either listens of the same track in a row (Successive) or all its listens in a day (Daily). `🆕 v8.8.0`

[`📄 History Tips ↗`](/tips/#history-tips)

### Most Played {#most-played}

Find your top tracks based on your history record, with a custom time range to see your most beloved tracks at that time.

- Use the slider to move between adjacent periods.
- Pick a single day with a days radius around it, to see what you were into around that day.
- Ranges can be day based or clock based. Day based starts from the beginning of the day, clock based counts back from the current time.

### Stats & Your Year {#stats}

`🆕 v7.0.0`

Charts built from your history, and a yearly wrap up. See [`📄 Stats Page ↗`](/pages/other/#stats) and [`📄 Your Year Page ↗`](/pages/other/#your-year).
Tap the top part of any album, artist, playlist or folder dialog for Tracks Info, with listen stats, listens over time, a listening clock and more charts for just those tracks. Tap Total Listens there to see all their listens. `🆕 v9.0.0`

Top tracks and discoveries have a menu (play / shuffle / save as a playlist). `🆕 v8.2.0` [`📄 Stats Charts ↗`](/pages/other/#charts)

### Lost Memories {#lost-memories}

Meet the tracks you listened to around this time, but N years ago.

### Memory Map {#memory-map}

`🆕 v9.0.0`

Your whole history on one map, navigate your memories.
Open it with the map icon in the years row of history, or beside Lost Memories on the Home page. YouTube history has its own map.
The map icon in [Tracks Info](#stats) opens a map of only those tracks.

The buttons at the top right switch between 3 views:

- **Months** and **Weeks**, a circle for the most played song of each one (slightly bigger when you listened more overall).
- **Played Together**, groups of songs you usually play together. Pick a year at the top left to see only that year.

Tap a circle to open the most played songs of its month, then tap a song for a timeline of the other months you played it a lot in.
In Played Together, zoom in to see the songs of a group, then tap a song to see what you usually play with it.

### Smort Tracks Generation {#generation}

Generate tracks for your queue:

- From your history (the tracks you usually play with the current one, discovered around the same time, etc).
- Similar Tracks, matching the current one by tags (genre, mood, artist, tempo, key, etc). Pick what to match by from its filter button. `🆕 v8.2.0`
- By time range, release date, moods, ratings, random picks, etc.

The Home page has ready made mixes from your history too. [`📄 Home Mixes ↗`](/pages/library/#home)

### History Import {#import}

Import your listening history from YouTube, Last.fm, Spotify, ListenBrainz and Apple Music `🆕 v8.6.0` exports, everything gets merged into your Namida history. [`⚙️ Configure Imports ↗`](/settings/7-backup-restore-settings/#import-data)

The same exports can bring your liked tracks (YouTube, Spotify, ListenBrainz and Apple Music) as favourites, and YouTube playlists, pick what to import before starting. `🆕 v8.2.0`

Your history is backed up before importing (unless you turn it off), and the progress dialog shows each step on its own. `🆕 v7.4.0`

The Home page rebuilds itself once the import is done, so mixes and recent listens include what you just imported.

---

### Related Settings {#related-settings}

- [⚙️ Playback, Count a Listen After](/settings/3-playback-settings/#count-listen-after)
- [⚙️ Backup & Restore, Import data](/settings/7-backup-restore-settings/#import-data)
- [⚙️ Advanced, Remove Source from History](/settings/8-advanced-settings/#remove-source-history)

---

<sub>Author: @MSOB7YY<br>Writer: @claude</sub>
