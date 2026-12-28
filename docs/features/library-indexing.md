---
title: "Library & Indexing"
description: "A powerful folder based music library"
---

# Library & Indexing

Namida builds your library from the folders you choose, with a powerful indexer powered by `taglib`.

### Folder Based Library {#folders}

Add the folders you want, exclude the ones you don't. [`⚙️ Configure Folders ↗`](/settings/2-indexer-settings/#folders-to-scan)
The Folders tab browses your library like a file manager, with support for `cover.jpg` style images and `.info.txt` files for small notes.

A `back.jpg` (or `rear.jpg`) image is the back cover for the Flip Artwork gesture, when the track has none embedded. `🆕 v8.2.0` [`⚙️ Configure Artwork Gestures ↗`](/settings/4-customization-settings/#miniplayer-customization)

### Separators {#separators}

A tag holding multiple values gets split into separate entries, so a track shows under each of its artists, albums, genres and so on:

- Artists, album artists and composers use the artists separators.
- Genres and styles use the genres separators.
- Moods and tags use both, plus `;` `,` `//` `\\`.
- Albums use the albums separators, only the non-breaking space (NBSP) by default.
- Languages split on `;` `,` `/` `|`, and codes or names (`en`, `eng`, `English`) count as one language. `🆕 v8.2.0`

Values tagged separately in the file (like several artist fields) are kept whole, separators only split single values. `🆕 v8.2.0`

You control all the separators and their blacklisted words. Featured artists in titles can also get their own entry. [`⚙️ Configure Separators ↗`](/settings/2-indexer-settings/#separators) [`📒 Blacklist Guide ↗`](/guides/beginner/#separator-blacklist)

### Title & Artist from Filename {#title-artist-from-filename}

`🔄 v8.9.0`

A file with an empty title or artist tag gets the missing one from its filename, like `Artist - Title.mp3`:

- **Empty title**: the part matching the artist tag is removed, and the rest is the title. If nothing matches, the whole filename is the title.
- **Empty artist**: the first part is the artist, or the last part if the filename starts with the title.
- **Both empty**: the first part is the artist, and the rest is the title.

A dash without spaces around it doesn't split the name (`Spider-Man`), and a track number at the start is skipped (`01 - Title.mp3`).

This only changes what Namida shows. To write the tags into the file, use the tag editor. [`🎉 Auto Extract ↗`](/features/tag-editor/#auto-extract)

### Filtering {#filtering}

Prevent duplicated tracks, set minimum file size & duration, blacklist extensions and respect `.nomedia`. [`⚙️ Configure Indexer ↗`](/settings/2-indexer-settings/)
The Indexer card counts the duplicated, `.nomedia` and filtered files. Tap a count to see them, play or delete them, or pick which duplicate copy is kept. `🆕 v8.6.0`

### Videos {#videos}

Videos are indexed and playable on their own, with a dedicated videos folder view. [`⚙️ Configure Include Videos ↗`](/settings/2-indexer-settings/#include-videos)
A video named like an audio file in the same folder (like `Song (Official Video).mp4` next to `Song.mp3`) plays as that track's video instead of showing as a separate track. `🆕 v8.6.5` [`🎉 Video Integration ↗`](/features/playback/#video)

### Missing Tracks {#missing-tracks}

If you moved or renamed files outside Namida, the missing tracks page helps you relink them without losing stats and listens. [`⚙️ Configure Missing Tracks ↗`](/settings/2-indexer-settings/#missing-tracks)
Each missing track gets a suggested file (moved, renamed, another extension, small typos and plurals), and the button beside it picks another suggestion or a file. The track menu's Update uses the same suggestions. `🔄 v8.6.0` [`📒 Missing Tracks Guide ↗`](/guides/medium/#missing-paths)
Check "Prevent duplicates in playlists" before updating to keep one entry when a playlist already has the new file. `🆕 v8.8.0`
The search button there filters the list by path. `🆕 v8.5.0`
Whole directories can be updated at once with [`⚙️ Open Update Directory Path ↗`](/settings/8-advanced-settings/#update-directory-path).

### Sorting & Grouping {#sorting}

Sort by almost any property of the track or the album. Most pages allow picking more than one sorter and reordering them, so you can sort by artist, then year, then title.
Albums can be identified by name alone or combined with album artist or year, and common prefixes like "The" can be ignored while sorting.

The release type tag decides if an album is a single, an EP or an album. `🆕 v8.2.0` [`📄 Albums Page ↗`](/pages/library/#albums)

Albums, artists, genres and playlists can use several sorters too, from Advanced in their sort menu. Sort menus also have quick Reverse Order, Ignore prefixes and Romanization toggles. `🆕 v7.8.0`

In Advanced, each sorter can be reversed on its own (like newest year first, then title A to Z), and Reverse Order still flips the whole list. `🆕 v8.2.0`

Text sorting ignores accents and reads numbers by their value, so `Ànteros` sits next to `Anteros`, and `2.mp3` comes before `10.mp3`. This applies to every text sort, including playlists and folders. `🆕 v7.4.0`

Non latin titles and artists can also be sorted by their romanized form or by their sort tags. [`⚙️ Configure Romanization ↗`](/settings/6-extras-settings/#romanization)

### File Dates {#file-dates}

Date Added and Date Modified come from the file itself. They decide the date sorts, [smart playlist](/features/smart-playlists/#date-rules) date rules, and Recently Added on the Home page (sorted by Date Added).

So Namida can keep file dates:

- **Tag editor**, "Keep file dates" is on by default. Turn it off and edited files get today's date. [`🎉 Keep File Dates ↗`](/features/tag-editor/#keep-file-dates)
- **Rating, moods and tags** from the track menu also follow "Keep file dates".
- **Analyzed BPM** written into files follows it too.
- **YouTube downloads**, "Set the file's last modified date as the video upload date" dates files by the video, so old videos don't flood Recently Added. [`🎉 Downloads ↗`](/features/youtube/#downloads)

Files copied with a tool that doesn't keep dates look newly added too. A rewritten file keeps its Date Added, and so does a moved file once you update its path.

::: callout info
Edited a file in another app that kept its dates? Refresh might miss it, re-index the track from its menu -> Advanced.
:::

### Media Servers {#media-servers}

Your library is not limited to local files, servers can be indexed too, see the [`🎉 Media Servers feature ↗`](/features/media-servers/).

---

### Related Settings {#related-settings}

- [⚙️ Indexer Settings](/settings/2-indexer-settings/)
- [⚙️ Advanced, Update Directory Path](/settings/8-advanced-settings/#update-directory-path)

---

<sub>Author: @MSOB7YY<br>Writer: @claude</sub>
