# liquidOS

**A Liquid Glass home screen and debloater for Android TV and Google TV**, built by Wade
([@wade9_](https://x.com/wade9_)) on top of [cleanyourtv](https://github.com/Gathin23/cleanyourtv) by Gathin.

liquidOS turns a stock Google TV box (developed and tested on an onn. 4K Streaming Box, Google TV 14) into
an Apple TV style home screen with frosted glass, **Continue watching**, widgets, night mode and a large
wallpaper collection, and removes the factory ads and trackers. Everything happens over Wi-Fi from a Windows PC: no root, no cable,
nothing uninstalled, and every change can be undone.

> The screenshots below show the launcher in Spanish; it follows the TV's system language (English and Spanish
> are complete).

<p align="center">
  <img src="docs/liquidos/home.jpg" alt="liquidOS home screen with a rotating wallpaper and the glass dock" width="800">
</p>

### New: Continue watching

<p align="center">
  <img src="docs/liquidos/continue-watching.jpg" alt="Continue watching cards on Liquid Glass above the dock, one focused with its X button under it" width="800">
</p>

The videos you left halfway, right on Home: each one a Liquid Glass card with its picture, title and the time
left. OK takes you back into the video, on YouTube at the exact minute you stopped. It shares one sliding row
with the widgets, in the order you choose. (Titles and pictures are blurred in these screenshots.)

| | |
|---|---|
| ![The widgets row with Continue watching and the market card](docs/liquidos/widgets-row.jpg) | ![The Widgets menu with Continue watching and Edit order](docs/liquidos/widgets-menu.jpg) |
| **One row** for the widgets and Continue watching, sliding sideways when they do not fit | **Widgets menu**: switch each one on or off, and **Edit order** |

| | |
|---|---|
| ![Home with the market widget](docs/liquidos/home-widgets.jpg) | ![Night mode panel](docs/liquidos/night-mode.jpg) |
| **Widgets**: market ticker, now playing, calendar | **Night mode**: artificial dimming, warm light, real TV brightness |
| ![Wallpaper menu](docs/liquidos/wallpaper-menu.jpg) | ![Upload a wallpaper from a phone](docs/liquidos/upload-from-phone.jpg) |
| **Wallpapers** (the menu before 2.8, now a full-screen gallery) | **Upload from phone**: scan the QR code, pick one or several photos |
| ![Calendar](docs/liquidos/calendar.jpg) | ![Launcher settings](docs/liquidos/settings.jpg) |
| **Calendar** pill with the upcoming events of the TV's Google accounts | **liquidOS settings**: home, icon packs, glass, motion, system |
| ![Liquid Glass icons](docs/liquidos/glass-icons.jpg) | |
| **Liquid Glass icons**: each app's logo alone on frosted glass (some apps' icons may not look right yet) | |

## Features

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

### Home screen
- **Liquid Glass** pills, dock and widgets: a blurred, refracting copy of the wallpaper behind every panel,
  with an adjustable blur and a glass rim on the icons.
- **Real-time glass (Advanced effects)**: by default the dock's refraction is worked out once and reused, with
  a plain blur while you scroll, which keeps a small box fast. Turn on *Advanced effects* (liquidOS settings >
  Liquid Glass and motion) and the glass is rendered again on every frame while things move, with lifted cards
  and larger icons: it looks smoother and more alive, but it uses more GPU and memory, so it depends on the TV.
- **Apple TV style focus**: a soft light follows the focused tile and the top buttons.
- **Eight icon packs**, from *System* (each app's own banner) to *Glass*, *Gradient* or *OLED*, and a style of its own
  for any app: hold OK on it.
  All but System cut each app's logo out of its banner or icon, so a few apps can come out wrong (cropped,
  too dark or with leftover background); switch back to System if one looks off.
- **Top bar**: calendar, night mode, Wi-Fi (icon only, crossed out when offline) and Settings.
- **Clock, greeting, date and app name** with their own material, font, colour, size and animation, or all in sync.
- **Christmas mode**: lights on the dock, snow that settles, and Santa with his sleigh. Your own setup comes back when it is off.
- **Profiles**: up to six people, each with their own wallpaper, dock, widgets and history, with an optional PIN. The apps
  keep the account they have open.

### Weather
- **Beside the clock**, for a city you pick by name, with the next hours and the week.
- **As a background**, off to begin with: rain, snow, storms, clouds and fog over your wallpaper, or the whole sky, with the
  sun, the clouds and the moon as they are in that city. Drops and snow land on the dock and the widgets.
