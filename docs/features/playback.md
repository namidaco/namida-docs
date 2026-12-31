---
title: "Playback"
description: "Queues, effects, videos and lyrics"
---

# Playback

Everything you expect from a music player, plus some extras.

### Queue System {#queue}

A persistent and reliable queue system, your sessions are saved for later usage. Also:

- Repeat modes, including repeat for N times and a shuffle flavor, see [below](#repeat-modes).
- Shuffle is a toggle, separate from the repeat mode. `🆕 v7.1.0`
  - Turning it on shuffles the queue with the playing track first, turning it off restores the original order. Playback is never interrupted.
  - While on, new queues start shuffled, with the track you pressed first. A queue that starts over after its last track gets reshuffled too.
  - It persists between sessions and is the same toggle everywhere: queue, home screen widget and media controls.
- Stop after any track, open a queued track's menu and choose "Stop after this track" (choose it again to cancel). `🆕 v7.0.0`
  - For the playing track, there's also a notification button, an artwork gesture action and `Ctrl` + `Space`. `🆕 v8.2.0`
- Insert after latest inserted, for stacking several tracks in order.
- Search inside the queue with the search icon at its top (best matches first), tap a result to jump to it. `🆕 v8.4.0`
- With [Ask before replacing the queue](/settings/3-playback-settings/#queue) on, playing something new asks what to do with the queue (replace / keep / add the new tracks next, after or last). The "Play (Choose)" gesture action always asks. `🆕 v8.2.0`
- Play modes when playing from search (selected track only / search results / album / first artist / first genre).
- Recommended & Similar Release Date, add tracks you usually listen to with the current one, or released around the same time. [`🎉 Tracks Generation ↗`](/features/playlists-history/#generation)

The queue's bottom row packs more than it looks:

- The clear button removes what you pick (duplicates / everything before / everything after / all except the current track).
- The add button generates and adds tracks:
  - Local (Random / Time Range / Moods / Ratings / Similar Release Date / Similar Discover Date / Similar Time Range / Similar Tracks / Recommended).
  - YouTube (Random / Time Range / Mix / Similar Release Date / Similar Discover Date / Similar Time Range / Recommended).
- A jump button scrolls right to the current track.
  - Queues open at the playing track and follow it as it changes, until you scroll away (the jump button starts following again). `🆕 v8.2.0`
- In a queue mixing tracks and videos, the add to playlist button asks whether to add the tracks or the videos.
- The shuffle button has 3 modes, the first tap asks which one and long press changes it later. Lines inside the button show the chosen mode. `🆕 v8.4.0`
  - Shuffle On/Off, the toggle above, the button stays highlighted while it's on.
  - Shuffle Next, shuffles the upcoming tracks once.
  - Shuffle All, shuffles the whole queue once.

[`⚙️ Configure Playback ↗`](/settings/3-playback-settings/)

### Repeat Modes {#repeat-modes}

Press the repeat button in the player to pick one:

- **Stop on Last Track**, playback pauses after the last track. [`⚙️ Jump to First Track After Finishing Queue ↗`](/settings/3-playback-settings/#jump-to-first)
- **Repeat Current Track**, the current track plays again and again.
- **Repeat for N times**, the current track repeats N times, then the next one plays.
- **Repeat All Queue**, the queue loops.
- **Repeat All Queue (Shuffle)**, the queue is reshuffled every time it ends.

To loop only part of a track (A-B repeat), mark two [bookmarks](#bookmarks) as Start and Stop.

In a [listening party](/features/party/#queue), the room has its own repeat mode that everyone follows.

### Audio Effects {#effects}

Crossfade (with [smart & beat matched](#beat-matching) styles), Play/Pause fade effect, Gapless playback, Skip silence, a parametric [Equalizer](#equalizer), [Sound effects](#sound-effects) and Loudness Enhancer. [`⚙️ Configure Effects ↗`](/settings/3-playback-settings/#crossfade)
Crossfade is part of the membership, or unlock it with an [egg](/membership/#eggs). [`📄 Membership ↗`](/membership/#benefits)

Looking for visual effects and visualizers instead? See [`🎉 Effects & Visualizers ↗`](/features/effects/)

### Smart & Beat Matching {#beat-matching}

`🆕 v8.2.0`

Crossfade's Style option changes how automatic crossfades happen:

- **Default**, starts the crossfade the set amount of seconds before the track ends.
- **Smart**, starts the crossfade where the track fades out or ends, and skips the silence at the start of the next one.
- **Beat matching**, does what Smart does, and also matches the tempo and lines up the beats of both tracks. While it's on, shuffle prefers tracks with a close tempo and a compatible key.

[Skip Silence](/settings/3-playback-settings/#skip-silence) is not part of these styles, it skips silent parts anywhere in a track, with or without crossfade.

::: callout info
Beat matching works like Smart when:

- One of the tracks has no steady beat, or their tempos are too far apart.
- One of the tracks plays with a video.
- Skip Silence is on.

A [listening party](/features/party/#player) always uses the Default style.
:::

Upcoming tracks are analyzed in the background (BPM and key tags are used when present).
To analyze the whole library at once, or write the analyzed BPM into tracks missing it, use the `ANALYZE_RHYTHM` flag in [Advanced settings](/settings/8-advanced-settings/#flags). [`⚙️ Configure Crossfade ↗`](/settings/3-playback-settings/#crossfade)

Track info shows the analyzed BPM and key of tracks whose tags have none. The analyzed BPM follows the usual tempo of the track's genre, like 172 instead of 86 for drum & bass. `🆕 v8.4.0`

See [`📒 DJ Guide ↗`](/guides/namider/#dj-mix) for the steps to play your library with beat matching.

### Sound Control {#sound-control}

Press the audio effects icon in the player, the Sound Control tile at the top of settings, or [Sound Control](/settings/3-playback-settings/#sound-control) in playback settings.
From top to bottom:

- [Output device](#output-device), [Bit-perfect](#bit-perfect) and [USB direct access](#usb-direct) (or [Exclusive mode](#exclusive-mode) on desktop). `🆕 v7.8.0`
- [Audio path](#audio-path), and what Bit-perfect and USB direct access turn off. `🆕 v7.8.0`
- Normalize audio. [`⚙️ Configure Normalize Audio ↗`](/settings/3-playback-settings/#normalize-audio)
- Two tabs:
  - **Global**, applies to everything you play.
  - **Item**, applies to the current track or video only, anything you don't change there follows Global (a small icon shows when it has its own settings). Press reset to fall back to global, or turn on "Force use Global Config" to ignore per item settings.
  - Press the save icon on a tab to save its settings as a preset, tap a preset to apply it to the open tab, or long press it (or tap the selected one) for more options (save over / rename / delete). `🆕 v8.2.0` The Default chip restores original values (Global means app default, Item means back to following global). `🆕 v8.6.0`
  - Long press (or right click) the audio effects icon in the player to apply or save a preset without opening Sound Control (Global / Item). `🆕 v8.8.0`
  - That menu has a volume slider too. On desktop, hovering over the icon shows the slider, and the mouse wheel on the icon changes the volume. `🆕 v9.0.0`
- **Mono audio**, both sides play the same sound. `🆕 v7.8.0`
- [Sound effects](#sound-effects). `🆕 v8.2.0`

Both tabs carry Skip Silence `💻 Android+Linux only`, Pitch (as a percentage or in semitones), Speed, Volume, Loudness Enhancer and the [Equalizer](#equalizer) with its presets.
Press 432Hz beside Pitch to tune playback to 432Hz, and press Pitch beside Speed to make the pitch follow the speed.

::: callout tip
Tap a value icon to type it precisely instead of dragging the slider.
:::

### Equalizer {#equalizer}

`🆕 v7.8.0`

A parametric equalizer with as many bands as you want, on every platform. Old settings and presets carry over.

- Drag a band on the curve to tune it, or long press an empty spot to add one. The selected band's controls show under the curve (frequency / gain / Q wheels). `🔄 v8.9.0` A Sliders view is there too.
- Any band type (peak / shelf / low pass / high pass / notch, etc), on both channels or just one.
- Auto preamp and a limiter (when supported) keep boosts from distorting.
- Built-in or your own presets, each can follow one or more [output devices](#output-device). Long press a preset or tap the selected one for more options (use for current device / devices already using it / save current bands / rename / delete).
- Devices without a preset share one equalizer, so switching back to them restores it.
- Import from [AutoEq](https://autoeq.app) or Equalizer APO, or export as Equalizer APO text.

::: callout info
On Windows, only Peak bands for now.
On desktop, a preset follows a device only when you pick that device in [Output Device](#output-device) (System default counts as one device).
On Android, long press "Open App" to pick an external equalizer app.
:::

### Sound Effects {#sound-effects}

`🆕 v8.2.0` `💻 Android only`

At the bottom of Sound Control, tap one to turn it on, drag across it to set its intensity.

- **Headphones**: crossfeed & virtual surround.
- **Tone**: bass enhancer, tube warmth & compressor.
- **Space**: reverb, echo, chorus & 8D audio.
- **Instrumental**, lowers the vocals.

The bass enhancer lifts the bass and adds harmonics so small speakers sound deeper. For a stronger bass boost, add a Low shelf band in the [equalizer](#equalizer).

### Output Device {#output-device}

`🆕 v7.8.0`

Pick where Namida plays, it's remembered for when the device reconnects.
On desktop, a busy output device pauses playback with a message (instead of skipping every track), and a missing one is replaced by the system default until it's back.

#### Bit-perfect {#bit-perfect}

The file reaches your output device exactly as it's stored, nothing changes it on the way.

- **Android**: needs Android 14+ and an output that supports it (usually a USB DAC), or [USB direct access](#usb-direct) on any version.
  - A USB DAC without bit-perfect support plays through Android's normal output instead. This isn't bit-perfect, so Namida's effects keep working and Android's volume and effects still apply.
- **Windows, Linux & macOS**: every effect is skipped, and only Namida uses the output device while playing.
- **iOS**: every effect is skipped, and the output follows each track's sample rate (with a short gap between tracks of different rates). `🆕 v8.5.0`

Anything that changes the audio (like the equalizer or speed) is turned off while Bit-perfect is on.

::: callout warning
On Android, some DACs ignore the volume and play bit-perfect tracks at full volume. Bit-perfect stays off on any DAC that may do this until you tap the Bit-perfect card and confirm (the volume works normally until then). Take off your headphones or turn down your amp before confirming. `🔄 v9.0.0`
:::

Not using Bit-perfect? Playback still got better for everyone, see [Audio Quality](#audio-quality).

#### USB Direct Access {#usb-direct}

`💻 Android only`

Namida drives your USB DAC itself instead of going through Android, so bit-perfect works on any Android version.

1. Connect the DAC and turn on USB direct access.
2. Allow access when Android asks. Android can also offer Namida as the default app, which skips the question next time (not offered for DACs with a microphone).

- Volume keys work as usual. DACs with their own volume control keep the audio untouched, other DACs need [your confirmation](#bit-perfect) for Bit-perfect.
- Unplugging the DAC pauses playback, like unplugging headphones.
- Crossfade, Loudness Enhancer and other apps' sounds are off while the DAC is in use.

USB direct access works with or without Bit-perfect:

- **With Bit-perfect**, the audio reaches the DAC untouched.
- **Without Bit-perfect**, effects like the equalizer still work, and the audio still bypasses Android's audio system (playing at the track's own sample rate when the DAC supports it).

Asked for access every time? See the [FAQ](/faq/#usb-dac-permission).

#### Exclusive Mode {#exclusive-mode}

`🆕 v8.2.0` `💻 Windows+Linux+macOS only`

Namida takes the output device for itself while playing (like [Bit-perfect](#bit-perfect) does), but keeps your effects:

- **Off**: other apps' sounds and crossfade.
- **Still working**: the equalizer, speed, pitch, volume and the rest of the effects.

#### Audio Path {#audio-path}

Every step the audio goes through (from the file to your device), with the ones that change it highlighted.
Open it from Sound Control, or long press the audio/video button in the player.

### Audio Quality {#audio-quality}

`🆕 v7.8.0`

Better sound without Bit-perfect or USB direct access:

- On Android, audio is processed in 32-bit float, so 24-bit files keep their full precision.
- The volume slider follows how loud it sounds, like a real volume knob. On Android, raise your old volume once if it sounds low now.
- On Windows & Linux, replay gain follows real decibels, see [Replay Gain](#replay-gain).

### Replay Gain {#replay-gain}

Normalizes volume across tracks by reading the replay gain tag, and the loudness info provided by YouTube for videos. [`⚙️ Configure Normalize Audio ↗`](/settings/3-playback-settings/#normalize-audio)

On Windows & Linux, replay gain and the loudness enhancer now follow real decibels, the same as Android. `🆕 v7.8.0`

### Pausing Scenarios {#pausing}

Control exactly what happens on calls, notifications, volume 0 and device disconnect, and when to resume. [`⚙️ Configure Pausing ↗`](/settings/3-playback-settings/#on-interruption)

### Video Integration {#video}

Namida can play videos related to your music.
Videos are found locally by filename matching, or fetched from YouTube using the link in the track's comment tag or filename. [`⚙️ Configure Video Playback ↗`](/settings/3-playback-settings/#video-playback) [`📒 Link a YouTube Video Guide ↗`](/guides/medium/#link-yt-video) [`📒 Link a Local Video Guide ↗`](/guides/medium/#link-local-video)

A linked YouTube video can start from a later point to line up with the track, Namida can find that point for you. `🆕 v8.4.0` [`📒 Video Offset ↗`](/guides/medium/#link-yt-video)

### Lyrics {#lyrics}

Lyrics are fetched and shown automatically (synced or plain), with support for displaying word synced lrc/ttml files. Subtitle files next to the track (`.srt`, `.vtt`, `.sbv`, `.ssa`, `.ass`) work as lyrics too.
Online lyrics come from LRCLIB and KuGou, and the best matching result is picked using the track duration. [`⚙️ Configure Lyrics ↗`](/settings/6-extras-settings/#lyrics)
Long press the lyrics to enter fullscreen.

On long instrumental breaks, the lyrics fade out to show the artwork or video in full, then fade back in as the next line starts (touch them to bring them back sooner). Short breaks show three dots that fill up until the next line.
Duets show each singer on their own side, and lines sung at the same time stay lit together. [`🎉 Lyrics Editor ↗`](/features/lyrics-editor/#edit-line)

Synced and plain lyrics in Japanese, Chinese, Korean, Greek, Cyrillic and a few more scripts can show a romanized line under each line. `🆕 v7.4.0` `🔄 v8.6.7` [`⚙️ Configure Romanization ↗`](/settings/6-extras-settings/#romanization)

The simple lyrics line under the artwork shows translations and romanizations too, and word synced lyrics light up word by word there (like in the lyrics view). `🆕 v7.5.0` [`⚙️ Configure Simple Lyrics Line ↗`](/settings/6-extras-settings/#lyrics)

Choose where lyrics are saved (the cache, the track folder or your own lyrics folders), and delete them along with the track. `🆕 v7.5.0` [`⚙️ Configure Lyrics Save Location ↗`](/settings/6-extras-settings/#lyrics-save-location)
Lyrics files move along when you move or rename a track from the [Advanced dialog](/tips/#advanced-dialog). `🆕 v8.6.0`

Change the effects, text and colors of the lyrics from Style in the lyrics settings, separately for the simple line, normal and expanded views. `🆕 v8.2.0` `🔄 v9.0.0` [`⚙️ Configure Lyrics Style ↗`](/settings/6-extras-settings/#lyrics)

#### Lyrics Picker {#lyrics-picker}

Long press the lyrics button in the player (right click on desktop) to see every lyrics found for the track.
Search, shift or edit them from there, and: `🆕 v7.8.0`

- The edit icon opens the lyrics in the lyrics editor, and Add starts new ones there. `🆕 v8.2.0` [`🎉 Lyrics Editor ↗`](/features/lyrics-editor/)
- The ones in use are marked Active, tap others and press Save to use them instead.
- Embed (from the ⋮ menu) writes them into the track's lyrics tag.
- Copy (Plain) from the ⋮ menu of synced lyrics copies only the text, without timestamps. `🆕 v8.9.0`
- "Prefer embedded lyrics" (global) shows when the track has embedded lyrics: Never, Synced `🆕 v8.2.0` (only when they're synced) or Always.
- Ignore (from the ⋮ menu of fetched lyrics) hides them and stops fetching lyrics for that track. `🆕 v8.2.0`
- Font Scale sets the lyrics size, for normal and fullscreen (and the widescreen player when opened from there `🆕 v8.4.0`).
- When an online source fails, the search shows which one, tap it to retry. `🆕 v8.5.0`

#### Translations {#lyrics-translations}

Synced lyrics can show a translation under each line, written in any of these ways:

```text
[00:12.16]Can we put it out?
[00:12.16]On peut l'éteindre ?
[00:14.50]Every word's too loud|Chaque mot est trop fort
[00:17.80]We gotta slow down  On doit ralentir
```

- Same time on the next line, this is how the [lyrics editor](/features/lyrics-editor/#saving) saves them.
- Same time in a separate block after all the original lines.
- `|` with the translation right after it, `loud|Chaque` works but `loud | Chaque` stays one line.
- 2 or more spaces.

Lines with word by word timing only support the same time way.

#### Lines Without a Time {#lyrics-untimed-lines}

`🆕 v8.6.0`

Synced lyrics can have lines without a time, like a section header or an empty line between verses. Headers show dimmed between the synced lines, and tapping one jumps to the line under it. Empty lines show as a small gap.

```text
[Chorus]
[00:12.16]Can we put it out?
[00:14.50]Every word's too loud

[Verse 2]
[00:20.10]We gotta slow down
```

When the translation is a separate block, only the headers and empty lines of the original block show.
TTML lyrics show an empty line between verses.

### Widescreen Player {#widescreen-player}

`🆕 v7.0.0`

On a wide window, press the maximize icon at the top left of the expanded player to open a two pane layout (artwork/video and controls on the left, lyrics or the queue on the right). Press the exit icon or `Esc` to go back.

Scroll away from the current track or lyrics line, and a Jump button shows up to bring you back. `🆕 v7.4.0`

### Subtitles {#subtitles}

`🆕 v7.0.0`

Videos can show subtitles, coming from a file next to the video, from inside the video file, or from YouTube. See the [`🎉 Subtitles feature ↗`](/features/subtitles/).

### Gestures {#gestures}

- Swipe the miniplayer left or right to change tracks, up and down to expand or minimize, and swipe down to dismiss when [Dismissible Miniplayer](/settings/3-playback-settings/#dismissible-miniplayer) is on.
- Artwork tap and long press actions are configurable, and double tap can toggle lyrics. [`⚙️ Configure Artwork Gestures ↗`](/settings/4-customization-settings/#miniplayer-customization)
- Swipe left or right on a track or video to execute an action (play next / open info / go to album / edit tags, etc). [`⚙️ Configure Swipe Actions ↗`](/settings/4-customization-settings/#track-tile)
- Tap or long press the thumbnail of a track or video to execute an action too, off by default. `🆕 v7.5.0` [`⚙️ Configure Artwork Gestures ↗`](/settings/4-customization-settings/#track-tile)
- Tap the current position to seek backwards and the total duration to seek forwards, by your [Seek Duration](/settings/3-playback-settings/#seek-duration). Holding either one keeps seeking.
- Long press the previous button to jump to the start of the track (or its [start bookmark](#bookmarks)), long press the next button to speed up playback while holding it.
- While seeking with the seekbar, swipe upwards to cancel the seek.
- Seeking very close to the starting edge snaps to the very start (a glow at the start of the seekbar shows when you're close). Drag to the right to seek precisely again.
- Swipe the lyrics left or right in fullscreen or in the widescreen player to skip tracks. `🆕 v8.2.0`
- Hold a lyrics line for a second (right click on desktop) in fullscreen or in the widescreen player to copy it. `🆕 v8.4.0`
- Tap a synced lyrics line to jump to it. Scrolling the lyrics pauses the auto scroll for a few seconds, and in fullscreen a Jump button brings you back.
- Pinch the lyrics to change the font size, separately for normal, fullscreen and the widescreen player `🆕 v8.4.0`. On desktop use `Ctrl` + mouse wheel, `Ctrl` + `+` / `-`, or `Ctrl` + `0` to reset. [`🎉 Shortcuts feature ↗`](/features/shortcuts/#zoom)
- Double tap the video to enter fullscreen, or see more ways here: [`🎉 Video Fullscreen ↗`](/features/youtube/#fullscreen)
- More hidden gestures in [`📄 Tips & Tricks ↗`](/tips/).

### Track Menu {#track-menu}

Long press any track for queue control (Play Next / Play Last / Play After latest inserted / repeat for N times / stop after this track / add more from the same album, artist or folder). For add more, long press its + to pick the sorting, filters and how many. See [`📄 Tips & Tricks ↗`](/tips/#track-menu) for the full list.

The menu also has an Advanced section for the heavier stuff (copying, moving and renaming files / setting a track as a ringtone / replacing listens, etc). [`📄 Advanced Dialog Tips ↗`](/tips/#advanced-dialog)

### Sleep Timer {#sleep-timer}

Stop playback after a number of tracks or minutes.
Find it in the side menu, in the repeat button's menu in the player `🆕 v9.0.0`, or in the quick tiles at the top of settings (where it also shows what's left while it runs).

Presets set it in one tap, press + to add your own, or long press one to remove it. `🆕 v7.8.0`

### Waveform Seekbar {#waveform}

The seekbar is the actual waveform of the track. [`⚙️ Configure Waveform Bars ↗`](/settings/4-customization-settings/#miniplayer-customization)

### Bookmarks {#bookmarks}

`🆕 v8.2.0`

Mark spots in a track or video to come back to them.

- Long press the seekbar to add one, or use the notification button, an artwork gesture action or `Ctrl` + `B`.
- They show as ticks on the seekbar, tap near one to jump there. Long press a tick to see all of them.
- Track info and the track menu list them too, with rename and remove. Tap one to play from there, a bookmark of another track plays that track next.
- In the bookmarks list, mark a bookmark as Start or Stop. The track then starts or ends there, and with [Repeat Current Track](#repeat-modes) it loops between them (A-B repeat). `🆕 v8.6.0`

### Chapters {#chapters}

`🆕 v8.2.0`

Local tracks and videos with embedded chapters show them.

- Highlighted bars on the waveform mark where they start, tap near one to jump there.
- The current chapter shows beside the audio/video info in the player, tap it for the full list. Track info and the track menu list them too.
- Skip between them with the notification buttons, `Shift` + `←` / `→`, or the next/previous buttons with [Next/Previous jump between chapters](/settings/3-playback-settings/#skip-buttons-chapters).
- YouTube downloads keep their chapters.

::: callout tip
Chapters might need a [re-index](/settings/2-indexer-settings/#refresh-reindex) if you were on an older version.
:::

---

### Related Settings {#related-settings}

- [⚙️ Playback Settings](/settings/3-playback-settings/)
- [⚙️ Playback, Sound Control](/settings/3-playback-settings/#sound-control)
- [⚙️ Extras, Lyrics](/settings/6-extras-settings/#lyrics)
- [⚙️ Customizations, Miniplayer](/settings/4-customization-settings/#miniplayer-customization)
- [🎉 Subtitles feature](/features/subtitles/)

---

<sub>Author: @MSOB7YY<br>Writer: @claude</sub>
