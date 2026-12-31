---
title: "Media Servers"
description: "Index your servers like normal folders"
---

# Media Servers

Multi library support, your library can mix local files with content from your servers.

### Supported Servers {#supported}

- Subsonic (including Navidrome and compatible servers)
- Jellyfin
- Plex `🆕 v8.8.0`
- WebDAV
- SMB (network shares)
- FTP & SFTP `🆕 v8.2.0`
- Storage Access Framework on Android, for folders from other apps (RSAF, Google Drive, Nextcloud, file managers, etc) `🆕 v8.2.0`

### How It Works {#how}

A server is added as a library folder in the indexer. Enter the server address and credentials, pick a library or share (if the server supports it), and Namida indexes it like any other folder. Tracks appear next to your local ones in every tab. [`⚙️ Configure Folders ↗`](/settings/2-indexer-settings/#folders-to-scan)
For Plex, enter the server address, press Sign in and approve it in the browser.
Storage Access Framework folders are picked from the system file picker instead. Folders without a file path (like USB drives) become one too when added.
Other apps are in the side menu (☰) of the file picker. Only apps that allow picking folders show up there. For the ones that don't (like Proton Drive), RSAF can be used instead.

Server videos are indexed only with [Include Videos](/settings/2-indexer-settings/#include-videos) on, and a video named like a track in the same server folder plays as its video. `🆕 v8.6.5` [`🎉 Videos ↗`](/features/library-indexing/#videos)

For Subsonic servers, tracks without their own artwork fall back to the album artwork.

Server tracks keep their folder structure in the Folders tab. `🆕 v8.2.0`

::: callout info
FTP servers download parts of each file temporarily for indexing. Use a stable connection (preferably Wi-Fi to avoid high data usage).
:::

Lyrics stored on Jellyfin, Subsonic and Plex servers show as the track's embedded lyrics (Subsonic needs a server supporting OpenSubsonic lyrics, like Navidrome). `🆕 v8.4.0`

### Playback Reports {#playback-reports}

`🆕 v8.2.0`

Subsonic and Jellyfin servers see what you're playing and count your plays. Plex servers only count your plays. Listens made offline are sent to Subsonic and Plex servers once you're back online. On by default, turn it off with the `SERVER_PLAYBACK_REPORTS` flag. [`⚙️ Integrations Flags ↗`](/settings/6-extras-settings/#integrations)

### Server Playlists {#playlists}

Playlists from your servers can be auto imported on library refresh, see the [`🎉 Playlists & History feature ↗`](/features/playlists-history/#playlists).

### Offline Caching {#offline-caching}

`🆕 v7.4.0`

Keep server tracks on your device to play them offline. Open the menu of a track, an album, a playlist or a selection, and press "Cache". Tracks are always streamed and saved as the original file, even when the server is set to transcode them (like Subsonic can).

- Server tracks that aren't cached yet show a small download icon on their artwork.
- While caching, the artwork shows a progress ring, and an icon appears in the app bar. Press it for the list of tasks (pause / resume / retry / cancel).
- On Android, a notification shows the progress. 
- The notification when it's done follows [`⚙️ Download notifications ↗`](/settings/5-youtube-settings/#downloads).
- Tasks without a connection wait and continue once it's back.

Cached tracks play from the device, even offline. Most streamed tracks are kept too (they get cleaned up once the server cache is full), but the ones you cached yourself are never deleted automatically. [`⚙️ Configure Server Cache ↗`](/settings/8-advanced-settings/#cache-limits)

::: callout info
The server cache sits in [User Data](/storage-paths/#user-data)`/Servers Cache`.
To remove a single track from it, open its menu, then Advanced, then Clear.
:::

---

### Related Settings {#related-settings}

- [⚙️ Indexer, List of Folders](/settings/2-indexer-settings/#folders-to-scan)
- [⚙️ Advanced, Cache Limits](/settings/8-advanced-settings/#cache-limits)
- [⚙️ Advanced, Clear Caches](/settings/8-advanced-settings/#clear-caches)
- [⚙️ Extras, Integrations](/settings/6-extras-settings/#integrations)

---

<sub>Author: @MSOB7YY<br>Writer: @claude</sub>