- **You choose** the frames (15, 30 or 60), the detail, and whether it pauses while you use the remote.

### Widgets
- **One sliding row**: the market card, now playing and Continue watching share a row that glides sideways
  when they do not fit. Left and Right walk the whole row; Up and Down leave it.
- **Edit order** in *Settings > Widgets*: pick a widget up with OK, move it with Up and Down, put it down with OK.
- **Market**: BTC, ETH, S&P 500 and more, with a 24 h sparkline. The card keeps its size as it rotates
  between assets.
- **Now playing**: the music or video playing on the TV, with controls.
- **Calendar** (off until you switch it on): upcoming events from the calendars you choose, with a reminder.
- **Guest mode** hides the calendar, Continue watching and the Wi-Fi name, and writes nothing down meanwhile.

### Night mode
- **Artificial dimming** up to 100 % and **warm light** over every app.
- **Real TV brightness** on TVs with their own panel (boxes on HDMI explain why it is not available).

### Wallpapers
- **A full-screen gallery**: liquidOS (space, nature, abstract, retro), Explore, My photos, Favourites, colours, by
  time of day, adaptive (follows the focused app) and OLED black.
- **Moving wallpapers** drawn by liquidOS: digital rain, wave, towers of light, core, rings, aurora and arabesques, each with
  its colour, speed and frame rate. They ask more of the TV than a still picture, and the app says so.
- **Preview on the real Home** before applying: OK on a picture shows it behind your own dock and widgets. From there
  you can also customise it, mark it as a favourite or add it to the rotation.
- **Explore** brings featured photographs from Wikimedia Commons by category, with their author and licence.
- **Customise**: dim, blur, framing, the fade between pictures, and *Keep text readable*, which darkens only the bright
  areas behind the clock and the dock.
- **Rotation** from Explore, your photos, favourites, liquidOS or your own selection. In random order none comes back
  until all have been shown, and it moves on only while Home is on screen.
- **Upload from phone**: the TV shows a QR code; the phone opens a page served by the TV on the home network and picks
  one or several photos (or pastes a link). They go to My photos. The page only works while the QR code is on screen,
  carries a one-time token and accepts images only.
- **Storage** shows what the pictures take up and clears what nobody kept.

### Set-up and clean-up, with no PC
- **Set up this TV**: scan the QR code with any phone and follow the steps. Home opens liquidOS and the other launchers are
  turned off; it can be undone.
- **Remove bloatware and trackers**, in *About liquidOS*: with the same QR code, choose on the phone which built-in apps go
  off, by kind, each with what is lost without it. Nothing is deleted, and the same page brings back the ones you pick.
  Only apps from a checked list are offered, never what the TV needs.

### Performance
- About 100 MB of RAM on Home on a 2 GB box, 0 % CPU when idle.
- Home is not rebuilt when you come back from an app unless apps were installed or removed, so returning
  from YouTube takes about 120 to 150 ms.
- Memory is let go when an app is in front (wallpaper released, garbage collected a few seconds later), and
  rebuilding Home no longer leaks the previous copy.
- **Glass that follows a slide for little cost**: while the widgets row slides, each card keeps its content and
  most of its glass in a cached layer; only the wallpaper right behind it is drawn again each frame (about the
  same frame time as the row with no glass at all).
- **Rows fade instead of being cut**: scrolled app rows go on up to just under the widgets and fade out there.
  Only that strip is drawn through a small offscreen layer, and only while the grid is scrolled.

## liquidOS Installer

A one-step installer for Windows: double-click **`liquidOS Installer.cmd`** and follow the screen.

<p align="center">
  <img src="docs/liquidos/installer.png" alt="liquidOS Installer in the Windows console: rainbow logo, DEBLOATER banner and the finish screen" width="560">
</p>

1. **Language**: English or Español (preselected from Windows).
2. **Gets the PC ready**: finds ADB, or downloads Google's platform-tools by itself.
3. **Finds the TV** on the network (or takes its address), and pairs with a code when the TV uses Wireless
   debugging.
4. **Shows what it will do** in plain words and asks before touching anything.
5. **Backs the TV up** on the PC first: which apps are on and off, the Home app, the system settings, the TV
   details, and optionally the APKs of the apps you installed.
6. **Installs liquidOS**, then asks which optional permissions to give it (calendar, now playing, night mode, real
   brightness). The answer is no unless you say yes.
