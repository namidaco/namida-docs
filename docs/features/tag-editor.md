---
title: "Tag Editor"
description: "Edit your music tags right inside Namida"
---

# Tag Editor

A powerful tag editor powered by `taglib`.

### Single Track Editing {#single}

Edit title, artist, album, genre, year, lyrics, comment, rating, moods and more, along with the artwork.

Fields the file holds as separate values (like several artists) show joined with `; `, and stay separate values when saved. `🆕 v8.2.0`

Add BPM and Key fields from the pencil icon (Tag Fields). BPM has ×2 and ÷2 buttons, and the magic pen button fills both by analyzing the track. `🆕 v8.4.0`

Add the Explicit field from Tag Fields too, then pick Explicit or Clean from the menu on its right. Explicit tracks show a small badge in track lists, and can be skipped in playback. `🆕 v8.6.5` [`⚙️ Configure Skip Explicit Tracks ↗`](/settings/3-playback-settings/#skip-explicit)

Add the Disc Subtitle field from Tag Fields to name a disc, the album page shows it above that disc's tracks. `🆕 v8.8.0` [`📄 Albums ↗`](/pages/library/#albums)

Add the MusicBrainz Artist ID and MusicBrainz Album Artist ID fields from Tag Fields to separate artists with the same name, or merge the names of one artist. `🆕 v9.0.0` [`📄 Artists ↗`](/pages/library/#artists)

### Multiple Tracks Editing {#multiple}

Select multiple tracks and edit them at once (unchanged fields remain untouched). Useful for fixing a whole album or artist.

[`📄 Selection Tips ↗`](/tips/#selection)

`🆕 v7.4.0`

- Values shared by all tracks are filled in already. When tracks have different values, the field shows `<Multiple values>` and stays untouched unless you type something.
- Each field has a menu on its right (Undo / Clear / Find & replace / existing values with their track counts). Tap a value to set it for all tracks.
  - Fill empty only, writes the new value only to tracks where that field is empty. `🆕 v8.4.0`
- Find & replace uses the same text filters as [smart playlists](/features/smart-playlists/#text-rules) (contains / starts with / regex, etc), with a Match case switch and a live preview of what changes.
- Some fields that are empty in all tracks (like Lyricist or Record Label) are grouped under "More", unless they're picked in [Tag Fields](#single) (pencil icon).
- Editing from an album gives an "Auto track numbers" switch, it numbers tracks by their current order, per disc.
- Moods, tags and rating are edited at the bottom. Values that only some tracks have show how many tracks have them, tap one for more options (add to all tracks / remove / keep as is).
- Before saving, a summary lists every change and how many tracks it affects.

Moods, tags and rating can also be set for many tracks without opening the tag editor, press the "Set Rating" icon at the end of the Edit Tags row in the tracks menu.

Ratings are written to the tag other players read for that file type, keeping the scale the file already uses. Ratings set by other players are read too, as long as Namida has none of its own. `🆕 v8.5.0`

### Artwork {#artwork}

`🔄 v8.6.0`

Press the pencil on the artwork (or Edit Artwork when editing many tracks) to open the artwork options (Pick from storage / Paste / Search: Google / Last.fm / Folder / YouTube / Crop / Remove). Changes apply when you save.
The Edit Artwork action of artwork gestures opens the tag editor with these options already shown.

- Folder uses the cover image in the track's folder.
- YouTube uses the thumbnail of the linked video (a square cover for music uploads).
- Search: Google opens an image search for the album cover in the browser, using the artist, album and title currently typed in the fields.
- Last.fm shows the images it has for the album to pick one, and "Open: Last.fm" opens its page. `🆕 v9.0.0`
- Crop cuts a part of the image, square by default.

Playlist, album and artist artworks use the same options and save instantly (playlists have no Last.fm images). `🔄 v8.6.5`

### Suggestions {#suggestions}

`🆕 v7.0.0`

Fields like album, artist, album artist, composer, genre, style, moods and tags suggest values from your library as you type (so names stay consistent). Fields that hold multiple values keep suggesting after each separator.
The same suggestions show up while building [`🎉 Smart Playlists ↗`](/features/smart-playlists/) rules.

Language suggests every language, the ones written in the script of the lyrics or title first. `🆕 v8.2.0`
Release Type also suggests the standard types (album / single / EP / broadcast / other).
Genre suggests the genres of the same album and artist first. `🆕 v9.0.0`

When editing a single track, title, artist and album also suggest the parts of the filename, and album suggests the folder name too. These suggestions show first when you tap the field. `🆕 v8.9.0`

### Keep File Dates {#keep-file-dates}

Saving tags normally changes a file's date to today. "Keep file dates" (on by default) keeps the original date instead, so edited tracks don't move in date sorts. Toggle it with the icon at the top right of the tag editor. It also applies to rating, moods and tags from the track menu and to the analyzed BPM. [`🎉 File Dates ↗`](/features/library-indexing/#file-dates)

Turn "Keep file dates" off when the same files are synced to other devices (Syncthing, etc) or used by other players, since they often notice an edit only when the file date changes.

### Auto Extract from Filename {#auto-extract}

Fill tags automatically from the filename pattern, handy for files with empty tags.
If you already filled the title or the artist, Auto Extract keeps it and fills the other one from the rest of the filename.
To fix a wrong guess, pick another part from the field [suggestions](#suggestions), or select it from the file path under the fields. `🔄 v8.9.0`

::: callout info
Editing files requires storage access on Android.
WEBM format does not support tag editing.
:::

---

### Related Settings {#related-settings}

- [⚙️ Indexer, Separators](/settings/2-indexer-settings/#separators)
- [⚙️ Indexer Settings](/settings/2-indexer-settings/)

---

<sub>Author: @MSOB7YY<br>Writer: @claude</sub>
