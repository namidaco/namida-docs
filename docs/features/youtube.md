---
title: "YouTube"
description: "Stream, download and watch YouTube inside Namida"
---

# YouTube

Namida comes with a full YouTube section, powered by a custom client. Stream, watch, download and build your own YouTube library.

### Streaming {#streaming}

- Best available video & audio quality, you can pick the quality manually too.
- Audio Only mode, play any video as music without loading the video.
- Data Saver, skip loading video streams to save data, see [below](#data-saver).
- Radio, auto start a queue based on the current video, using the YouTube Mix playlist.
- Live streams, with the quality picker and seeking back. Tap the live chip (where the duration usually is) to jump back to live. `🆕 v8.5.0`

[`⚙️ Configure YouTube ↗`](/settings/5-youtube-settings/)

### YouTube Music {#youtube-music}

`🆕 v8.4.0`

Browse YouTube Music from the Music section of the YouTube tab (moods / charts / new releases / albums / artists). [`📄 Music Page ↗`](/pages/youtube/#music)
YouTube search can switch to YouTube Music too.

### Data Saver {#data-saver}

Namida keeps two Data Saver values (one for Wi-Fi and one for mobile data), so you can be relaxed at home and strict outside. Three levels each:

- **Disable**, video is always loaded.
- **Medium**, audio only (except for shorts).
- **Extreme**, audio only, always.

Cached videos still play as videos, no matter the level.

Data Saver is available in the [YouTube settings](/settings/5-youtube-settings/#data-saver) and in the player: press the video quality button, it sits at the top of the list and shows the current level.

### Subtitles {#subtitles}

`🆕 v7.0.0`

Captions of any video can be shown while watching, including the auto generated ones. See the [`🎉 Subtitles feature ↗`](/features/subtitles/).

### Video View {#video-view}

Watching videos supports gestures:

- Double tap the left or right side to seek, keep tapping to seek further
- Swipe horizontally to seek
- Seeking very close to the starting edge snaps to the very start
- While seeking, swipe upwards to cancel
- Long press for 1.5x speed [`⚙️ Configure Long Press Speed ↗`](/settings/3-playback-settings/#long-press-speed)

Choose when horizontal seeking works on the video (fullscreen / expanded miniplayer / always / never). [`⚙️ Configure Drag to seek (Video) ↗`](/settings/5-youtube-settings/#miniplayer)

### Fullscreen {#fullscreen}

Ways to enter fullscreen:

- Swipe up on the video for landscape, works on the minimized player too
- Swipe down on the right side of the expanded player to enter fullscreen portrait
- The fullscreen button in the video controls
- Tap a short to open it in fullscreen directly
- Double tap the video in the local player [`🎉 Video Integration ↗`](/features/playback/#video)

In fullscreen:

- Swipe vertically on the right side for volume, and on the left side for brightness (on Android and iOS, going past 100% raises the screen brightness too)
  - Going below 100% dims the video more than the lowest screen brightness, press the sun button at the top to undo it
- The lock button blocks all gestures and controls until you unlock it
- A chip at the bottom shows where the video is in the queue (like 3/10)
- Enable glow for an ambient effect behind the video (might affect performance & battery)
- On Android and iOS, entering fullscreen or pressing the rotate button follows the device sensor, so the video matches how you are actually holding the device

#### Other Fullscreens {#other-fullscreens}

- Lyrics, long press them, or `Ctrl` + `Shift` + `L` on desktop [`🎉 Lyrics ↗`](/features/playback/#lyrics)
- Artwork, tap it in a track or video info dialog, or at the top of an album/artist/playlist page [`📄 Info & Sorting Tips ↗`](/tips/#info-sorting)
- The app window on desktop, with `F11` [`🎉 Shortcuts ↗`](/features/shortcuts/#navigation)

### Miniplayer {#miniplayer}

A YouTube style miniplayer with comments, related videos and video description.
The miniplayer dims automatically after a few seconds to help focus & reduce eye strain. Both the delay and the dim intensity can be changed. [`⚙️ Configure Miniplayer ↗`](/settings/5-youtube-settings/#miniplayer)

More related videos load as you scroll to the end, or with the "Show more" button when comments are at the bottom. `🆕 v7.4.0` [`⚙️ Configure Top Comments ↗`](/settings/5-youtube-settings/#comments)

Links in the description that point to another video at a timestamp play it next, starting from that timestamp. Tapping a hashtag opens a page with its videos, shorts and playlists. `🆕 v7.4.0`

#### Chapters {#chapters}

`🆕 v7.4.0`

Videos with chapters show a chapters row above the description, tap the title area to open it. Each chapter shows its length (progress on the current one, played ones dimmed). Tap one to seek to it, or press "Show All" to list them in a sheet.

Long press a chapter for more options (copy a link to its timestamp / download only that chapter). [`🎉 Chapter Downloads ↗`](#chapters-downloads)

While seeking, the bubble shows the chapter you'll land in.

### Downloads {#downloads}

Download any video or audio, with full control over the result: [`⚙️ Configure Downloads ↗`](/settings/5-youtube-settings/#downloads)

- Metadata tags are written to the file, with optional auto title/artist/album extraction from the video title. You can edit every tag before downloading.
  - Auto generated music uploads ("- Topic" channels) take the title, artists, album and release date from their description. `🆕 v8.9.0`
- Output filename builder, similar to yt-dlp format, see [all formats](#filename-formats) below.
- Both work for single downloads and batch playlist downloads, where playlist formats number the files for you.
- Default download folder, changeable per download.
  - Pick a subfolder right in the download sheet, next to the output type. `🆕 v8.4.0`
- Download notifications: one summary once all downloads finish. On Android, one silent notification shows the progress of all downloads, and only failed downloads alert. `🔄 v8.9.0`
- The download button in the [miniplayer](#miniplayer) shows the progress while downloading, tap it to pause or resume.
- Downloads that fail because there is no connection resume on their own once it is back, thumbnails retry the same way. `🆕 v7.0.0`
- Parallel downloads, up to 10 videos at a time (4 by default). Set it with the flash icon in the [`📄 Downloads page ↗`](/pages/youtube/#downloads). `🆕 v7.1.0`
- Big files download over multiple connections at once (3 by default and up to 8), set from the same flash icon as "Threads per download". Servers that don't support it fall back to a single connection. `🆕 v7.4.0`
- Remove sponsor segments from the downloaded file, see [below](#sponsorblock-downloads). `🆕 v7.4.0`
- Split by Chapters, save each chapter of the video as its own file, see [below](#chapters-downloads). `🆕 v7.4.0`
- Video chapters are kept in the downloaded file. `🆕 v8.2.0`
- Playlist downloads can be added to a library playlist, see [below](#playlist-downloads). `🆕 v7.4.0`
- Set the file's last modified date as the video upload date, files get the video's date instead of the download time. [`🎉 File Dates ↗`](/features/library-indexing/#file-dates)

The extra file options (Split by Chapters / Remove Sponsor Segments / Keep cached versions, etc) are behind the settings icon next to the output type in the download sheet.
For playlists, press the gear button in the playlist download page.

#### Downloaded Videos {#downloaded-videos}

A downloaded video shows a tick on the [miniplayer](#miniplayer) download button, you can still press it to open the download sheet for another copy.
In a playlist download page, the header counts the videos already in the chosen folder, and the rest get selected for you. [`📄 Downloads Page ↗`](/pages/youtube/#downloads)

- Files deleted outside Namida show as not downloaded again, checked when you come back to the app or open the downloads page. `🆕 v8.4.0`
- Removing a task without deleting its file keeps the video marked as downloaded, as long as the file is in your library ("Add audio to local library"). `🆕 v8.4.0`
- A file with the same name in the folder is skipped, or replaced if "Override old files in the same folder" is on (in the file options above). The download sheet warns about it before you start, and the warning icon in the filename field turns the option on or off.
- In the downloads page, a downloaded task has more options (rename with its file / edit and download again / remove with or without its file).

With the [cache](#caching):

- Videos you already streamed in the same quality are copied from the cache instead of being downloaded again.
  - This works while you're offline too. `🆕 v8.5.0`
- "Keep cached versions" also keeps a copy of the download in the cache.
- A video that became private or deleted can still be downloaded from its cached copy, and its info is saved as a json file next to it.

Your downloaded audio (or any library track linked to the video) plays instead of streaming while in Audio Only mode or offline. [`🎉 Streaming ↗`](#streaming)

#### Removing Sponsor Segments {#sponsorblock-downloads}

`🆕 v7.4.0`

Cut out sponsors, intros and other [SponsorBlock](#sponsorblock) segments from the downloaded file. The cut is lossless, and the cover art and tags are written again after it.

- Turn it on with "Remove Sponsor Segments from Downloads" in the SponsorBlock settings, then pick which categories get removed. Sponsor, Self Promotion and Interaction Reminder are picked by default. [`⚙️ Configure SponsorBlock ↗`](/settings/5-youtube-settings/#sponsorblock)
- The same tile shows in the download file options, press its pencil icon to pick different categories for that download only.
- Segments shorter than the minimum segment duration are kept.

#### Chapter Downloads {#chapters-downloads}

`🆕 v7.4.0`

Turn on "Split by Chapters" and a video with chapters gets saved as a folder, with one file per chapter:

```text
Video Title/
  01. Intro.m4a
  02. First Song.m4a
  03. Second Song.m4a
```

Each part is tagged with the chapter title as the title, the video title as the album, and the chapter number as the track number. Videos without chapters download as a single file like usual.

To download only one chapter, long press it in the [miniplayer](#miniplayer) chapters and choose Download. The file is trimmed to that chapter and named after it.

#### Into a Library Playlist {#playlist-downloads}

`🆕 v7.4.0`

In a playlist download page, open the settings with the gear button and turn on "Add to Playlist".
Downloaded tracks get added to a library playlist named after the folder (or the YouTube playlist), kept in the same order as the source playlist, even if they finish downloading in a different order. The playlist is created if it doesn't exist. Requires "Add audio to local library". [`🎉 Playlists feature ↗`](/features/playlists-history/#playlists)

### Filename & Tags Formats {#filename-formats}

Use these inside `%(...)s` to build the output filename, or the tags:

| Format | Meaning |
| --- | --- |
| `video_id`, `id` | video identifier |
| `video_url`, `url` | video full url |
| `video_title`, `fulltitle` | video full title |
| `title` | extracted music title from video title (Navjaxx - **Fading Light** (Slowed)) |
| `artist` | extracted music artist from video title (**Navjaxx** - Fading Light (Slowed)), or else `channel` |
| `album` | album from the description of auto generated music uploads, or else `channel` `🆕 v8.9.0` |
| `genre` | music genre, automatically set to Nightcore when the video title contains "nightcore" |
| `ext` | format container extension (mp4, m4a, webm), added automatically if not specified |
| `channel_fulltitle` | channel full name |
| `channel`, `uploader` | channel name (excluding " - Topic") |
| `channel_id`, `uploader_id` | channel id |
| `channel_url`, `uploader_url` | channel url |
| `timestamp` | UNIX timestamp of the video, milliseconds since epoch |
| `upload_date` | upload date of the video, converted to local time (yyyyMMdd) |
| `release_date` | release date from the description of auto generated music uploads (yyyyMMdd), or else `upload_date` `🆕 v8.9.0` |
| `view_count` | view count of the video |
| `like_count` | like count of the video |
| `description` | video description, links are wrapped in a markdown style |
| `duration` | video duration in seconds (204) |
| `duration_string` | video duration formatted (3:24) |
| `playlist_title` | title of the playlist containing the video |
| `playlist_id` | id of the playlist containing the video |
| `playlist` | `playlist_title` if available, or else `playlist_id` |
| `playlist_count` | total videos count in the playlist |
| `playlist_index` | index of the video in the playlist, starts at 0 |
| `playlist_autonumber` | position of the video in the playlist, starts at 1 |
| `none` | empty field, useful for tags to override any other settings |

Examples:

```bash
# [04] music title [(channel name)]
[%(playlist_autonumber)s] %(title)s [(%(channel)s)]

# saving to separate folders
# music playlist/02. music title.m4a
%(playlist)s/%(playlist_autonumber)s. %(title)s.%(ext)s
```

### Caching & Offline Playback {#caching}

Streamed videos and audios are cached, so they play offline later without downloading. Cached videos start instantly even when you're online.
A cache priority system decides what to keep when cleaning up, so your important stuff stays.

- Every cached video has a priority (VIP / High / Normal / Low / Disable). Cleaning starts from the bottom, and VIP items are never deleted automatically.
- Private and deleted YouTube videos are automatically set to VIP, so you never lose them.
- Info of private and deleted videos can still be shown, thanks to [Filmot](https://filmot.com/).

[`⚙️ Configure Cache Limits ↗`](/settings/8-advanced-settings/#cache-limits)

You can also cache ahead of time, without saving any files to your downloads folder.
Use "Cache" from the menu of a video, a YouTube playlist, or a Namida YouTube playlist, pick audio only or a video quality, and the videos are ready for offline playback. Tasks show up in the [`📄 Downloads page ↗`](/pages/youtube/#downloads) like downloads. `🆕 v7.4.0`

::: callout info
Items cached this way get the normal priority, set them to VIP if you want to make sure they are never cleaned up.
:::

### Namida & Account {#namida-account}

Your YouTube data lives in two separate places:

- **Namida**, kept on your device and works without signing in: watch history, most played, favourites, playlists and subscribed channels (with groups).
- **Account**, your signed-in account's live data: home feed, notifications, subscriptions, playlists and watch history.

The app labels them Local and YouTube, in the YouTube tab sections and in the "Add to Playlist" sheet. [`📄 YouTube Sections ↗`](/pages/youtube/#sections)

### Playlists {#playlists}

There are 3 kinds of playlists in Namida:

1. **Local playlists**, your normal library playlists, see [`🎉 Playlists & History feature ↗`](/features/playlists-history/).
2. **Namida YouTube playlists**, playlists of YouTube videos, stored inside Namida.
3. **Account YouTube playlists**, your account playlists, useful to access them instantly. You can also save them as Namida YouTube playlists, so videos don't get randomly removed (as YouTube usually does).

How actions map to them:

- While browsing a public/unlisted YouTube playlist, open the menu and use "Save to library", this adds it to your account playlists (3).
- While browsing a YouTube playlist or your account playlists, open the menu and use "Import playlist", this adds it as a Namida YouTube playlist (2).
- A local track's "Add to Playlist" adds to local playlists (1).
- A YouTube video's "Add to Playlist" adds to Namida YouTube playlists (2) if the Local tab is selected, or to your account playlists (3) if the YouTube tab is selected. The Local tab has its own "Add tracks at the beginning" switch.
- A local track that has a YouTube link can be added to YouTube playlists too, open its dialog and press the menu button beside "Open in Youtube view", this gives the [video menu](/tips/#video-menu) for it. `🆕 v7.4.0`

Editing one of your own account playlists from its menu also lets you choose "Add new videos to the top", press the settings icon beside the privacy chips. `🆕 v7.4.0`

Saving, editing and deleting your account playlists needs a membership, while browsing them, creating new ones and adding videos is free. [`📄 Membership ↗`](/membership/#benefits)

### SponsorBlock {#sponsorblock}

Skips sponsor segments in videos using community data from [SponsorBlock](https://sponsor.ajay.app/). Segments and heatmap are also shown on the seekbar. You can choose which categories to skip and how. [`⚙️ Configure SponsorBlock ↗`](/settings/5-youtube-settings/#sponsorblock)

The same segments can be cut out of your downloads. `🆕 v7.4.0` [`🎉 Removing Sponsor Segments ↗`](#sponsorblock-downloads)

### Return YouTube Dislike {#return-youtube-dislike}

Shows the dislike count on videos using [Return YouTube Dislike](https://returnyoutubedislike.com/). [`⚙️ Configure RYD ↗`](/settings/5-youtube-settings/#return-youtube-dislike)

### Accounts {#accounts}

Sign in to your account to get personalized related videos and mixes, and to interact with videos. It can also improve download speed and fix some playback issues.
Brand accounts under the same Google account can each be signed in separately. [`⚙️ Configure Accounts ↗`](/settings/5-youtube-settings/#accounts)
While signing in, pick which profile to use (your channel or a brand account). An expired account shows a Sign in button to sign it in again. `🆕 v8.8.0`

Likes, your playlists, subscriptions and notifications are free once signed in, some other account features need a membership. [`📄 Membership ↗`](/membership/#benefits)

### Comments {#comments}

Full comments support with replies. You can prefer top comments or newest comments first. [`⚙️ Configure Comments ↗`](/settings/5-youtube-settings/#comments)

Reading comments is free, writing and liking them needs a membership. [`📄 Membership ↗`](/membership/#benefits)

Channel custom emojis, voice replies (shown as their transcript) and the "comments paused" notice are all shown. Closing the comment sheet with unsent text asks before discarding it. `🆕 v7.4.0`
Gifs in comments show too (tap one to view or save it), and replies to replies open with their own Replies button. `🆕 v8.9.0`

### Takeout Import {#history-import}

You can import your watch history from YouTube takeout files (both json and html formats work). It gets merged into Namida history like any local listen.
The same takeout can also bring your favourites (liked videos) and playlists (as Namida YouTube playlists), you choose what gets imported. `🆕 v8.2.0`
Subscriptions can come from the same takeout too, they become your subscribed channels. `🆕 v8.4.0`
Your playlists and subscribed channels can be imported from takeout too, right in the [`📄 YouTube Channels Page ↗`](/pages/youtube/#channels) & [`📄 YouTube Playlists Page ↗`](/pages/youtube/#playlists). [`⚙️ Configure History Import ↗`](/settings/7-backup-restore-settings/#import-data)

::: callout tip
Signing in gives live access to your subscriptions and playlists, which can be better than importing them manually.
:::

---

### Related Settings {#related-settings}

- [⚙️ YouTube Settings](/settings/5-youtube-settings/)
- [⚙️ SponsorBlock](/settings/5-youtube-settings/#sponsorblock)
- [⚙️ Return YouTube Dislike](/settings/5-youtube-settings/#return-youtube-dislike)
- [⚙️ Backup & Restore, for history import](/settings/7-backup-restore-settings/#import-data)
- [🎉 Subtitles feature](/features/subtitles/)

---

<sub>Author: @MSOB7YY<br>Writer: @claude</sub>