7. **Makes liquidOS the Home screen** safely: it first checks that liquidOS starts, and if Home does not
   take, the factory Home is put back so the TV is never left without one. On Google TV it walks you through
   re-joining the Wi-Fi once when the Google setup app still owns the network.
8. **Debloater** (optional, no by default): turns off the factory ads, trackers and extras from that model's list
   (147 models in `examples/`). Apps are disabled, never deleted. It keeps the Google setup app while it owns the
   saved Wi-Fi network, and never touches the apps that drive the HDMI inputs.
9. **Copies a theme** with its wallpapers.

**Undo**: open the installer again and choose 2. It reads the backup and turns the factory apps and the
factory Home back on.

### Installing without a PC

Open the **Downloader** app (by AFTVnews) on the TV, enter the code **`5857151`** and choose Install. The code always gives the
latest version (`github.com/xvexera/liquidOS/releases/latest/download/liquidOS-TV.apk`). Open liquidOS and it shows a QR code
with the rest of the steps.

### Updating

- **From 2.6 on**: *liquidOS settings > About liquidOS > Search for updates* downloads the new version and shows **Update**. From
  2.9.2 or earlier that brings the new liquidOS, an app of its own: one press installs it and your settings go over.
- **From a version before 2.6**, on the TV itself: open the **Downloader** app (by AFTVnews), enter
  the code **`5712987`** and choose Install. The code always gives the latest version
  (`github.com/xvexera/liquidOS/releases/latest/download/liquidOS.apk`), which installs the new liquidOS. Your settings stay. The first time, Android asks you to allow Downloader to install apps.

If Android says the app was not installed, the launcher you have was signed with another key (for example, one you built
yourself): it has to be removed first, and its settings go with it.

### Requirements
- A Windows 10 or 11 PC on the same Wi-Fi as the TV.
- On the TV: *Settings > System > About*, press *Build* 7 times, then turn on *USB debugging* (and *Network
  debugging* or *Wireless debugging* if your TV has it). Turn debugging off again when you are done.
- `liquidOS-TV.apk` from the [latest release](https://github.com/xvexera/liquidOS/releases/latest), saved in the
  `tools` folder, next to the installer script.

## Privacy

**liquidOS collects nothing.** No accounts, no analytics, no ads, no crash reporting, no tracking of any kind,
and no server of mine that your TV or PC talks to.

- **Personal features ask first**: the calendar and the YouTube search are off until you switch them on, and the
  installer grants their permissions only if you say yes.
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
- **Upload from phone** works only on your home network: the TV serves the page itself, only while the QR code
  is on screen, with a one-time code. Nothing goes through the internet.
- **Location permission** is only how Android lets an app read the Wi-Fi network's name for the top bar. liquidOS
  never reads where you are.
- **The installer** runs on your PC and talks only to your TV on your network. It downloads Google's ADB tools
  from Google if they are missing. Backups are saved in a folder on your PC and are never uploaded.
  They list your apps and settings: do not share the `backup` folder.
- **The debloater** turns off the TV's factory trackers and ads: it shares less with the TV maker, not more.

## Changelog

What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## Credits

- **liquidOS**: crafted with great attention to detail by **Wade** ([@wade9_](https://x.com/wade9_)).
- **Based on [cleanyourtv](https://github.com/Gathin23/cleanyourtv)** by **Gathin** (MIT license, see
  [its text](LICENSES/cleanyourtv-MIT.txt)): the launcher it grew from, the debloat lists and the safety rules for
  Google TV.
- Wallpapers: NASA, ESA, CSA, STScI (Hubble and Webb images) and Wikimedia Commons photographers, credited on
  screen.

## License

liquidOS is free to use and to customise with its own settings and themes. It is **not open source**: from version 2.7
on, publishing modified versions, selling it or uploading it elsewhere needs the author's written permission. See
[LICENSE](LICENSE). Version 2.6 and earlier were published under the MIT License and keep it.

cleanyourtv, the libraries and the font inside the app keep their own licenses (MIT, Apache 2.0 and SIL OFL 1.1), listed
in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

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

---


## About cleanyourtv

liquidOS stands on [cleanyourtv](https://github.com/Gathin23/cleanyourtv) by Gathin: the original open source project that
strips the bloatware from Android TV and Google TV over Wi-Fi and replaces the stock home screen, with debloat lists for
147 TV models. Its tools, its documentation and its own launcher are there.
