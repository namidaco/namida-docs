---
title: "Home Screen Widget"
description: "A player widget on your home screen"
---

# Home Screen Widget

`💻 Android+iOS only`

A resizable player widget for your home screen, with its own settings screen. iOS has a simpler one, see [iOS](#ios).

### Adding It {#adding}

Long press your home screen, open the widgets list and pick Namida. Drop it anywhere and resize it (the layout adapts to its size).

### Configuring It {#configuring}

The settings screen opens right after placing the widget, with a live preview of your changes on top. You can open it again later from [`⚙️ Home Screen Widget ↗`](/settings/4-customization-settings/#home-widget), or from your launcher if it supports reconfiguring widgets.

::: callout tip
Opening it from inside Namida applies your changes to every widget you already placed, and to new ones. Opening it from the launcher only changes that one widget, so you can have two widgets with different looks.
:::

#### Appearance {#appearance}

- Theme (System / Light / Dark).
- Colors (Artwork / Wallpaper / None). Artwork follows the current track colors.
  - Wallpaper follows your device wallpaper colors (Android 12+). `🆕 v8.9.0` [`⚙️ Pick Colors from Device Wallpaper ↗`](/settings/1-theme-settings/#wallpaper-colors)
- Background (Solid / Gradient / Blurred art).
- Artwork effect (None / Glow / Shadow).
- Background opacity, corner radius and artwork rounding.

#### Layout {#layout}

- Arrangement (Auto / Row / Card / Compact). Auto picks the one that fits the current size.
- Content size and artwork size.
- Show or hide the artwork, the title and the subtitle.

#### Controls {#controls}

Choose which buttons appear (Favourite / Shuffle / Previous / Play/Pause / Next / Repeat mode / Stop).

Shuffle and Repeat mode show their current state, they look dimmed while they are off. [`🎉 Queue System ↗`](/features/playback/#queue)

#### Tap Actions {#tap-actions}

Set what tapping the widget does, and what tapping the artwork does (Open app / Play/Pause / nothing).

::: callout info
Press Reset at the bottom to go back to the default look.
:::

### iOS {#ios}

`🆕 v8.5.0` `💻 iOS 17+ only`

A Now Playing widget in small and medium sizes, with the title, previous / play-pause / next, and in medium the artwork and a favourite button. There is nothing to configure.
The buttons work without opening Namida while it runs, and a press while it's closed opens it first.

---

### Related {#related}

- [⚙️ Customizations, Home Screen Widget](/settings/4-customization-settings/#home-widget)
- [🎉 System Integration](/features/system-integration/)

---

<sub>Author: @MSOB7YY<br>Writer: @claude</sub>
