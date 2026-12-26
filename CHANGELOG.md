# Changelog

What changed in liquidOS, newest first. For the project it grew from, see the
[cleanyourtv releases](https://github.com/Gathin23/cleanyourtv/releases).

## 2026-12-26 (2.9.5)

- Fixed: after *Update* the TV could show another app that was open behind, such as Downloader. liquidOS now comes back by itself and says which version it is.
- The menu of the Settings button starts with *liquidOS settings*; the TV's own settings are at its end.
- **Sync style** no longer loses the other style: turn it off and the clock or the app name gets back the one it had.
- Fixed: the calendar switched on from the Widgets menu did not ask for its permission, so it was on and nowhere to be seen.
- *Now playing* and *Continue watching* say what is missing when the TV was never set up.
- Fixed: *Reduce motion* did not reach the settings themselves until you went back to Home.
- The settings go back to the row you left even when others appeared above it, and the clock's preview greets by name.
- *Clock and date* and *Name of the selected app* are a short list now: each row says what is chosen and opens its own choices, with the preview always in sight.
- The name of the selected app can be hidden, set to the left, the centre or the right, and has three sizes; its usual one is slightly smaller.
- The greeting can be hidden, or go without your name. The date is larger, and short by default beside the weather.
- *Sync style* asks which style to keep, the clock's or the app name's, drawing both and showing the result as you move. Both pages have *Restore the design*.
- Choosing works the same everywhere: moving onto an option shows it, OK takes it and *Back* leaves things as they were, also in the rows with arrows. Options are fewer to a line and larger, to read from the sofa.
- The icon packs are seen on some of the TV's own apps before choosing one, and a wallpaper collection opens on the one in use.
- The animations of the clock and of the app name are much shorter. While an arrow is held names go by as they are, and the one it stops at comes in with its animation.
- liquidOS settings in eight groups instead of nine: *Profiles and privacy* are one, and *System and recovery* has *Set up this TV* and *Turn off bloatware and trackers*. Christmas is under *Seasons*, and the finer weather settings under *Advanced options*.
- With more than one profile, the settings say which are yours and which are for the whole TV.
- The Settings menu on Home starts with liquidOS, leaves the TV's settings under a line, and shows the update only when there is one.
- The remote's settings button, where the TV hands it to liquidOS, opens a small panel with display, network and apps.
- On a new installation, four short tips on Home, one at a time and never about what you have found already. *Show the tips again* is in *System and recovery*.
- *Remove bloatware* is now *Turn off bloatware*, which is what it does: nothing is deleted.
- Screen readers say the name of each app, the state of each switch, the level of each bar and which option is in use. The explanations under the settings are larger.
- *Explore* in the wallpapers opens on *All*, with some of every category; Christmas comes after it in season. Its category buttons are no longer cut at the bottom.
- Some texts were corrected.

## 2026-12-26 (2.9.4)

- **Remove bloatware and trackers**, in *About*, below *Set up this TV*, which ends by offering it: with the same QR code, the phone shows the built-in apps this TV can do without, by kind: ads and tracking, store demo, the maker's own, streaming, assistants, mirroring. Nothing is ticked beforehand and nothing is deleted: they are turned off, and the same page turns them back on, those ticked or all at once. Only apps from a checked list are offered, each with what is lost without it; what the TV needs, and the keyboard, screensaver or accessibility service in use, never appear.
- When it is done the phone and the TV both say so, with how many apps changed, and *Exit* goes back to the TV.
- The phone's pages have icons, the tiles of the settings: one for each step and each kind of app.
- Fixed: leaving the set-up while the TV was paired ended it with an error; what it had done stayed done.

## 2026-12-26 (2.9.3)

- **The TV sets itself up**, with no PC: the first time, liquidOS shows a QR code, and any phone, iPhone or Android, opens the steps. The TV pairs with its own wireless debugging, turns the other launchers off, makes Home open liquidOS and gives it its permissions. The steps say where the developer options are, on the TV and on the phone, both in black glass. In *About > Set up this TV* it can be done again, or undone to return to the original launcher.
- liquidOS has **a package name of its own**, `com.liquidos.launcher`, so Android takes it for another app. From 2.9.2, *Search for updates* as always: the last version under the old name comes first, installs the new one with one press, and the settings, profiles and wallpapers go over by themselves. The set-up then removes the old one.
- *About* has what liquidOS does not do: no ads, no trackers, no account needed.
- A new liquidOS starts with **no widgets**: they are switched on in *Widgets*. Where it was already installed they stay as they were.
- In Android's own lists the app is called liquidOS, not Home.
- A new **icon and banner**: a TV of liquid glass, in the family of Liquid Search. The banner is in *About*, and the logo, in white, takes the place of the house beside *liquidOS settings*.
- **Sync style** no longer ties the animations: with it on, both sheets show the clock's and the app name's, each its own.

## 2026-12-26 (2.9.2)

- The settings are black, in dark grey cards with a thin rim of glass; the light follows the focus.
- **Light theme for the settings**, in *Appearance > Settings theme*: white cards on pearl grey and blue round what has the
  focus; the icons turn white too, their colours deep enough to be seen on it. Home and its menus stay as they are. In
  the dark one the second lines are easier to read.
- Questions, the PIN and a wallpaper's own bar and options are the same black glass; what opens from Home's buttons follows
  Liquid Glass, or the colour chosen without it. Questions and panels come up from the bottom.
- One kind of button and of switch everywhere, and short messages drop from the top.
- No more grey rectangles behind the focused thumbnail, menu or glass button.
- **Motion and performance**: *What costs the most* shows only what is on, and its bars follow how each thing is set: a moving
  wallpaper at 15 fps hardly counts, at 60 it does; weather over your wallpaper costs less than the whole sky. The frames
  are changed right there. Suggestions appear only when something really asks a lot.
- **Settings icons** in colour, with the drawings of Liquid Search on the same square tiles.
- Fixed: the calendar showed events of past days as today's after the TV woke up or while its clock was not set yet.
- **Sliders** as in Liquid Search: a thin line in the colour of its icon and a capsule that turns into glass as it moves.

## 2026-12-26 (2.9.1)

- **Weather over the wallpaper** is now in *Wallpaper > Customise*, with a way to its settings, and a tick beside *Apply* when
  you try another wallpaper. It is seen as you turn it on, and stays on when the wallpaper changes.
- Over a wallpaper only **rain, snow and storms** are shown now. Clouds and fog dulled the picture; on a dry day nothing runs,
  so the TV has less to do. The whole sky keeps everything.
- The weather asks for **your city** before it can be turned on, wherever you turn it on. Removing the city turns it off.
- **Less memory** while you go through the settings and the wallpapers: what each page leaves behind is cleared as soon as
  you stop, not only back on Home.
- Fixed: settings opened on *Home and apps* even when asked for another section, from the Weather card or the green arrow.
- Fixed: the menu behind got squashed while the keyboard was open.

## 2026-12-26 (2.9)

### Moving wallpapers
- **Seven of them, drawn by liquidOS**: Digital rain, Wave, Towers of light, Core, Rings, Aurora and Arabesques. Each has its
  colour, brightness, amount, speed, frame rate and an off switch. They stop while an app is open.
- They keep moving while you use the remote, and at 30 fps, as they come, Home stays smooth over them.

### Clock, greeting and app name
- **Materials** (glass, outline, neon, metal, gradient), nine fonts with two dot-matrix ones among them, soft and vivid colours, sizes
  and seven animations.
- **Sync style** gives them all the same look, and the app's name can still take each app's colour.

### Christmas mode
- Lights on the dock, snow that settles on the dock, the widgets and the buttons, and Santa, who comes in his sleigh and
  shovels the snow away. Your wallpaper and weather come back when you turn it off.

### Icons and glass
- **Glass icons**: each app's logo in white on glass, and logos are cut out better. *Liquid Dark* is gone and *Liquid Light* is
  now *Light*.
- Without Liquid Glass, the dock, buttons, widgets and menus share one colour you choose.

### Weather
- The whole sky is much lighter on the TV. Rain falls slower, and it no longer changes its frame rate by itself.
- *While you use the remote* is now simply always on, or pause.

### Settings
- They are called **liquidOS settings**, every row has its icon, and the menu fits whole on the screen.
- **Motion and performance** shows the TV's memory, what each option costs and what to turn down first.
- **New versions**: liquidOS looks for one every 6 hours and shows a green arrow on Settings. It downloads nothing until you
  press the button, and you can switch it off in *About liquidOS*.
- 24 more categories in Explore.

### Fixed
- Going down from the dock no longer jumps.
- A crash when Home was rebuilt, and memory that piled up after changing settings.

## 2026-12-25 (2.8.1)

- **Fixed**: with the TV in Hebrew, 2.8 closed as soon as it opened.
- Hebrew is no longer included. A TV in Hebrew shows liquidOS in English.

## 2026-12-25 (2.8)

### Wallpapers, from scratch
- **A full-screen gallery** instead of the menu: liquidOS, Explore, My photos, Favourites, colours, by time of day,
  adaptive and OLED black. Six new scenes: mountains, dunes, waves, spheres, synthwave and stripes.
- **Preview on the real Home** before applying, with the glass already showing the new picture.
- **Customise**: dim, blur, framing, fade, and *Keep text readable*, which darkens only the bright areas behind the clock
  and the dock.
- **One rotation** from any source or your own selection. Random order goes through all before repeating, and a
  picture that cannot be read is skipped.
- **Several photos at once** from the phone. They go to My photos instead of replacing the wallpaper.
- **Storage** page. What you had (photos, rotation, interval, credit) is carried over.

### Glass and dock closer to tvOS 26
- **Clear glass**: the white tint and the sheen are nearly gone. The rim folds the wallpaper back on itself, as a thick
  piece of glass does, with a hairline of light that takes the colours behind it. The line where the picture turns is
  read from a smoother copy, so stars do not become streaks.
- **Dock**: the focused app grows 18% and stays centred, at the same distance from every edge of the dock, and the
  corners of both share a centre.
- **The dock keeps its frame while it scrolls**: it used to switch to a plainer glass on the way, and its top faded out
  under the widgets.
- **Widget cards rise with focus** like the apps in the dock: they grow, come in from the side focus came from and land.

### Profiles
- **Up to six people on one Home**, each with their own wallpaper, photos, dock and order, widgets, calendars and
  Continue watching history. What you have today is the main profile, in the same place as before.
- **An avatar in the top bar** switches between them without a restart. It is only there with more than one profile.
- A new profile starts with your apps in the same order, and with the calendar, Continue watching and Now playing off.
- **PIN** of four digits for any profile. The one of the main profile opens them all.
- **Ask who is watching**, once when the TV starts. Off unless you want it.
- Profiles belong to the launcher. YouTube, Spotify, Netflix and the others keep the account they have open.

### Icon packs
- **Nine looks for every app tile**: Stock, Liquid Glass, Liquid Dark, Liquid Light, Gradient, Ambient, Monochrome, OLED
  and White Glass. Each one is made on the TV from the logo the app itself brings, cut from its banner or its adaptive
  icon, trimmed and evened out in size. A banner that cannot be cut goes whole inside the tile.
- **A picker that shows them**: a real tile with the name under it in Launcher settings. OK, then Left and Right.
- **Hold OK on an app** for its own style, logo, background colour and size, with the tile changing as you go, and one
  row to undo it all. App info is in the same menu.

### Weather
- **Beside the clock**: an animated icon and the temperature of a city you pick by name. The TV is never located
  for it. OK opens the next hours, feels like, humidity, wind and the week.
- **Weather background**, off to begin with: rain, snow, storms, clouds and fog **over your wallpaper**, or **the whole
  sky as the wallpaper**, with the sun as high as it is in that city, that day and hour, clouds that drift with the real wind, sunset colours, stars and the moon in its real phase.
- **It lands on things**: drops splash on the dock and on the widget cards, and drip from under them. Snow settles on
  them, follows their corners, and is shaken off by whatever takes focus. Dock and widgets have a switch each.
- It is drawn behind Home, so nothing crosses a logo or a line of text.
- **Your choice of 15, 30 or 60 frames**, of detail, and of what it gives up while you use the remote: Dynamic, Pause or
  Nothing. If the TV falls behind it steps down on its own. Lightning is off unless you turn it on.
- **Weather among the wallpapers**: its card in the gallery opens its settings.
- **Preview** of ten conditions on your own Home. Conditions can also be chosen by hand, without a city.
- Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0), asked for every half hour while Home is on
  screen.

