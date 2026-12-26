# Third-party notices

The liquidOS launcher app (`liquidOS-TV.apk`, and `liquidOS.apk` up to 2.9.2) bundles the libraries and assets below. Each
keeps its own license; this file and the license texts it points to travel with every copy of the app.

liquidOS itself has its own license, see [LICENSE](LICENSE).

## cleanyourtv (MIT License)

The launcher grew from [cleanyourtv](https://github.com/Gathin23/cleanyourtv), Copyright (c) 2026 Gathin (cleanyourtv)
and its contributors, and so did the debloat lists published here up to 2.9.4. Full text:
[LICENSES/cleanyourtv-MIT.txt](LICENSES/cleanyourtv-MIT.txt).

## Libraries (Apache License 2.0)

Full text: [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt), also at
https://www.apache.org/licenses/LICENSE-2.0

| Library | Version | Copyright |
|---|---|---|
| ZXing core (`com.google.zxing:core`), QR codes for "Upload from phone" and the support QR | 3.5.3 | Copyright ZXing authors |
| AndroidX RecyclerView (`androidx.recyclerview:recyclerview`) | 1.3.2 | Copyright The Android Open Source Project |
| AndroidX DynamicAnimation (`androidx.dynamicanimation:dynamicanimation`) | 1.0.0 | Copyright The Android Open Source Project |
| AndroidX libraries they depend on: annotation, annotation-experimental, arch core, collection, concurrent-futures, core, core-ktx, customview, customview-poolingcontainer, documentfile, legacy-support-core-utils, lifecycle (common, runtime, livedata, livedata-core, viewmodel), loader, localbroadcastmanager, print, versionedparcelable | as resolved by Gradle | Copyright The Android Open Source Project |
| Guava ListenableFuture (`com.google.guava:listenablefuture`) | 1.0 | Copyright The Guava Authors |
| Kotlin standard library (`org.jetbrains.kotlin:kotlin-stdlib`, `kotlin-stdlib-common`) | 1.6.21 | Copyright JetBrains s.r.o. and Kotlin Programming Language contributors |
| JetBrains annotations (`org.jetbrains:annotations`) | 13.0 | Copyright JetBrains s.r.o. |

Release builds shrink these with R8, so the app carries only the parts it uses.

## Adapted code (Apache License 2.0)

Parts of the glass and its motion are adapted from these projects, rewritten in Java and changed for a TV. Same
license text as above.

| Project | Used for |
|---|---|
| [AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) by Kyant | The rim refraction (`LiquidGlass.java`), and the glass drop of switches and level bars with its springs (`LiquidKnob.java`) |
| [Glasmio](https://github.com/NEORUAA/Glasmio) by NEORUAA | The spring menus open with (`Springs.java`) |

## The list of "Remove bloatware and trackers"

The list inside the app was made for liquidOS out of what these projects know: which package is what,
how many TVs run without it and what is lost with it. Names and warnings were cut down, translated and changed.

| Project | License | Copyright |
|---|---|---|
| [cleanyourtv](https://github.com/Gathin23/cleanyourtv), its lists for 563 models | MIT, [LICENSES/cleanyourtv-MIT.txt](LICENSES/cleanyourtv-MIT.txt) | Copyright (c) 2026 Gathin |
| [tellyscope-devices](https://github.com/man15h/tellyscope-devices), the same lists as data | MIT, same text | Copyright (c) 2026 Tellyscope contributors |
| [TVSlim](https://github.com/jolabs40/TVSlim), its catalogue | Apache License 2.0, [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt) | Copyright its authors |

## Font (SIL Open Font License 1.1)

| Asset | Copyright |
|---|---|
| Outfit typeface  | Copyright The Outfit Project Authors |

Full text: [LICENSES/Outfit-OFL.txt](LICENSES/Outfit-OFL.txt).

## Pictures

- **Rotating wallpapers** are downloaded at run time from Wikimedia Commons; each one shows its author and
  license on screen while it is the wallpaper. None is stored in this repository.
- **NASA wallpapers** (Hubble and Webb images) are credited to NASA, ESA, CSA and STScI in the wallpaper menu.
  Webb images by ESA/Webb are CC BY 4.0. They are not stored in this repository.
- **Screenshots** in `docs/liquidos/` show some of those wallpapers; their author and license are visible in
  each screenshot.

## Trademarks

liquidOS is an independent project. It is not affiliated with, endorsed by or sponsored by Apple, Google,
Samsung, Walmart (onn.), X Corp. or any app maker whose icon appears in the screenshots. "Liquid Glass", "Apple
TV", "Google TV", "Android TV", "onn.", "Samsung", "X" and the app names and logos shown belong to their
owners and are used only to describe compatibility or to link to an account.
