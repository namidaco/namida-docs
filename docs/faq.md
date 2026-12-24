---
title: "FAQ"
description: "Frequently Asked Questions"
collapsible: questions
toc: false
---

# Frequently Asked Questions

### Do I need to pay to use YouTube? {#youtube-membership}

No. Searching, playing, liking, downloading, browsing your playlists and most other things are free.

- A membership unlocks some newly added YouTube features (on top of supporting the project). They only make sense when signed in to your account.
- Get it through [Patreon](https://patreon.com/namidaco). Donations through [kofi](https://ko-fi.com/namidaco) or [buymeacoffee](https://buymeacoffee.com/namidaco) get a coupon by email (which can take a few days).
- Sign in from Settings -> Youtube -> Manage Your Accounts -> Add account. [`⚙️ Configure Accounts ↗`](/settings/5-youtube-settings/#accounts)
- See [Membership](/membership/) for what it unlocks and how to get it.

### YouTube is slow or broken {#youtube-broken}

YouTube updates can break clients from time to time, fixes are available in beta first.

1. Try the latest [beta release](https://github.com/namidaco/namida-snapshots/releases).
2. Sign in to your account, it can improve download speed and fix some playback issues. [`⚙️ Configure Accounts ↗`](/settings/5-youtube-settings/#accounts)
3. Disable any VPN, custom DNS or proxy.
4. If YouTube is restricted in your area, try a different VPN instead, or set a proxy with the `PROXY_URL` [flag](/settings/8-advanced-settings/#flags) `🆕 v8.6.0`.
5. Still doesn't play? Send the logs (they show which JS player failed) with "Report an issue". [`📄 About Page ↗`](/pages/other/#about)
6. Then open the YouTube flags, press `RESET_YOUTUBE_SESSION`, and make sure `INNERTUBE_CLIENT` is set to Default. [`⚙️ Configure YouTube Flags ↗`](/settings/5-youtube-settings/#flags)

### What do Local and YouTube mean in the YouTube tab? {#youtube-local-vs-account}

They are where a section's data comes from, tap the selected section again to switch.

- Local is your Namida data, kept on your device and available without signing in (not related to your local music library).
- YouTube is your signed-in account's live data.

The two are separate, a playlist made in Namida doesn't show in your account and the other way around.
"Import playlist" copies an account playlist into Namida. [`🎉 Namida & Account ↗`](/features/youtube/#namida-account)

### Why can't local tracks and YouTube videos play in the same queue? {#local-youtube-queue}

The local library and YouTube are two separate sections, and only one queue plays at a time. Playing or adding one kind while the other is playing replaces the queue (turn on the `ASK_BEFORE_REPLACING_QUEUE` [flag](/settings/6-extras-settings/#flags) to get asked first).

They are kept apart because each kind works differently:

- Each has its own player and its own menu of actions. The YouTube player shows video info, comments and related videos (turn off [Youtube-style Miniplayer](/settings/5-youtube-settings/#miniplayer) to use the local style player for videos too).
- YouTube needs a network connection and its durations aren't always known before playing, while local tracks play from your device.
- Each has its own history, stats and playlists.

What the split gives you:

- Every action works on every item in a list (selecting, adding to playlists, editing tags, etc). In a mixed queue, some would be disabled or work for only part of the items, which gets confusing.
- One card style per list. A mixed queue would show two styles in one list, or videos made to look like tracks (which is confusing too).

What you miss:

- Adding a video after a track, or a track after a video.
- Playlists with both kinds (library playlists hold tracks, Namida YouTube playlists hold videos). [`🎉 YouTube Playlists ↗`](/features/youtube/#playlists)

To bring a video into your library, simply download it with "Add audio to local library" on, the file becomes a normal track that joins any queue or playlist. [`🎉 Downloads ↗`](/features/youtube/#downloads)

Listening parties are the exception, a party queue holds both kinds. [`🎉 Party Queue ↗`](/features/party/#queue)

::: callout warning
A mixed queue can still be turned on, but it's not recommended (it's buggy, and many actions work for only part of the queue). Go to the [User Data](/storage-paths/#user-data) folder, edit `namida_settings.json` and add `"mixedQueue": true` (with Namida closed).
:::

### Sync devices can't find or connect {#sync-troubleshooting}

1. Make sure both devices run the same Namida version and are on the same network. Guest networks and some routers keep devices apart, and a VPN can get in the way too.
2. Device not found? Connect by IP instead (using the address shown under Server on the other device). [`🎉 Connect by IP ↗`](/features/sync/#connect-by-ip)
   - On iOS and macOS, allow Namida in Privacy & Security -> Local Network (turn it off and on again if it's already allowed). `🆕 v8.5.0`
3. Found, but connecting fails or times out? A firewall on the server device is blocking Namida, allow it:
   - Windows: press "Allow through firewall" on the Sync page (shown under the server when the firewall blocks it) `🆕 v8.6.0`. Or set your network to Private, then allow Namida in Windows Security -> Firewall & network protection -> Allow an app through firewall.
   - Linux with ufw: `sudo ufw allow 62310/tcp`
   - Linux with firewalld: `sudo firewall-cmd --permanent --add-port=62310/tcp && sudo firewall-cmd --reload`
   - If the device isn't found either, allow `5353/udp` the same way.
4. Worked before and suddenly stopped? Turn your network adapter off and on again, or restart the device.
5. Still stuck? Press Diagnostics on both devices, and share both reports in a [GitHub issue](https://github.com/namidaco/namida/issues). [`🎉 Diagnostics ↗`](/features/sync/#diagnostics)

### Where do lyrics come from? {#lyrics-source}

- [LRCLIB](https://lrclib.net)
- [KuGou](https://lyrics.kugou.com) `🆕 v7.0.0`

See [Lyrics](/settings/6-extras-settings/#lyrics) for the full lookup order.

### Can I change the lyrics source? {#change-lyrics-source}

Not directly, but you can provide your own lyrics per track:

- Long press the lyrics icon in the player and add an LRC file, or paste the lyrics in the lyrics tag using the tag editor.
- Or write and sync them yourself. `🆕 v8.2.0` [`🎉 Lyrics Editor ↗`](/features/lyrics-editor/)
- Or embed any of them into the track, from their ⋮ menu in the same list. [`🎉 Lyrics Picker ↗`](/features/playback/#lyrics-picker)
- Put an `.lrc` or `.elrc` file next to the song with the same filename, or in one of your [lyrics folders](/settings/6-extras-settings/#lyrics-folders). Subtitle files (`.srt`, `.vtt`, `.sbv`, `.ssa`, `.ass`) and `.txt` for plain lyrics work too.
- Set [Prefer embedded lyrics](/settings/6-extras-settings/#lyrics) depending on where you usually keep them.

### I added lyrics but they don't show (or keep showing old ones) {#lyrics-not-showing}

Namida caches the lyrics it finds for a track, and the cached copy wins over anything you add later.
Setting the [Lyrics Save Location](/settings/6-extras-settings/#lyrics-save-location) to Track folder or Lyrics folders avoids this (files there are checked before the cache). Otherwise, delete the cached copy:

1. Long press the lyrics icon in the player.
2. All lyrics found for this track are listed, labeled with its source (`Cache` / `Local` / the provider name / the embedded tag). The ones in use are marked Active.
3. Open the ⋮ menu on the cached one and press Delete.
4. Press done, the new lyrics get picked up.

Or simply tap the lyrics you want and press Save.

If they still don't show, check [Prefer embedded lyrics](/settings/6-extras-settings/#lyrics):

- **Always**, if the file has embedded lyrics, nothing else is looked at. Pick it if you pasted lyrics in the tag, Never if you added an `.lrc` file.
- **Synced** (default), same as Always, but only when the embedded lyrics are synced. `🆕 v8.2.0`
- **Never**, the order is: cached lyrics -> `.lrc` file next to the track or in lyrics folders -> embedded tag -> `.txt` files -> online databases. If the Lyrics Save Location is Track folder or Lyrics folders, the `.lrc` file is checked before the cached lyrics instead.

::: callout tip
Also make sure the `.lrc` file sits next to the track and has the same filename, and that the [Lyrics Source](/settings/6-extras-settings/#lyrics) is not set to Internet only.
:::

### Can I quickly switch between embedded lyrics and lyrics files? {#switch-lyrics}

Not per track. [Prefer embedded lyrics](/settings/6-extras-settings/#lyrics) is a global option, so the lyrics you get stay predictable. Instead:

- If you switch to see the romanization or the translation, put them all in one file. Lines with the same time show together, each extra line under the original one. [`🎉 Translations ↗`](/features/playback/#lyrics-translations)
- Romanization can also be added automatically. [`⚙️ Configure Romanization ↗`](/settings/6-extras-settings/#romanization)
- To change the global option quickly, long press the lyrics button in the player (right click on desktop). It shows there when the track has embedded lyrics. [`🎉 Lyrics Picker ↗`](/features/playback/#lyrics-picker)

### Can I use a custom app icon? {#custom-app-icon}

You can pick from the icons that ship with Namida, but a fully custom one is not possible (the system only allows icons that are already built into the app).
See [App Icon](/settings/4-customization-settings/#app-icon), where you can also submit an icon, or use a launcher that supports icon packs.

### Why does an album show up more than once? {#duplicated-albums}

Its tracks don't all have the same Album Artist tag (one track with a different or empty album artist is enough to split it).
Albums are grouped by their name and album artist by default, plus any other field added in Album Identifiers (like Year).

To fix it, either:

- Select all the album's tracks and set the same Album Artist in the tag editor. [`🎉 Multiple Tracks Editing ↗`](/features/tag-editor/#multiple)
- Or remove Album Artist from the Album Identifiers and re-index when asked, so albums group by name only (but different albums with the same name get merged). [`⚙️ Album Identifiers ↗`](/settings/2-indexer-settings/#album-identifiers)

### Tag edits don't show in other players or synced devices {#tag-edits-not-showing}

Turn off "Keep file dates" from the tag editor -> date icon at the top right, then edit those tracks again.
"Keep file dates" (on by default) keeps a file's original date after editing its tags, but syncing apps (Syncthing, etc) and many players notice an edit only when the file date changes. [`🎉 Keep File Dates ↗`](/features/tag-editor/#keep-file-dates)

### Why aren't smart playlists treated as normal playlists? {#smart-playlists}

They are a different thing. A smart playlist is only a set of rules, and its tracks are found only when you open it.

- Listing them with normal playlists means finding the tracks of every smart playlist all the time, which would easily hurt performance.
- Tracks can't be added to a smart playlist manually (the rules decide what's in it). Mixing them with normal playlists would make that confusing.

See [`🎉 Smart Playlists feature ↗`](/features/smart-playlists/)

### Is there a LastFm scrobble feature? {#lastfm}

No, and not planned. Use [PanoScrobbler](https://github.com/kawaiiDango/pano-scrobbler), see [Not Planned](/not-planned/#lastfm).

### Is there a Discord Rich Presence (RPC) feature? {#discord-rpc}

Yes, turn on Discord Rich Presence in Extras settings. `🆕 v8.4.0` [`🎉 Discord Rich Presence ↗`](/features/system-integration/#discord)

### Why doesn't Discord show the track artwork? {#discord-artwork}

Discord only shows images from an online link, it can't take an image from your device.

- Local tracks show the Namida icon, since their artwork only exists on your device.
- YouTube videos show their thumbnail on desktop only. There the Discord app turns the link into an image, while on Android and iOS Namida talks to Discord directly, where that needs your Discord login token (what unofficial apps use, and it has a risk getting your account banned).

Apps that show local artwork either search the track on online services (sending its title, artist and album) or pass the image through their own server. Namida does neither, your library stays on your device.
On desktop, [Music Presence](https://github.com/ungive/discord-music-presence) works with Namida and shows local artwork (through its own server). [`🎉 Discord Rich Presence ↗`](/features/system-integration/#discord)

### Can I use my AutoEq or Equalizer APO settings? {#equalizer}

Yes, import your `ParametricEQ.txt` file, or paste it with Import -> From clipboard in the equalizer.
For a system wide equalizer that also works for other apps, use [Equalizer314](https://f-droid.org/en/packages/com.bearinmind.equalizer314) or [RootlessJamesDSP](https://f-droid.org/en/packages/me.timschneeberger.rootlessjamesdsp) on Android (but they don't apply while USB direct access is in use). [`🎉 Equalizer ↗`](/features/playback/#equalizer)

### Android asks for USB DAC access every time I plug it in {#usb-dac-permission}

Android forgets the access once the DAC is unplugged, unless Namida is set as the DAC's default app in that dialog.
Android only offers "always" for DACs without a microphone (since Namida doesn't ask for microphone access). Nothing is wrong with your DAC. [`🎉 USB Direct Access ↗`](/features/playback/#usb-direct)

### Is there A-B repeat? {#ab-repeat}

Yes, with bookmarks. Add a bookmark at each point, long press a tick on the seekbar to open the list, then mark the first as Start and the second as Stop. Set the repeat mode to [Repeat Current Track](/features/playback/#repeat-modes) to keep looping between them. `🆕 v8.6.0` [`🎉 Bookmarks ↗`](/features/playback/#bookmarks)

### Can't install the APK {#cant-install-apk}

Android and phone makers block many apps from outside the stores, so this isn't specific to Namida. Check these in order:

- **Unverified developer warning:** open Settings -> System -> Developer options -> Apps from unverified developers, then turn on "Allow apps from unverified developers". Android makes you wait 24 hours once. Pick "Allow indefinitely" at the end, otherwise updates will fail later.
- **Play Protect** (the dialog says the app was blocked or wasn't scanned): tap "More details" then "Install anyway". If it keeps blocking, open Play Store -> profile icon -> Play Protect -> settings icon, and turn off "Scan apps with Play Protect", then install and turn it back on.
- **Samsung:** turn off Settings -> Security and privacy -> Auto Blocker.
- **Install is not allowed:** allow "Install unknown apps" for the app opening the APK (browser or file manager).
- **"App not installed":** free some storage, download the APK again (**with another browser**), and make sure it isn't older than your installed version.
- **Namida installed from another source:** back up, uninstall it, then install again (different signatures can't update each other).
- **Last try:** the `armeabi-v7a` APK (doesn't work on phones that only run 64 bit apps).

See [`📒 Installation Guide ↗`](/installation/#android) for which file to download.

### Is Namida available on Google Play or F-Droid? {#google-play}

No, and not planned.
See Not Planned for the reasoning on [Google Play](/not-planned/#google-play) and [other stores](/not-planned/#app-stores), and [`📒 Installation Guide ↗`](/installation/#android) for where to get it.

### Is Spotify supported? {#spotify}

No, and not planned. Importing your Spotify history and favourites (liked songs) is supported, but that's all. See [Not Planned](/not-planned/#spotify) for the reasoning and alternatives.

### Can I import my Spotify or Apple Music playlists? {#spotify-playlists}

Not directly, their data exports bring only your history and favourites. Move your playlists to YouTube Music instead, then sign in inside Namida to play them. [`📒 Import Guide ↗`](/guides/beginner/#import-data)

### Are CUE sheets supported? {#cue-sheets}

No, and not planned. Split the album into separate tracks once, it doesn't lose any quality. See [Not Planned](/not-planned/#cue-sheets) for the reasoning. [`📒 Split a CUE album ↗`](/guides/medium/#split-cue)

### Can I remove missing tracks from history and playlists? {#delete-missing-tracks}

No, and not planned. Playing a missing track skips to the next one after a few seconds, and if the files were only moved or renamed, update their paths instead. See [Not Planned](/not-planned/#delete-missing-tracks) for the reasoning. [`📒 Missing Tracks Guide ↗`](/guides/medium/#missing-paths)

### Some FLAC files go silent at some point {#flac-silent}

The file has a damaged spot, usually from a bad download or rip.
Try the latest [beta release](https://github.com/namidaco/namida-snapshots/releases) first, it plays past damaged spots with a short gap instead of going silent.

To repair the file itself, re-encode it with ffmpeg, which skips the damaged spot and writes a clean copy:

```bash
ffmpeg -y -i "path/to/file.flac" -map 0 -c:a flac -compression_level 5 -c:v copy "path/to/output.flac"
```

`flac -t "path/to/file.flac"` tells whether a file is damaged.

### Why was Namida created? {#why-namida}

well hmmmm i just always wanted a good music player that links local library with youtube videos (to play MVs) and also to have waveform bar (and silly reason to show non squared artworks as is).
and there was no good players really for me, 
was mainly using Stellio player and many inspirations actually came from it (like side drawer / waveform).
and before namida i tried working on harmonoid for a little bit before starting namida

::: timeline
== "Apr 2022"
pc obtained
== "Apr 2022 - Nov 2022"
learning various things including flutter (for apps), blender (3d modeling/animations), UE5 (game landscapes) and others
== "Nov 2022 - Jan 2023"
tried working on new harmonoid ui which didn't work out in the end
== "19 Jan 2023"
took the decision and created namida project and started dev (i sucked but there was improvement over time)
== "5 Oct 2023"
v1 after daily work and crazy passion
== "Oct 2023 - Now"
still daily improving it ^^
:::

### What does Namida stands for? {#name-meaning}

nothing interesting i js suck with names and namida just felt suitable, couldn't think of any other good name..
and yeah it means tears but in my mind nami is related to water ocean rain wave etc so it's kinda vibey

---

<sub>Author: @MSOB7YY<br>Writer: @claude</sub>