### Launcher settings, in nine groups
- Groups on the left, their rows on the right. Back returns to the group, and each remembers its row.
- **Light, Balanced and Full** profiles, and **Reduce motion**. The animation setting of Android is respected.

### Privacy
- **Guest mode**, pause and clear for the Continue watching history, and a choice of calendars.
- On a new install the calendar and the YouTube search start switched off. An update keeps them as they were.

### Installer
- liquidOS goes on and becomes Home first; the debloater comes last, is optional and defaults to no.
- Permissions for the calendar, music and brightness are asked for instead of being granted without a word.
- Undo restores the TV it is connected to, told apart by its fingerprint.

### Fixes
- Opening liquidOS from its own icon while it was already the Home could close it with an error.
- The market card says how old its price is when there is no connection, and does not rotate while focused.
- The Continue watching list and its pictures are read off the main thread.
- 36 texts that were still in English are now in Spanish.
- In Spanish, Home says "Buenas tardes" until eight, not "Buenas noches" from five.

### License
- liquidOS is closed source from 2.7 on: free to use and to customise with its settings, see [LICENSE](LICENSE). Version 2.6
  and earlier keep the MIT License. The license texts of everything it is built on now come inside the app too.

## 2026-12-25 (2.7)

- **Glass app library button**: the same glass as the top buttons, and it grows with focus.
- **Smooth over any wallpaper**: a detailed photo could halve Home's frame rate, because the whole picture was painted
  again on every frame. It now has a layer of its own that the display hardware puts behind Home. On an onn 4K box, with
  a photo full of stars, janky frames in the dock went from 88% to 3%.
- **Zero blur**: the rim of the glass takes its picture from a small smooth copy instead of the full-size wallpaper, and
  the widget row keeps its glass in one layer instead of refracting it again on every frame.
- **Top buttons**: moving between them brightens one piece of glass in place. Before, two pieces faded over each other
  and the old one vanished in a single frame. The focused button grows a little, and its light with it.
- **Focus light on the tiles**: it belongs to the tile, so it grows, leans and moves with it and no longer crosses the
  gap between two tiles.
- README: how to update an older version from the TV with the Downloader app.

## 2026-12-25 (2.6)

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
