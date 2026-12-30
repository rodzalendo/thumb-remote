![Thumb Remote: your PC, under one thumb](pictures/banner.png)

# Thumb Remote

Your PC is playing a movie and you're on the couch. Thumb Remote turns your Android phone into its remote: a trackpad, with big rewind, play and forward buttons right under it.

It works over your own network. It's completely free, with no account, no ads and no tracking.

![A short demo: pausing a movie, skipping, typing, changing slides and the sleep timer](pictures/demo.gif)

In English, French, German, Italian, Polish, Russian and Spanish. The app follows your phone's language.

## Download

1. **On the PC (Windows 10 or 11):** [ThumbRemote.exe](https://github.com/rodzalendo/thumb-remote/raw/main/download/ThumbRemote.exe)
2. **On the phone (Android 8 or newer):** [ThumbRemote.apk](https://github.com/rodzalendo/thumb-remote/raw/main/download/ThumbRemote.apk)

<table>
<tr>
<td align="center" valign="top" width="25%"><img src="pictures/remote.png" alt="The remote"><br><sub>The remote</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/home-large-widget.png" alt="Large widget"><br><sub>Large widget</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/slides.png" alt="Your current slide"><br><sub>Your current slide</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/typing.png" alt="Keyboard"><br><sub>Keyboard</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><img src="pictures/apps.png" alt="Sites, programs, windows"><br><sub>Sites, programs, windows</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/power.png" alt="Sleep timer and power"><br><sub>Sleep timer and power</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/home-small-widget.png" alt="Small widget"><br><sub>Small widget</sub></td>
<td align="center" valign="top" width="25%"><img src="pictures/pairing.png" alt="Pairing with a code"><br><sub>Pairing with a code</sub></td>
</tr>
</table>

## What it does

- Trackpad with left and right click, drag and scrolling
- Rewind, play, forward, previous and next, and you choose how far each skip goes
- Volume, mute, brightness and full screen
- Two home screen widgets, so you can pause without opening the app
- Keyboard, with copy, paste, undo and Alt+Tab
- Open websites and programs, switch windows or close them
- Slides, with the current slide on your phone
- Sleep timer, sleep, wake, lock, restart and shut down

It's free, all of it, for good. To add a widget, hold an empty spot on your home screen and choose Widgets.

## Set it up

1. Open ThumbRemote.exe. If Windows says it doesn't recognize the program, choose **More info**, then **Run anyway**. It says that because the program is new and isn't signed with a paid certificate.
2. Say yes when Windows asks for permission. That lets your phone reach the PC.
3. Open ThumbRemote.apk on your phone and allow the install when Android asks.
4. With both on the same Wi-Fi, open the app and tap your PC's name.
5. Check that the phone and the PC show the same four digits, then click **Yes** on the PC.

From then on it starts with Windows and the phone connects by itself.

## What it works with

The pointer, volume and brightness work everywhere. The media buttons press the player's own keyboard shortcuts. They're made for Jellyfin in a browser, and also work with players that use the same keys (J, K, L and F), such as YouTube.

The slide preview shows PowerPoint's slideshow, or anything else that presents in full screen. If the app asks you to update Thumb Remote on the PC, download the PC program again and run it.

## It can't find my PC

- Both have to be on the same network. Guest Wi-Fi usually stops devices from seeing each other.
- Turn off any VPN on the phone and the PC.
- Tap "Can't find it? Enter its address" in the app. Click the Thumb Remote icon next to the PC's clock to see the address.

Still stuck? This is a new app, so please [open an issue](https://github.com/rodzalendo/thumb-remote/issues) and say which phone and Windows version you have.

## Remove it from the PC

Click the icon next to the clock, untick "Start with Windows" and choose Quit. Then delete the folder `%LOCALAPPDATA%\Programs\ThumbRemote`.

[Privacy policy](PRIVACY.md) · [Open source notices](THIRD-PARTY.txt)
