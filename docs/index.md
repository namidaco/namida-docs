---
title: "Welcome"
description: "Namida documentation"
cards: true
---

# Welcome

Namida is a beautiful and feature-rich music & video player with YouTube support, built in Flutter. Available on Android, Windows and Linux, with iOS and macOS in beta.

::: grids
::: card "[Tour](/tour/)" icon:route
A quick look at Namida
::: /card
::: card "[What's New](/whats-new/)" icon:megaphone
Changes of each version
::: /card
::: card "[Installation](/installation/)" icon:download
Get Namida on every platform
::: /card
::: card "[FAQ](/faq/)" icon:message-circle-question-mark
Common questions
::: /card
::: card "[Features](/features/)" icon:sparkles
What Namida can do
::: /card
::: card "[Settings](/settings/)" icon:settings
Every option explained
::: /card
::: /grids

::: callout tip
Search these docs with Ctrl/⌘ + K, or ask the AI assistant using the button below.
These docs are inside Namida too (even offline), use the guide icon at the top of a page to open them. `🆕 v8.2.0`
:::

### Quickstart {#quickstart}

1. Install Namida. [`📒 Installation Guide ↗`](/installation/)
2. On first launch, add the folders holding your music, Namida only scans the folders you choose. If you are moving from another device, restore a backup or sync from it on that screen. [`📒 Sync Guide ↗`](/guides/medium/#sync-devices)
3. Press the arrow to finish, Namida scans the folders and builds your library. Pull down on the Tracks page to refresh whenever you add new music. [`⚙️ Configure Indexer ↗`](/settings/2-indexer-settings/)
4. Tap a track to play it. Swipe up on the miniplayer at the bottom to expand it, and long press any track for options. [`🎉 Playback feature ↗`](/features/playback/)
5. For YouTube, open the YouTube tab, or use the Search to find videos. Sign in to get your playlists, subscriptions and more. [`🎉 YouTube feature ↗`](/features/youtube/)

Then browse [Features](/features/) to see everything else, and [Tips & Tricks](/tips/) for what is not obvious.

### Philosophy {#philosophy}

**Preservation.** Namida cares the most about preserving and exploring your memories. Music is like a time machine that allows you to live parts of your life again. Namida mainly tries to make this easier, that's also why [history](/features/playlists-history/#history) is the most important piece of Namida. Most of the features that set Namida apart rely on it ([home mixes](/pages/library/#home), [Lost Memories](/features/playlists-history/#lost-memories), [stats](/features/playlists-history/#stats), [tracks generation](/features/playlists-history/#generation), etc). See [`📒 Import Guide ↗`](/guides/beginner/#import-data) to bring your history and data from other apps.
Your data and your music outlive everything else:

- Streamed content is cached and playable offline, nothing is fetched twice for no reason.
- The cache priority system protects what matters when cleaning up, and VIP items are never auto deleted. Private and deleted YouTube videos become VIP automatically.
- Sync between devices only adds, it never wipes the other device's data.
- Listens are never removed automatically or in bulk. You can only replace them (changed files), or remove them one by one (also a whole imported source can still be removed at once), history should stay somewhat truthful.
- Every queue is saved automatically and stays forever, the only way to remove one is to delete it yourself. [`📄 Queues Page ↗`](/pages/library/#queues)
- The Refresh on Startup scan skips deletions, files that are no longer reachable don't get removed from your library suddenly. [`⚙️ Configure Refresh on Startup ↗`](/settings/2-indexer-settings/#refresh-on-startup)
- Destructive actions like deleting files sit behind the advanced dialog and ask to confirm first. Deleted paths are saved to a file in the app data folder.
- Actions like unfavouriting / unliking / disliking ask to confirm first too, since adding an item back loses its original place in the list.

**The original experience is cherished.** Content is presented the way it was made:

- Video integration for local music, the song comes with its video, not just a static artwork.
- The progress bar in the YouTube player sits under the video, not inside it, nothing covers the content.
- There is no way to stretch or zoom the video out of its real aspect ratio.

**Music should feel alive.** Not just a static artwork and a progress bar:

- Thumbnails animate with the beat. [`⚙️ Configure Thumbnail Animation ↗`](/settings/4-customization-settings/#miniplayer-customization)
- The seekbar is the actual waveform of the track. [`🎉 Waveform Seekbar ↗`](/features/playback/#waveform)
- Local tracks can play with their linked videos. [`🎉 Video Integration ↗`](/features/playback/#video)
- Short loop animations (or animated artworks) that play along with the track. [`📒 Loop Animation Guide ↗`](/guides/namider/#loop-animation)
- Visualizers and effects that move with the music. `🆕 v7.8.0` [`🎉 Effects & Visualizers ↗`](/features/effects/)

**Music should be listened to only when you feel like it.** Namida is against endless queues.
Music is a powerful tool that can hijack your brain and take control, and a human should always be in control. So much human potential gets thrown away to entertainment, and music is part of that. Don't let it consume you, listen to what you enjoy, and only when you really want to.

### Get Namida {#get-namida}

| Platform | Stable | Beta |
| --- | --- | --- |
| [Android](/installation/#android) | [`GitHub`](https://github.com/namidaco/namida/releases/latest) [`Obtainium`](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/namidaco/namida/) | [`GitHub`](https://github.com/namidaco/namida-snapshots/releases/latest) [`Obtainium`](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/namidaco/namida-snapshots/) |
| [Windows](/installation/#windows) | [`GitHub`](https://github.com/namidaco/namida/releases/latest) [`winget`](https://github.com/microsoft/winget-pkgs/tree/master/manifests/n/namidaco/Namida) | [`GitHub`](https://github.com/namidaco/namida-snapshots/releases/latest) |
| [Linux](/installation/#linux) | [`GitHub`](https://github.com/namidaco/namida/releases/latest) [`AUR`](https://aur.archlinux.org/packages/namida-bin) | [`GitHub`](https://github.com/namidaco/namida-snapshots/releases/latest) [`AUR`](https://aur.archlinux.org/packages/namida-beta-bin) |
| [macOS](/installation/#macos) | Soon | [`GitHub`](https://github.com/namidaco/namida-snapshots/releases/latest) |
| [iOS](/installation/#ios) | Soon | [`GitHub`](https://github.com/namidaco/namida-snapshots/releases/latest) [`AltStore`](https://namidaco.github.io/namida-snapshots/altstore-source.json) |

Not sure which file to download? See [`📒 Installation Guide ↗`](/installation/) for every platform.

::: callout warning
Namida is only available through [namida.app](https://namida.app), GitHub & Telegram.
We are not responsible for downloads from other sources.
:::

### Community {#community}

[`Telegram: Updates channel`](https://t.me/namida_official) [`Telegram: Chat group`](https://t.me/+FmdfsgKoGmM1ZGFk) [`Discord: Community server`](https://discord.gg/WeY7DTVChT)

### AI Usage {#ai-usage}

Namida is made by human, **not** vibe coded. AI usage is minimal and very selective.
Every design choice comes after thoughtful decisions and series of refining, down to every pixel.
Parts built with AI have a disclaimer, [see here](https://github.com/namidaco/namida/issues/945) for more info.

[**Why AI at all (rant) ↗**](/ai-usage/)

### About {#about}

[**What does Namida stand for? ↗**](/faq/#name-meaning)
[**Why was Namida created? ↗**](/faq/#why-namida)

---

<sub>Author: @MSOB7YY<br>Writer: @claude</sub>
