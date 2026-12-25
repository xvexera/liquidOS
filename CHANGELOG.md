# Changelog

What changed in liquidOS, newest first. For the project it grew from, see the
[cleanyourtv releases](https://github.com/Gathin23/cleanyourtv/releases).

## 2026-12-25

### Search for updates
- **Launcher settings > Updates > Search for updates** looks at liquidOS's releases on GitHub. If there is a newer
  version it downloads right away, with its progress, and the row becomes an **Update** button. The first time,
  Android asks to allow liquidOS to install apps.
- The download is checked before it is offered: GitHub's checksum, that it is liquidOS, newer than the installed one
  and signed with the same key. Nothing is asked of GitHub until the button is pressed.

### More realistic glass
- **Rounder edges**: the rim bends the wallpaper like a thick piece of glass, almost nothing until close to the edge
  and strongly at it, with a colour fringe that grows towards the corners and light on both sides of the rim.
- **Even blur and livelier colours** behind the glass, without the blotches of a strong blur.
- Lighter on the TV than the previous glass: its middle takes one sample instead of three.

### Liquid motion
- **Switches**: the knob turns into a drop of glass as it crosses, grows past the track, bends it and settles again.
- **Level bars**: a drop of glass rides on the edge of the bar while the value changes.
- **Menus** grow out of their button on a spring and shrink away when they close.
- **Tiles** rise on springs: running along a row, a tile left half way turns back smoothly from where it was.
- **The focus light** stretches like a drop as it moves between tiles and between the buttons at the top.
- **Focus, closer to tvOS**: the tile focus leaves is pulled towards the next one, which meets it and lands, with a
  slight 3D tilt and the artwork moving a little further than the tile. All focus springs bounce less.
- **Elastic ends**: at the end of a row, tiles, widgets and the top buttons give a little and come back.
- Adapted from AndroidLiquidGlass and Glasmio, see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## 2026-12-22

### Black screen
- **Black screen** in the Night panel, under Night mode: the whole picture goes black while music or sound keeps
  playing, so a TV that is not OLED dims its backlight on the black. Any button on the remote brings Home back;
  volume and play/pause still work without lighting the screen. The screen saver stays off while it is up.

## 2026-11-09

### Continue watching settings
New options in *Launcher settings > Continue watching*, above the app picker. The defaults keep it as before.
- **Delete after**: videos you have not gone back to leave the list after 1, 3, 7, 14 or 30 days, or never.
- **Shows after watching**: a video appears after 30 s, or only once you watched 5, 10, 20, 35 or 50% of it.
- **Shortest video**: 1, 4, 10 or 20 minutes; shorter ones (music clips, shorts) stay out.
- **Finished at**: 90, 95 or 98%; from there a video counts as finished and leaves the list.
- **Cards on Home**: 2 to 8.
- Changes apply at once, also to the videos already on the list; the list now keeps up to 20 videos.

### Continue watching apps as a grid
- **One row instead of a long list**: *Launcher settings > Continue watching > Apps* shows how many apps are
  followed ("5 of 6"). OK opens them as a grid of their pictures, five to a row; OK on one switches it on or
  off. The ones switched off are dimmed and lose their tick.

### Fixes and lighter work
- **X on a Continue watching card**: the cards left keep their glass, and focus goes to the next card instead of
  the first.
- **Back on Home**: the Continue watching cards are rebuilt only when a video, its position or its picture
  changed, and focus stays where it was. Glass that never refracts no longer makes a shader.
- **While a video plays**: its position is written every minute without bringing its picture over from the app
  each time; a YouTube lookup that fails is tried again after 2 minutes, then 4, up to every 2 hours, instead of
  every minute.
- **Now playing**: the cover is kept at the size the card shows, not the size the app sends.
- **Less graphics memory on Home, same look**: the soft band inside each app tile's glass rim is painted once and
  shared by every tile, instead of the GPU blurring it again for each tile and each size a tile grows through.
  Measured on an onn. 4K box: graphics memory from 55 to 40 MB and the launcher from about 120 to 106 MB, with
  the picture on screen unchanged. A Continue watching card that fades no longer needs a buffer of its own, and
  the wallpaper lets go of the previous picture once it has faded.

## 2026-10-29

### New: Continue watching
- **The videos you left halfway, on Home**: Liquid Glass cards with the picture, title, a progress bar and the
  time left. Finished videos, clips under 4 minutes, live streams without a length and music apps stay out.
- **Back to the exact minute**: OK reopens the video in the app's own player while it is still open. On YouTube
  it opens at the minute you stopped even after the app was closed: the video is found once by a YouTube search
  for its title and channel, and YouTube's own picture goes on the card.
- **An X under each card** removes it; Down from a card reaches it, so Left and Right go straight from card to card.
- **App picker** in Launcher settings: choose which apps it follows. New apps start switched on.
- **On or off** in Settings > Widgets; switching it off also deletes the list. The list lives only on the TV.

### Widgets
- **One sliding row** for the market card, now playing and Continue watching. It glides sideways to the card
  that takes focus when they do not fit.
- **Edit order** in Settings > Widgets: OK picks a widget up, Up and Down move it, OK puts it down.
- **Market card keeps its size** while it rotates between assets: a fixed price column that shrinks a long
  number to fit, and the chart keeps its place before an asset's history arrives.

### Look and speed
- **Glass follows the slide**: while the widgets row slides, each card keeps its content and most of its glass
  in a cached layer and only the wallpaper right behind it is drawn again each frame. Measured on an onn. 4K
  box: 30 ms a frame, about the same as the row with no glass at all (53 ms before).
- **Lighter focus**: the glass of widget cards switches at once and Home's focus light fades in over it, the
  same light as the top buttons, and rides along while the row slides.
- **App rows fade out under the widgets** when you scroll down, instead of being cut short of them. Only that
  strip goes through a small offscreen layer, only while the grid is scrolled.
- **Faster focus glow** on the widget cards and the top buttons.
- **A clear tick** (blue, larger) on the current choice in menus, such as the number of apps in the dock.

### Settings
- **Advanced effects need Liquid Glass**: with the glass off they turn off and grey out; Animations stays
  available on its own.

## 2026-10-27

- **Calendar on older TVs**: a date call that exists only from Android 14 is gone, so the calendar widget no
  longer stops on TVs with Android 12 or older.
- **Privacy** section in the README: what liquidOS sends where (nothing about you) and why it asks for location.
- **Build checks**: lint errors fixed, the APK size budget raised for liquidOS, and the CI actions updated.

## 2026-10-25: first public version

- Liquid Glass home screen: glass pills, dock and widgets over the wallpaper, Apple TV style focus, glass clock,
  two icon packs and optional real-time glass (Advanced effects).
- Widgets: market ticker, now playing and calendar.
- Night mode: artificial dimming, warm light and real TV brightness.
- Wallpapers in folders (rotating, colours, NASA, Retro) and upload from a phone with a QR code.
- liquidOS Installer for Windows, in English and Spanish: finds the TV, backs it up, debloats it, installs
  liquidOS, makes it Home safely and can undo everything.
- Credits to Gathin's cleanyourtv, MIT license, third-party notices.
