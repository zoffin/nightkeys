# NightKeys

**Only your MacBook's own keyboard and trackpad wake the keyboard light.**

<p align="center">
  <img src="docs/screenshot.png" width="572" alt="The NightKeys settings window">
</p>

A MacBook lights its keyboard for any input, including an external keyboard, mouse or trackpad. If you use those in a
dark room, the MacBook's keys light up every time you type elsewhere or move the pointer, and they stay lit as long
as you keep going. Turning the backlight off doesn't help either, because then it's dark when you do want to type on
the MacBook.

NightKeys lights the keyboard **only when you type on the built-in keyboard or touch the built-in trackpad**. Moving
a mouse, using an external trackpad or typing on an external keyboard never wakes the light. Turn off **Trackpad also
wakes the light** to make it keys only. When you stop, it goes off after the timeout set in
**System Settings > Keyboard**.

- Optionally stays off in bright rooms, using the ambient light sensor and a threshold you pick
- Uses the timeout and low-light mode from **System Settings > Keyboard**, so changes show up in both places
- Changes you make with the brightness keys, Control Center or System Settings while awake and unlocked are kept.
  Display sleep and screen lock turn the light off until you type or touch the trackpad again.
- About 3 MB of memory and no CPU while idle; it sleeps until you press a key or touch the trackpad (see
  [Footprint](#footprint))

## Requirements

- A MacBook with a backlit built-in keyboard and Apple silicon
- macOS 13 Ventura or later
- Karabiner-Elements or a similar tool must not be set to modify the built-in keyboard: NightKeys cannot listen to a
  keyboard that another tool has taken for itself.

Tested on a 14-inch MacBook Pro (Apple silicon) with macOS 26.7.1 Tahoe.

## Install

This fork is built from source; see [Building from source](#building-from-source). Homebrew
(`fratayaydn/tap/nightkeys`) and the upstream release downloads install the original author's build, which has the
updater and no trackpad option.

### First run

1. Open **NightKeys** and turn on **Enable NightKeys**.
2. Allow NightKeys in **Input Monitoring** when macOS asks (or use the button in the window), then click
   **Check Again**.

You can close the window; NightKeys keeps running in the background. To change a setting later, open **NightKeys**
again from Applications or Spotlight.

## Settings

| Setting | Where it lives |
| --- | --- |
| Turn off after (5 s … 5 min, Never) | macOS: "Turn keyboard backlight off after inactivity" |
| Brightness | NightKeys or macOS |
| Stay off in bright rooms | macOS: "Adjust keyboard brightness in low light" |
| Bright above (lux threshold) | NightKeys only |
| Trackpad also wakes the light (on by default) | NightKeys only |

Any touch on the built-in trackpad counts, so a finger resting on it keeps the light on until you lift it. NightKeys
does not follow "Ignore built-in trackpad when mouse or wireless trackpad is present": with that setting on, touching
the ignored trackpad still lights the keyboard unless you turn off **Trackpad also wakes the light**.

The window shows the live reading of the light sensor. Press **Use as limit** in a room where the keyboard
should no longer light up. The sensor sits behind the display bezel and reads low (a fully lit room is often
only about 10 lux), and the lid angle changes the reading noticeably, so calibrate at your usual angle.

Turning off **Enable NightKeys** stops the background agent and hands the backlight back to macOS.

## Updates

**This fork builds with updates turned off.** The updater installs the latest upstream release, which would replace
this build and remove the trackpad setting. A default build's update job exits at once and the window shows no update
controls. To build the updater back in, run `make UPDATES=1`; it then works as described below.

By default, NightKeys asks GitHub for the latest release once a day and installs it if it's newer. At login, it
checks only if about 20 hours have passed since the last check or macOS was updated.
An update is only installed when it's signed with the same Developer ID and notarized by Apple. The disk image
is checked before it's opened, and the app inside is checked again before it replaces the old one. The check
also runs at the first login after a macOS update, in case a fix for that version is already out.

The check is one request to `api.github.com` that sends only the app name and version. macOS asks once whether
NightKeys may show a notification after an update; you can change that later in **System Settings > Notifications**.
With **Install updates automatically** off, NightKeys does not check by itself. Click **Check Now** in the window
to check, and install from there.
Homebrew installs use the same updater. The cask is marked as auto-updating, so `brew upgrade` skips it unless
you add `--greedy`.

## Footprint

The background agent uses about 3 MB of memory and no CPU while idle. It doesn't poll: it only receives events from
the built-in keyboard and, with **Trackpad also wakes the light** on, from the built-in trackpad. The trackpad sends
events only while it is touched, up to about 125 per second, and each one briefly wakes the agent, which notes the
time and goes back to sleep. Mice and external keyboards never wake it. In builds with the updater and automatic
installs on, a separate, short daily update check contacts GitHub and then quits. The settings window runs only
while it is open and quits when you close it.

Measured on macOS 26.7.1 with `footprint` and `top`.

## Permissions

NightKeys needs **Input Monitoring** to notice when a key on the built-in keyboard is pressed.
It never records, stores or sends what you type; it only notes *that* a key was pressed. The built-in trackpad is
covered by the same Input Monitoring permission, and NightKeys never reads what the trackpad reports, only *that* it
reported.

macOS only re-checks this permission when a process starts, so NightKeys checks it each time its window opens.
If you allow or remove it while the window is open, click **Check Again**.

## How it works

- `NightKeys.app/Contents/MacOS/nightkeysd` is a small background agent, registered as a login item through
  `SMAppService`. It listens to the built-in keyboard and, if enabled, the built-in trackpad only (`IOHIDManager`
  matching `Built-In` through `IOPropertyMatch`), so mice, external trackpads and external keyboards are never opened.
- It takes over the backlight through the private `CoreBrightness` framework: it suspends the system's idle
  dimming, turns the light on at your brightness when you type and off after the timeout. When it stops, it
  gives control back to macOS.
- It reads the ambient light sensor through the private `DisplayServices` framework only while you type or use the
  trackpad: when a session starts and at most every 15 seconds during it, never on a timer.
- `CoreBrightness` change notifications keep the timeout and low-light mode in sync with System Settings.
- `NightKeys.app/Contents/MacOS/NightKeys` is the SwiftUI settings window. It runs only while open.
- The agent watches its app bundle through the kernel's event queue (no polling): when the app is replaced by
  an update it restarts with the new version, and when the app is moved to the Trash it quits for good.

NightKeys uses private Apple frameworks. That is why it is not on the App Store, and a future macOS update may
break it. If that happens, please open an issue.

## Building from source

Requires the Xcode Command Line Tools (`xcode-select --install`).

```sh
git clone <URL of this fork> nightkeys   # not the upstream fratayaydn/nightkeys repository
cd nightkeys
make install
```

This builds `NightKeys.app`, copies it to `/Applications` and opens it. To update, pull from this fork and run
`make install` again: settings, the permission and both login items are kept.

### Code signing

macOS ties both the Input Monitoring permission and the login item to the app's code signature. With an ad-hoc
signature every build has a new identity, so each update would lose the permission and leave the background
agent unable to start. Local builds are therefore signed with a self-signed certificate that
`scripts/create-signing-identity.sh` creates on the first build (valid for 10 years, the private key stays in
your login keychain). The same certificate signs every build, so updates keep working.

Even so, Background Task Management pins the login item to the exact build it registered. `scripts/install.sh`
handles that: it unregisters both jobs, replaces the app, registers both again and starts the agent once, which
makes macOS accept the new build.

To sign with your own Apple Developer ID instead:
`make install SIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)"`.

## Uninstall

Move **NightKeys** from Applications to the Trash (or `brew uninstall --cask nightkeys`). The background agent
notices, gives the keyboard backlight back to macOS, removes both login items and quits. Your settings are kept
in case you install it again.

To remove the settings too, use `brew uninstall --zap --cask nightkeys` instead, or run
`defaults delete io.github.fratayaydn.nightkeys` after moving the app to the Trash. If you built it from source,
`make uninstall` in the cloned folder removes both the app and the settings.

Optionally remove NightKeys from **System Settings > Privacy & Security > Input Monitoring**.

## Command line

```sh
/Applications/NightKeys.app/Contents/MacOS/nightkeysd --status   # prints the ambient light reading
/Applications/NightKeys.app/Contents/MacOS/nightkeysd --update-check --force
```

The update command checks now and follows the automatic install setting. Add `--install` to install a newer
version even when automatic installation is off. In builds without the updater (the default here) it does nothing.

## More small Mac apps

- [BalanceKeeper](https://github.com/fratayaydn/balancekeeper): puts the left/right audio balance back when macOS
  shifts it
- [CapsNow](https://github.com/fratayaydn/capsnow): turns off the Caps Lock delay, so quick taps register
- [MicKeeper](https://github.com/fratayaydn/mickeeper): keeps AirPods and iPhones off the microphone, so AirPods don't
  drop to call quality
- [FullscreenKeeper](https://github.com/fratayaydn/fullscreenkeeper): reopens apps in full screen if you quit them in
  full screen

## License

MIT license, see [LICENSE](LICENSE).

The crow in the app icon is the [Font Awesome Free "crow" icon](https://fontawesome.com/icons/crow) by Fonticons,
Inc., licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See
[Resources/ThirdParty](Resources/ThirdParty/README.md).
