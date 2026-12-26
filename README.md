<p align="center">
  <img src="docs/liquidos/header.png" alt="liquidOS. Transform your TV" width="800">
</p>

<p align="center">
  <b>A Liquid Glass home screen for Android TV and Google TV.</b><br>
  Fast. Private. No ads.
</p>

<p align="center">
  <a href="https://github.com/xvexera/liquidOS/releases/latest"><b>Download</b></a> ·
  Downloader code <b>5857151</b> ·
  <a href="CHANGELOG.md">What's new</a> ·
  <a href="#privacy">Privacy</a>
</p>

liquidOS replaces the TV's home screen with one of frosted glass: your apps in a dock, **Continue watching**, widgets, weather,
moving wallpapers and night mode. It sets itself up with a QR code and your phone, and turns off the built-in apps and
trackers you do not want. No PC, no root, nothing deleted, and it can all be undone.

Made by Wade ([@wade9_](https://x.com/wade9_)). Free to use, closed source. Developed and tested on an onn. 4K Streaming Box
(Google TV 14).

<p align="center">
  <img src="docs/liquidos/home.jpg" alt="liquidOS home screen with a wallpaper and the glass dock" width="800">
</p>

> The screenshots show liquidOS in Spanish. It follows the TV's language: English and Spanish are complete. Video titles,
> pictures and QR codes are blurred on purpose.

## Install

<img src="docs/liquidos/icon.png" alt="The liquidOS icon" width="110" align="right">

1. On the TV, open the **Downloader** app (by AFTVnews) and enter the code **`5857151`**. It always gives the latest version. Or
   take `liquidOS-TV.apk` from the [latest release](https://github.com/xvexera/liquidOS/releases/latest).
2. Open liquidOS. It shows a **QR code**: scan it with any phone, iPhone or Android, on the same Wi-Fi as the TV.
3. Follow the steps on the phone. Home then opens liquidOS, the other launchers are turned off, and it gets the permissions it needs.
4. If you like, go on to **Turn off bloatware and trackers**.

| | |
|---|---|
| ![The TV beside its QR code, saying that three apps were turned off](docs/liquidos/tv-setup.jpg) | ![Three phone pages: the set-up steps, the list of apps and the notice when it is done](docs/liquidos/phone-pages.jpg) |
| **On the TV**: a QR code, and a notice when it is done | **On the phone**: the steps, the apps you can turn off, and the end |

You can do it again, or undo it and go back to the original launcher, in *liquidOS settings > System and recovery > Set up this TV*.

### Updating

- **From 2.6 on**: *liquidOS settings > About liquidOS > Search for updates*. A green arrow on Settings tells you when there is a new
  version. From 2.9.2 or earlier this brings the new liquidOS, an app of its own: one press installs it and your settings go over.
- **From a version before 2.6**: in Downloader enter **`5712987`** and choose Install, then **Install the new one**. Your settings go
  over too.

If Android says the app was not installed, the one you have was signed with another key: it has to be removed first, and its
settings go with it.

## Features

### Turn off bloatware and trackers
- **You choose on the phone** which built-in apps go off, by kind: ads and tracking, store demo, the maker's own, streaming,
  assistants, mirroring and others. The recommended ones are marked, and nothing is ticked beforehand.
- **It says what you lose** where turning an app off has a cost.
- **Only apps from a checked list** are offered, never what the TV needs to work.
- **Nothing is deleted**: apps are turned off, and the same page brings back the ones you pick, or all at once.
- It does not remove the tracking that the apps you keep do inside them.

### Continue watching
- **The videos you left halfway** in your apps, as glass cards with the picture, title, a progress bar and the
  time left. Finished videos, short clips, live streams without a length and music apps are left out.
- **Back to the exact minute**: OK reopens the video through the app's own player while it is still open. On
  YouTube it opens the video at the minute you stopped even after the app was closed: YouTube's player does not
  say which video it is, so, if you switch on *Privacy and accounts > Find YouTube videos*, liquidOS finds it
  once by a YouTube search for the title and channel (and takes YouTube's own picture for the card). SmartTube gets the same link; other apps open on their home screen.
- **An X under each card** takes it off the list: Down from a card reaches it, so Left and Right go straight
  from card to card.
- **Pick the apps** it follows in *liquidOS settings > Widgets*; new apps start switched on.
- **Your rules**, in the same place: delete videos after 1 to 30 days (or never), show a video only after
  watching part of it (30 s, or 5 to 50%), the shortest video it keeps (1 to 20 min), when a video counts as
  finished (90, 95 or 98%) and how many cards Home shows (2 to 8). Changes apply at once, to the list too.
- **On or off** in *Settings > Widgets*. Switching it off also deletes the list.
- Google TV keeps its own list where only system apps can read it, so liquidOS keeps its own, from what plays
  on the TV, and only on the TV.

<p align="center">
  <img src="docs/liquidos/continue-watching.jpg" alt="Continue watching cards on Liquid Glass above the dock, one focused with its X button under it" width="800">
</p>

### Home screen
- **Liquid Glass** dock, buttons, widgets and menus: a blurred copy of the wallpaper that bends at the edges, with the blur and
  the rim you choose. Without it, they all share one colour of your choice.
- **Eight icon packs**: System, Glass, Glass with colour, Light, Gradient, Ambient, Monochrome and OLED. Hold OK on an app to give it a
  style, logo, background and size of its own. The logos are cut out of each app's own banner or icon, so a few can come out wrong.
- **Clock, greeting, date and app name** with their own material (glass, outline, neon, metal, gradient), font, colour, size and
  animation, or all in sync.
- **One mode to organise** the dock and the grid, and an app library.
- **Christmas mode**: lights on the dock, snow that settles on things, and Santa, who shovels it away. Your wallpaper and weather
  come back when you turn it off.

| | |
|---|---|
| ![Christmas mode with glass icons, snow and Santa on the dock](docs/liquidos/christmas.jpg) | ![Home with digital rain, neon letters and OLED icons](docs/liquidos/home-digital-rain.jpg) |
| **Christmas mode**, with the Glass icons | **Digital rain**, neon letters and OLED icons |
| ![Glass icons over a mountain wallpaper](docs/liquidos/glass-icons.jpg) | ![The clock's sheet with its materials and fonts](docs/liquidos/clock-style.jpg) |
| **Liquid Glass icons** | **The clock's style**, with a preview |

### Widgets
- **One sliding row**: the market card, now playing and Continue watching share a row that glides sideways when they do not fit.
- **Market**: BTC, ETH, S&P 500 and more, with a 24 h line.
- **Now playing**: the music or video playing on the TV, with its controls.
- **Calendar**: the next events of the calendars you choose, with a reminder.
- **Your order**, and each one on or off. A new liquidOS starts with none.

| | |
|---|---|
| ![The widgets row with Continue watching and the market card](docs/liquidos/widgets-row.jpg) | ![The Widgets menu with Continue watching and Edit order](docs/liquidos/widgets-menu.jpg) |
| **One row** for the widgets and Continue watching | **Widgets menu**: each one on or off, and **Edit order** |
| ![Home with the market widget](docs/liquidos/home-widgets.jpg) | ![Calendar](docs/liquidos/calendar.jpg) |
| **Widgets**: market ticker, now playing, calendar | **Calendar**, with the next events |

### Wallpapers
- **A full-screen gallery**: liquidOS (space, nature, abstract, retro), Explore, My photos, Favourites, colours, by time of day,
  adaptive (follows the focused app) and OLED black.
- **Seven moving wallpapers** drawn by liquidOS: digital rain, wave, towers of light, core, rings, aurora and arabesques, each with
  its colour, speed and frame rate. They stop while an app is open.
- **Preview on your own Home** before applying, then dim, blur, framing, the fade between pictures and *Keep text readable*.
- **Explore** brings featured photographs from Wikimedia Commons, with their author and licence.
- **Rotation** from any source or your own selection.
- **Upload from phone**: scan the QR code and pick one or several photos. They go straight to the TV over your own network.

| | |
|---|---|
| ![The wallpaper gallery](docs/liquidos/wallpapers.jpg) | ![The seven moving wallpapers](docs/liquidos/moving-wallpapers.jpg) |
| **The gallery** | **Moving wallpapers** |
| ![Upload a wallpaper from a phone](docs/liquidos/upload-from-phone.jpg) | |
| **Upload from phone**: scan the QR code and pick your photos | |

### Weather
- **Beside the clock**, for a city you pick by name, with the next hours and the week.
- **Over your wallpaper**: rain, snow and storms, which land on the dock and the widgets.
- **Or the whole sky** as the wallpaper, with the sun, the clouds and the moon as they are in that city.

### Night mode
- **Black screen**: the picture goes black at once while the music or the sound keeps playing. Any button brings it back, except
  volume and the media keys, which still reach the music.
- **Artificial dimming** and **warm light** over every app.
- **Real TV brightness** on TVs with their own panel (boxes on HDMI explain why it is not available).

| | |
|---|---|
| ![Night mode panel with Black screen, dimming and warm light](docs/liquidos/night-mode.jpg) | ![The weather card with the next hours](docs/liquidos/weather.jpg) |
| **Night mode**, with **Black screen** | **Weather**, with the next hours |

### Profiles
- **Up to six people**, each with their own wallpaper, dock, widgets and history, and an optional PIN.
- **Guest mode** hides the calendar, Continue watching and the Wi-Fi name, and writes nothing down meanwhile.
- They belong to liquidOS: YouTube, Netflix and the others keep the account they have open.

### Settings and performance
- **Settings in black glass**, in eight groups, each with its icon, and a **light theme** if you prefer it.
- **See it before you choose it**: moving onto a style, an icon pack or a wallpaper shows it, OK takes it and Back leaves things as they were.
- **Tips for the first days**, a few and one at a time, and names and states for screen readers.
- **Motion and performance** shows the TV's memory and what each option you have on costs, with bars that follow how it is set.
  **Light, Balanced and Full** set everything at once, and suggestions appear only when something asks a lot.
- **Advanced effects**, off to begin with, render the glass again on every frame while things move. They look better and ask more
  of the TV.
- **Kept light**: memory is let go when an app is in front, and Home is not rebuilt when you come back.

| | |
|---|---|
| ![liquidOS settings, Appearance, in the dark theme](docs/liquidos/settings.jpg) | ![liquidOS settings in the light theme, with the icon packs](docs/liquidos/settings-light.jpg) |
| **liquidOS settings**, dark | **The light theme**, with the eight icon packs |
| ![Motion and performance](docs/liquidos/performance.jpg) | ![System and recovery, with the set-up, bloatware and the screensaver](docs/liquidos/system.jpg) |
| **Motion and performance** | **System and recovery**: set-up, bloatware and screensaver |

## Requirements

- Android TV or Google TV with Android 8 or later. It has been tested most on Google TV 14.
- For the set-up, a phone and the TV on the same Wi-Fi. The steps say how to turn on the TV's debugging, which on Android 10 or
  earlier is called *Network* or *USB debugging*. You can turn it off again when you are done.

## Privacy

**liquidOS collects nothing.** No accounts, no analytics, no ads, no crash reporting, no tracking of any kind,
and no server of mine that your TV talks to.

- **Personal features ask first**: the calendar and the YouTube search are off until you switch them on.
- **Everything stays on the TV**: your settings, uploaded wallpapers, calendar events and the Continue watching
  list never leave it. The calendar is read on the TV only to show your next events.
- **The only internet requests** go straight from the TV to public services, without any personal data, and
  only when you use those features:
  - **Wikimedia Commons**, for Explore and the wallpapers that rotate from it.
  - **Binance** and **Yahoo Finance**, for the prices in the market widget (only when the widget is on).
  - **YouTube**, only with *Find YouTube videos* on, once per video in Continue watching: a search for its title and channel, to find the
    video and open it at the right minute, and its picture. Nothing else is sent, and nothing about you.
  - **Open-Meteo**, for the weather, only once you pick a city: it gets the name you search for and the coordinates of the
    city you choose, not where the TV is.
  - **GitHub**, to look for a new version of liquidOS and download it. It asks which version is the newest every 6 hours while
    Home is on screen (you can switch that off in *About liquidOS*), and downloads one only when you press the button.
  - **A link you paste yourself** when uploading a wallpaper from your phone.
- **The phone pages** (set-up, bloatware and photos) are served by the TV itself on your home network, only while the QR code is
  on screen, each with a one-time code. Nothing goes through the internet.
- **Location permission** is only how Android lets an app read the Wi-Fi network's name for the top bar. liquidOS
  never reads where you are.

## The Windows installer is retired

liquidOS now does by itself, from the TV and a phone, what the installer for Windows did. If you used it and need its *Undo*, it is
still in the [files of version 2.9.4](https://github.com/xvexera/liquidOS/tree/v2.9.4), with its instructions.

## License

liquidOS is free to use and to customise with its own settings. It is **not open source**, and this page holds no code: from
version 2.7 on, publishing modified versions, selling it or uploading it elsewhere needs the author's written permission. See
[LICENSE](LICENSE). Version 2.6 and earlier were published under the MIT License and keep it.

The projects, libraries and font inside the app keep their own licenses (MIT, Apache 2.0 and SIL OFL 1.1), listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Credits

- **liquidOS**: crafted with great attention to detail by **Wade** ([@wade9_](https://x.com/wade9_)).
- **[cleanyourtv](https://github.com/Gathin23/cleanyourtv)** by **Gathin** (MIT license, [its text](LICENSES/cleanyourtv-MIT.txt)): the
  open source launcher liquidOS grew from.
- **The list of apps that can be turned off** was made out of what cleanyourtv,
  [tellyscope-devices](https://github.com/man15h/tellyscope-devices) and [TVSlim](https://github.com/jolabs40/TVSlim) know.
- **Wallpapers**: NASA, ESA, CSA, STScI (Hubble and Webb images) and Wikimedia Commons photographers, credited on screen.
- **Weather**: [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0).

**Not affiliated** with Apple, Google, Samsung, Walmart (onn.) or X Corp. "Liquid Glass", "Apple TV", "Google
TV", "Android TV", "onn." and the other names and logos shown belong to their owners and are used only to
describe compatibility or to link to an account.

## Support

Everything here is free. Want to say thanks? 😊

**BTC or USDT, on BNB Smart Chain (BEP20) only**:

```
0x612bd350dd82edc6772b375a5c534540439a9ef7
```

> ⚠ Send on **BEP20 (BSC)** only. This address does not take Bitcoin sent on the Bitcoin network.
