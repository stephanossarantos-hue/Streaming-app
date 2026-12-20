<p align="center">
  <img src="icon-foreground.png" width="160" alt="LiveCastBasts icon">
</p>

<h1 align="center">LiveCastBasts</h1>

<p align="center">
  A mobile live streaming studio. Frame your shot, add a banner, keep your stream keys handy and follow your chat while you go live.
</p>

<p align="center">
  <a href="https://github.com/stephanossarantos-hue/Streaming-app/releases/latest/download/LiveCastBasts.apk"><b>Download the Android app (APK)</b></a>
</p>

<p align="center">
  <a href="https://github.com/stephanossarantos-hue/Streaming-app/actions/workflows/build.yml"><img src="https://github.com/stephanossarantos-hue/Streaming-app/actions/workflows/build.yml/badge.svg" alt="Build status"></a>
  <a href="https://github.com/stephanossarantos-hue/Streaming-app/releases"><img src="https://img.shields.io/github/v/release/stephanossarantos-hue/Streaming-app" alt="Latest release"></a>
</p>

---

## Contents

- [What it does](#what-it-does)
- [Features](#features)
- [Install on Android](#install-on-android)
- [How to go live](#how-to-go-live)
- [The tabs](#the-tabs)
- [Platform setup](#platform-setup)
- [Permissions](#permissions)
- [Floating controls and chat](#floating-controls-and-chat)
- [Use it in a browser](#use-it-in-a-browser)
- [Limits](#limits)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Privacy](#privacy)
- [Build it yourself](#build-it-yourself)
- [Project files](#project-files)
- [Ideas for later](#ideas-for-later)
- [License](#license)

---

## What it does

LiveCastBasts is your pre-stream control room on your phone. You set up how your shot looks, write a banner, keep every platform's server URL and stream key in one place, and watch your chat in a small pop-up while you stream.

It does **not** send video to viewers by itself. Web and Android web-view apps cannot push RTMP streams. Instead, you copy your stream details from the app into a streaming app, start streaming there, and use LiveCastBasts for framing, controls and chat. See [How to go live](#how-to-go-live).

## Features

**Live shot**
- Camera preview with front and back camera switching
- Frame shapes: vertical (9:16), wide (16:9) or square (1:1)
- Sources: camera, screen (computer browsers only) or a title card
- Title banner that shows over your video
- "Be right back" hold screen you can switch on in one tap

**Stream details**
- Saved server URLs and stream keys for YouTube, Twitch, Facebook and one custom slot (Kick, X, TikTok and more)
- Copy buttons for each server and key
- Shortcuts to each platform's dashboard to find your key
- A **Go live** button that lists every destination with copy buttons

**Chat and controls**
- Floating controls with toggles for mic, chat and hold
- Mic level meter
- Twitch chat shown as pop-up messages plus a scrolling list (read-only, no sign-in)
- Always-on-top floating window in Chrome or Edge on a computer, and an in-page panel everywhere else

**Permissions**
- A Permissions page where you allow camera and microphone and see whether each is allowed, blocked or not asked yet

## Install on Android

1. Tap **Download the Android app** at the top of this page.
2. Open the downloaded `LiveCastBasts.apk` on your Android phone.
3. If asked, allow installs from your browser. You can turn this off again afterwards.
4. Open **LiveCastBasts** and tap **Allow** when it asks for camera and microphone.

This is a debug build for testing, so it is not on the Play Store. Android may show a warning about installing an unknown app. That is normal for APKs from outside the Play Store.

## How to go live

1. Open the **Accounts** tab and paste your stream key for each platform you want. Servers for YouTube, Twitch and Facebook are already filled in.
2. Open the **Live** tab, tap **Start camera**, and set up your shot: pick a frame shape, add a banner, switch cameras.
3. Tap **Go live**. You'll see each destination with **Copy server** and **Copy key** buttons.
4. Paste the server and key into your streaming app, then start streaming there.
5. Come back to LiveCastBasts to watch your chat and use your controls.

## The tabs

| Tab | What it's for |
| --- | --- |
| **Live** | Your camera shot, banner, frame shape, hold screen, floating controls and the Go live button |
| **Accounts** | Twitch chat setup and the server URL and stream key for each platform |
| **Permissions** | Allow camera and microphone, check screen sharing and floating preview support |

## Platform setup

Where to find your stream key:

| Platform | Server URL | Where to get your key |
| --- | --- | --- |
| YouTube | `rtmp://a.rtmp.youtube.com/live2` | YouTube Studio, then Create, then Go live |
| Twitch | `rtmp://live.twitch.tv/app` | Creator Dashboard, then Stream Manager |
| Facebook | `rtmps://live-api-s.facebook.com:443/rtmp/` | Facebook Live Producer |
| Others | Shown on the platform | The platform's streaming settings |

Each platform may change its servers or dashboards, so check its help pages if something stops working. Never share your stream key.

## Permissions

LiveCastBasts only asks for permission when you tap a button.

- **Camera:** shows your shot on the Live tab
- **Microphone:** lets you check your mic and use the level meter
- **Screen sharing:** works in computer browsers only, and the browser asks each time
- **Floating preview:** a small preview window on top of other apps, in supported computer browsers

If you tap **Block** by mistake, open your phone's app settings (or your browser's site settings), allow the permission, then reopen the app.

## Floating controls and chat

Tap **Menu** on the Live tab to open the controls.

- **Mic:** mutes or unmutes the mic in the app and shows its level
- **Chat:** turns chat pop-ups on or off
- **Hold:** shows or hides the "Be right back" screen

**Twitch chat:** open the **Accounts** tab, type your channel name and tap **Connect chat**. New messages pop up at the top of the controls and collect in a list below. It is read-only and needs no sign-in.

On a computer in Chrome or Edge, the controls open as a small always-on-top window. If you share a single app, viewers won't see the window. If you share your whole screen, it can appear in the shot.

## Use it in a browser

The same app runs as a web page on GitHub Pages. Camera access needs a secure (HTTPS) address, which GitHub Pages provides. Opening the file straight from your phone's storage usually won't allow the camera.

## Limits

- The app does not send video or audio to viewers. You stream through another app.
- Screen sharing and the floating always-on-top window don't work in the Android app, because Android's built-in browser view doesn't support them. You get the in-page controls panel instead.
- The mic toggle controls the mic inside LiveCastBasts only. It does not change what viewers hear in another streaming app.
- Chat works for Twitch only.
- The APK is signed with a debug key, so it can't be uploaded to the Play Store as it is.

## Troubleshooting

| Problem | Try this |
| --- | --- |
| The camera stays black | Check the **Permissions** tab and allow camera access |
| "Camera blocked" message | Allow Camera for LiveCastBasts in your phone's app settings, then reopen the app |
| The APK won't install | Allow installs from your browser or file manager, and make sure the download finished |
| Copy buttons say copy isn't available | Select the text in the box and copy it by hand |
| No Twitch chat appears | Check the channel name spelling, tap **Connect chat** again and make sure someone has chatted |
| The download link gives a 404 | The latest release has no file named exactly `LiveCastBasts.apk`. Wait for the build to finish, or attach the APK to the release |
| The build fails in Actions | Open the failed run, tap the red step and copy the error text |

## FAQ

**Can I stream straight from the app?**
No. Use it to set up your shot and details, then stream from a dedicated streaming app.

**Does it save my stream keys on a server?**
No. They stay on your device only.

**Why isn't it on the Play Store?**
It's a debug build made for testing and sharing. A Play Store version would need a signing key and a store listing.

**Why does the app ask for the microphone?**
For the mic check and level meter. Nothing is recorded or uploaded.

**Does it work on iPhone?**
You can use the web version in Safari, but the APK is Android only.

## Privacy

- Stream keys, server URLs and settings are saved only on your device
- No account and no sign-in are needed
- No video, audio or keys are uploaded by the app
- Twitch chat connects directly from your device to Twitch's public chat

Never share your stream keys. If one leaks, reset it on the platform.

## Build it yourself

Every push to `main` runs the workflow in `.github/workflows/build.yml`. It:

1. Wraps `index.html` as an Android app with Capacitor
2. Adds camera and microphone permissions
3. Creates the app icon from `icon.png` and `icon-foreground.png`
4. Builds `LiveCastBasts.apk`
5. Saves it as a workflow package and publishes it as a release

To change the app, edit `index.html`. To change the icon, replace the two icon files. Commit, and a new APK builds by itself. You can also start a build by hand from **Actions**, then **Build LiveCastBasts APK**, then **Run workflow**.

## Project files

| File | What it does |
| --- | --- |
| `index.html` | The whole app: interface, camera shot, chat and settings |
| `icon.png` | App icon |
| `icon-foreground.png` | Icon layer for Android's round and squircle shapes |
| `.github/workflows/build.yml` | Builds the APK and publishes it |
| `README.md` | This page |

## Ideas for later

- Chat from more platforms
- Saved shot presets (banner, frame and source)
- Light and dark theme switch
- A signed release build for the Play Store

## License

No license has been added yet, so all rights are reserved by the author. Add a `LICENSE` file if you want others to be able to reuse the code.
