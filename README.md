# Deckloud Calendar

Deckloud Calendar opens calendars and tasks from Nextcloud and other CalDAV servers, plus dated Nextcloud Deck cards, on Mac, Windows, Linux, iPhone, iPad, and Android. This repository has downloads and issues, not source code. The app is not open source.

| | |
| --- | --- |
| iPhone and iPad | [App Store](https://apps.apple.com/app/id6831930713?pt=128286558&ct=github-readme&mt=8) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.deckloud.calendar&referrer=utm_source%3Dgithub.com%26utm_campaign%3Dgithub-readme) |
| Mac (Apple Silicon) | [macos-arm64-DeckloudCalendar.dmg](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/macos-arm64-DeckloudCalendar.dmg) |
| Windows x64 | [win-x64-DeckloudCalendar-Setup.zip](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/win-x64-DeckloudCalendar-Setup.zip) |
| Linux x64 | [linux-x64-DeckloudCalendar-Setup.tar.gz](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/linux-x64-DeckloudCalendar-Setup.tar.gz) |
| Linux ARM64 | [linux-arm64-DeckloudCalendar-Setup.tar.gz](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/linux-arm64-DeckloudCalendar-Setup.tar.gz) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.png">
  <img src=".github/assets/hero-light.png" width="960" alt="Deckloud Calendar on a computer">
</picture>

## Servers and features

Desktop: Nextcloud, Radicale, Baïkal, Stalwart, DAViCal, Xandikos, Cyrus, SOGo. Google Calendar: phones and tablets only. Untested: iCloud, Fastmail, mailbox.org, Synology. Contacts do not sync.

Works offline, imports and exports `.ics`, and shows before saving who gets an email. If an event changes in two places, both versions stay and you choose.

Free for up to two accounts. Bought inside the app (paid once, VAT included, for up to two computers), Pro for one app is €39, and Pro for all three apps (Deckloud, Deckloud Calendar and Deckloud Notes) is €59 through 19 March 2027 and €79 from 20 March 2027 ([pricing](https://deckloud.com/pricing/)).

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
