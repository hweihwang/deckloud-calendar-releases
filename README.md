# Deckloud Calendar

Deckloud Calendar is an independent calendar app in its own window, not made by Google or Nextcloud GmbH. It works with Google Calendar, Nextcloud, and other CalDAV servers, or without an account. It runs on Windows 11 (x64), Apple Silicon Macs (macOS 14 or later), Linux, iPhone, iPad, and Android.

This repository is for downloads and issues only. The app is not open source, and there is no source code here.

| | |
| --- | --- |
| iPhone and iPad | [App Store](https://apps.apple.com/app/id6831930713?pt=128286558&ct=github-readme&mt=8) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.deckloud.calendar&referrer=utm_source%3Dgithub.com%26utm_campaign%3Dgithub-readme) |
| Mac (Apple Silicon) | [macos-arm64-DeckloudCalendar.dmg](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/macos-arm64-DeckloudCalendar.dmg) |
| Windows x64 | [win-x64-DeckloudCalendar-Setup.zip](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/win-x64-DeckloudCalendar-Setup.zip) |
| Linux x64 | [linux-x64-DeckloudCalendar-Setup.tar.gz](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/linux-x64-DeckloudCalendar-Setup.tar.gz) |
| Linux ARM64 | [linux-arm64-DeckloudCalendar-Setup.tar.gz](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/linux-arm64-DeckloudCalendar-Setup.tar.gz) |
| Windows (winget) | `winget install Deckloud.Calendar` |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.png">
  <img src=".github/assets/hero-light.png" width="960" alt="Deckloud Calendar on a computer">
</picture>

## Google Calendar on a computer

Google makes no calendar app for computers. Deckloud Calendar works as a [Google Calendar desktop app](https://deckloud.com/google-calendar-desktop-app/?utm_source=github): sign in on Google's page in your browser, and your calendars load in seconds.

You can view, add, edit, and delete events, online or offline. Offline changes go to Google once you reconnect. The app talks directly to Google, with no server of ours in between.

Google Tasks do not appear. Calendars shared by others show up only after you tick them at `calendar.google.com/calendar/syncselect`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/google-calendar-dark.png">
  <img src=".github/assets/google-calendar-light.png" width="960" alt="Deckloud Calendar in the Week view for January 10 to 16, 2027, with appointments from a Google account. The left sidebar has a mini calendar and checked Work, Personal, and Family calendars, while the grid shows blue, green, and orange weekday entries including Daily standup, Sonnenhof workshop, Dentist, and Dinner with Mom and Dad.">
</picture>

## Servers

**Tested:** Google Calendar, Nextcloud, Radicale, Baïkal, Stalwart, DAViCal, Xandikos, Cyrus, and SOGo.

**Not tested:** iCloud, Fastmail, mailbox.org, and Synology.

Nothing needs to be installed on your Nextcloud or CalDAV server. With Nextcloud and other CalDAV servers, you can also view and edit tasks. Nextcloud Deck cards with a due date appear beside your events too. Google Calendar syncs events only.

Contacts do not sync.

## Features and price

Works offline, imports and exports `.ics`, and shows before saving who gets an email. If an event changes in two places, both versions stay and you choose.

Free with one account. Paid once, VAT included, no subscription: every computer with Nextcloud (2 without) and 5 Android devices. [Pro](https://deckloud.com/pricing/) for one app €39; all apps (Deckloud, Notes, up to 4 people at home on computers) €59 through 19 March 2027, €79 after.

## Install

Mac (Apple Silicon, macOS 14+): open the disk image, drag to Applications. Signed and notarized. Or use Homebrew:

```sh
brew install --cask hweihwang/nextcloud-deck/deckloud-calendar
```

Windows 11 x64: open the zip and run Setup inside. Unsigned: on "Windows protected your PC", click "More info", then "Run anyway".

Linux x64 and ARM64 (tested on Ubuntu 24.04; GTK 3, WebKitGTK 4.1, unlocked keyring):

```sh
flatpak install https://deckloud.com/flatpak/com.deckloud.Calendar.flatpakref
```

Or check your processor:

```sh
uname -m
```

Unpack the matching `.tar.gz` and run the installer inside without sudo.

Every release includes `SHA256SUMS.txt`.

## Update and remove

Updates itself; turn that off in Settings. Homebrew and Flatpak update their own copies.

Remove on Mac: drag to Trash. Windows: Settings, Apps. Linux: run the uninstall file in the app folder under `~/.local/share`, or:

```sh
flatpak uninstall com.deckloud.Calendar
```

Events stay on the server.

## Privacy and support

Data goes straight between your computer and server; passwords stay on your computer. Usage and error reports hold no titles, places, names, or server addresses, and can be turned off ([privacy](https://deckloud.com/privacy/)).

Open a public issue here or email support@deckloud.com. An independent app, not affiliated with Nextcloud GmbH.
