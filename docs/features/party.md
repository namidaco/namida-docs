---
title: "Listening Party"
description: "Listen to the same queue with other people, in sync"
---

# Listening Party

`🆕 v7.4.0` `🔄 v9.0.0`

Start a room, share the code, and everyone hears the same track at the same moment. Works over the internet or on your local network.

::: callout info
Listening parties are new and still evolving.
If joining fails with a version mismatch, update Namida on both devices.
:::

### How It Works {#how}

One person hosts the room and owns the queue. Everyone else joins with a code or an invite link, and their player follows the room instead of leading it.

No audio is sent between devices. Each device plays its own copy of the track, kept in step with the room. To have the same files on every device, see [`📒 Syncing Music Files Guide ↗`](/guides/medium/#sync-music-files)

Open it from "Listening party" in the quick tiles at the top of settings, or from the side menu. It can also be a library tab of its own. [`⚙️ Configure Library Tabs ↗`](/settings/6-extras-settings/#library-tabs)

While you are in a party, a people icon shows in the app bar and in the queue, press it to get back to the party.

### Starting a Party {#create}

Press "Create a party" and pick a name, or leave it empty to use yours, then create.
You get an 8 character code, an invite link and a QR code to share. The code stays at the top of the room, with buttons beside it to copy the link, share it or show the QR code. The share button sends the link along with what you are listening to.

Options while creating:

- **Start with current queue**, the room opens with what you are playing (on by default)
- **Public room**, anyone can find it while browsing. With **Share what's playing**, the public list also shows the current track
- **Password & approval**, set a party password, or accept and reject each person yourself
- Where the room is hosted:
  - **Namida**, the default server
  - **This device**, for people on the same network (no server or membership needed). With **Public room** on, devices on the same network find it in the rooms list. `🆕 v8.4.0`
  - **Custom server**, the server URL and password of your own server, see [below](#self-hosting)

You can open one small room on the Namida server for free, by signing in to a Patreon account. It closes after a few hours and can't be public. `🆕 v9.0.0`
A `cutie` membership or higher allows public and bigger rooms (higher tiers allow more members and more open rooms at once), see [`📄 Membership ↗`](/membership/#tiers). If you reach the limit, your open parties are listed so you can close one.
Joining is always free, and hosting on your own device or your own server needs no membership at all.

### Joining {#join}

Paste an invite link or type the code, then press Join. If the room has a password, you get asked for it.
On Android, opening an invite link opens the app and joins the room directly. If you are in another party, it asks before leaving it.

::: callout info
A code alone only works for rooms on the Namida server. Rooms on a custom server need the invite link (since it carries the address). For a room on your local network, you can also type the host's IP address and then the code. The port is only needed when it isn't 62311 (the invite link shows it). Public local rooms also show in the list.
:::

**Rooms** lists what you can join, tap one to join it:

- The rooms you were in lately show first. Joining one again gets your seat back, without the password or approval (unless the host turned on approval, locked the room or changed the password while you were away).
- Then public rooms on your network, with a wifi icon. `🆕 v8.4.0`
- Then public rooms on the server. You can hide all rooms from a host you are not interested in.
- Public rooms from another app version show greyed out, everyone needs the same version to be in one room.

Before joining or creating:

- **Your name** is how others see you in the room, tap it to change it. It is the same name your device uses in [`🎉 Sync ↗`](/features/sync/#devices), changing one changes the other.
- The speaker icon beside it is **Listen on this device**, turn it off to use the device as a [remote control](#remote) only.

### Roles {#roles}

- **Host**, owns the queue, can do everything, and can hand the role to someone else
- **Admin**, can control playback, edit the whole queue and chat, and can kick or ban guests
- **Add to queue**, a guest who can always add tracks, even when other guests can't `🆕 v9.1.0`
- **Guest**, can do whatever the host allows

Only the host changes the room options, accepts join requests, makes admins and unbans people.

The host picks what guests are allowed to do (control playback / add to queue / edit queue / chat). Each one is a separate switch, by default guests can add to the queue and chat (only chat in public rooms). What you pick is kept for the next rooms you create. Anyone who can add tracks can also remove or move their own.

To let only some guests add tracks, turn off "Add to queue" in the guest permissions. Then tap a message from someone you trust (or their name in the members list) and press "Add to queue", press it again to undo. Admins can do this too. This helps when you share the link in a big group, where anyone can join.

Leaving as the host gives two choices (leave / close the party for everyone).
If the host leaves, an admin (or the member who has been there the longest) becomes the host immediately and the party continues. If the host loses connection, everyone sees that the host is offline, and the same happens after a minute.
A party hosted on your own device can't continue without it, so leaving closes it for everyone.

### Managing the Room {#host}

Press the settings icon at the top of the room to open Host settings (only the host has it):

- Guest permissions
- Require approval to join, requests show at the top of the room with accept and reject. When there are several, tap them to see all and answer them at once. On other pages in the app, a message with an accept button shows instead.
- Public room & Share what's playing
- Lock party, no one new can join (members who were in the room when it got locked can still come back)
- Set or remove the password
- Banned members, with an unban button

Swipe the members row to see more people or tap it to see everyone, then press a member for more options (make admin / add to queue / transfer host / kick / ban / remove their tracks). A ban blocks both the device and its network.

### The Queue {#queue}

The room has one queue that everyone sees. Adding, removing and reordering works from the normal player queue, your action is sent to the host and comes back to everybody. When a guest plays a list, it gets added after the current track.

The Queue tab of the room shows who added each track. Long press a track there to remove everything that person added, even after they left. It needs the permission to edit the queue. `🆕 v9.1.0`

The room has its own repeat mode (starting with the host's), and anyone with playback control can change it for everyone.
The modes work like in your normal player, except Stop on Last Track (which always goes back to the first track and pauses). `🆕 v7.5.0` [`🎉 Repeat Modes ↗`](/features/playback/#repeat-modes)

Local files are matched by title, artist, album and duration, so the same track on another device is found even in a different folder. [`🎉 Smart Matching ↗`](/features/sync/#matching)

When someone doesn't have the file, Namida plays a YouTube version instead: the video linked to the track if it has one, or a video found by searching for it. Found ones are marked with an info icon (since they might not be the right one). [`🎉 YouTube feature ↗`](/features/youtube/)

Tracks that still have no match show "Unavailable on this device". When the party reaches one, that device pauses and waits until the party moves on (also waits when its version of a track is much shorter than the one in the room).

### Your Player {#player}

Your player follows the room while you are in it:

- With playback control, pausing pauses the party for everyone. To stop only your device, turn off ["Listen on this device"](#remote) instead. Without playback control, only your device pauses and the party keeps playing.
- After you pause, your device stays paused even when someone else resumes the party. The same goes for other pauses, like unplugging your headphones. Press play to catch up. `🔄 v9.1.0`
- Repeat follows the room, see [above](#queue), and speed and per track sound settings are ignored.
- Crossfade follows the host's setting, so everyone moves to the next track together.
- Notification, lockscreen and headset buttons follow your permissions too.

Once you leave, your own queue comes back where you left it, paused. The party queue never replaces your saved queues. [`📄 Queues Page ↗`](/pages/library/#queues)

### Remote Control {#remote}

Turn off "Listen on this device" and the device stops playing, but still shows the queue, the current track and the controls. Handy for controlling a party from your phone while a laptop plays. The same speaker icon is at the top of the room, so you can change it anytime.
If you pause on the laptop itself, press play on it too, the phone can't resume it.

### Chat & Reactions {#chat}

`🔄 v9.1.0`

Every room has a chat, people who join later can read the recent messages.
The chat also shows the songs that played and when each one started.
Tap a message to see which part of the song it was sent at, with more options (copy, and the member options if you are the host or an admin). Long press it to copy it directly.

Press the heart icon beside the message field to send a reaction, it floats up with your name for everyone. The pencil icon beside them lets you pick your own emojis and kaomojis (separate kaomojis with spaces).

The host can turn chat and reactions off for guests, and anyone misbehaving can be kicked or banned.

### Played in This Party {#history}

After you leave, the party page shows how many tracks the party played. Press Save to keep them, local tracks go to a normal playlist, and YouTube items go to a YouTube playlist with the same name. They are cleared when you join another party or restart the app.

### Privacy {#privacy}

- No accounts, joining needs nothing but a room code
- No audio ever leaves your device
- The server only passes messages along, it never reads them
- Nothing is kept after a room ends, and no room stays longer than 24 hours

While a room is open, the server holds the room code and options, the ban list, and for each person a display name, a device id and an IP address (used only for rate limiting and bans).
All of it is deleted when the room ends: the host closes it, nobody is connected for 10 minutes, or 24 hours pass.

Other people in the room see your name, the tracks you add and your chat messages. They never see your files, their paths, or your IP. When approval is on, your device id is sent to the host along with your request.

Rooms are unlisted unless you make them public. A public room shows its name, how many people are in it, and whether it needs a password or approval. It shows the current track only if you turn on "Share what's playing". Locked rooms are never listed.

A party on your local network never goes through any server. Opening the party page still loads the public rooms from the Namida server.

### Self Hosting {#self-hosting}

Running your own server is possible, and it needs no membership. Put its address and password in "Custom server" when creating a room, the invite link carries the address for everyone else. See the [relay repo](https://github.com/namidaco/party_relay).

---

<sub>Author: @MSOB7YY<br>Writer: @claude</sub>
