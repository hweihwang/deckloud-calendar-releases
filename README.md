# Deckloud Calendar

Your appointments and tasks on iPhone, iPad, Mac, Windows and Linux, straight from the server you already use: Nextcloud, Radicale, Baïkal or another CalDAV server. Android is waiting for Google Play's review.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.png">
    <img src=".github/assets/hero-light.png" width="960" alt="Deckloud Calendar on a Mac and an iPhone, showing a week of appointments and the month view">
  </picture>
</p>

This repository holds the desktop downloads, update files, `SHA256SUMS.txt` and the public issue tracker. More at [deckloud.com/calendar](https://deckloud.com/calendar/).

## Download

| Platform | Status | Get it | Requirements |
| --- | --- | --- | --- |
| iPhone and iPad | Live (`1.0.0`) | [App Store](https://apps.apple.com/app/id6831930713?pt=128286558&ct=github-readme&mt=8) | iOS or iPadOS 17.0 or later |
| Mac (Apple Silicon) | Live (`v0.2.5`) | [macos-arm64-DeckloudCalendar.dmg](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/macos-arm64-DeckloudCalendar.dmg) | macOS 14 or later on Apple Silicon. Signed and notarized. Intel Macs are not supported. |
| Mac (Homebrew) | Live (`v0.2.5`) | `brew install --cask hweihwang/nextcloud-deck/deckloud-calendar` | macOS 14 or later on Apple Silicon |
| Windows | Live (`v0.2.5`) | [win-x64-DeckloudCalendar-Setup.zip](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/win-x64-DeckloudCalendar-Setup.zip) | Windows 11 x64. Open the zip, then open Setup, no need to extract (unsigned, so SmartScreen may warn). A portable zip is in Releases. |
| Windows (winget) | Waiting for review | `winget install Deckloud.Calendar` once [microsoft/winget-pkgs#505716](https://github.com/microsoft/winget-pkgs/pull/505716) is merged | Windows 11 x64 |
| Linux (Flatpak) | Live (`v0.2.5`) | `flatpak install https://deckloud.com/flatpak/com.deckloud.Calendar.flatpakref` | x86_64 and arm64. Updates with `flatpak update`. |
| Linux x64 and arm64 | Live (`v0.2.5`) | [x64 Setup.tar.gz](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/linux-x64-DeckloudCalendar-Setup.tar.gz) · [arm64 Setup.tar.gz](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/linux-arm64-DeckloudCalendar-Setup.tar.gz) | Tested on Ubuntu 24.04. Needs GTK 3, WebKitGTK 4.1 and an unlocked Secret Service keyring. Plain `.tar.gz` archives are in Releases. |
| Android | Waiting for Google Play's review | Coming soon | Android |

The desktop app updates itself on Mac, on Windows when installed with Setup, and on Linux when run from the installer's folder. Flatpak updates with `flatpak update`. Every release includes `SHA256SUMS.txt`.

## What it does

- **Straight to your own server:** signs in to Nextcloud in your browser (Login Flow v2, no app password) or to any CalDAV server, with no Deckloud relay and nothing to install on the server.
- **Appointments, tasks and Deck cards together:** Today, list, day, 3-day, week, month and year views; tasks (`VTODO`) with due and start dates, priorities, tags, subtasks and repeats, in the same lists Nextcloud Tasks uses; dated Nextcloud Deck cards next to your schedule.
- **Offline first:** every change saves on your device first and uploads when you are back online. If someone edited the same item meanwhile, you keep both versions and choose.
- **Invitations:** before saving, the app shows who a change will notify. Invite people and rooms, check free/busy times and answer invitations.
- **Quick entry:** type an appointment the way you would say it, like "Lunch with Noah tomorrow at 12:30".
- **On your computer:** your next meeting in the menu bar or system tray with one-click join, quick search (`Cmd+K` / `Ctrl+K`), and dragging an undated Deck card onto the week to give it a due date.
- **On iPhone and iPad:** Home Screen widgets (iOS 17 or later), quick adding from the share sheet and Shortcuts, `.ics` import and export, backup and restore, in about 70 languages.

## Tested CalDAV servers

- **Works:** Nextcloud, Radicale, Baïkal, Stalwart, DAViCal, Xandikos and Cyrus (checked with automated create, edit and delete tests).
- **Does not work yet:** SOGo.
- **Not tested yet:** iCloud, Fastmail and mailbox.org. Google sign-in is not available yet.

Server versions and test results: [deckloud.com/caldav-calendar-desktop-mobile](https://deckloud.com/caldav-calendar-desktop-mobile/).

## Free, Pro and organizations

- **Free with up to two accounts:** every calendar view, tasks, dated Deck cards, offline sync, reminders, `.ics` import and export, backup and restore.
- **Pro** adds more accounts, saved views, templates, bulk task edits, time planning for tasks and calendar sets, plus the week and month widgets on iPhone and iPad.
- **Prices:** on iPhone and iPad, $39 once, $29 a year or $9 a month (US prices). On Mac, Windows and Linux, one €19 payment (VAT included) unlocks Pro for Deckloud, Deckloud Calendar and Deckloud Notes together on up to two computers. Pro bought on iPhone, iPad or Android counts on your computers too.
- **Organizations:** one yearly Deckloud license for your Nextcloud server covers Deckloud, Deckloud Calendar and Deckloud Notes for your members, with nothing installed on your server. On Mac, Windows and Linux, the desktop app also reads an offline license from your MDM or policy file, with no license traffic to Deckloud. See [deckloud.com/business](https://deckloud.com/business/).

## Privacy

Your calendars, events, tasks, attendees and server addresses go directly between your device and your server. Deckloud never receives them. Release builds send anonymous crash and usage reports to PostHog that never include titles, locations, attendees or server addresses; you can turn them off in **Settings > Privacy**, and your organization can turn them off on devices it manages. Details in section 3 of the [privacy policy](https://deckloud.com/privacy/#calendar).

## Other Deckloud apps

- [Deckloud](https://deckloud.com) for Nextcloud Deck ([desktop releases](https://github.com/hweihwang/nextcloud-deck-desktop-releases))
- [Deckloud Notes](https://deckloud.com/notes/) for your notes from Nextcloud ([desktop releases](https://github.com/hweihwang/deckloud-notes-releases))
- [Homebrew tap](https://github.com/hweihwang/homebrew-nextcloud-deck) for all three Mac apps

## Source code and support

Deckloud Calendar is closed source; this repository holds releases, checksums and issues. If your CalDAV server or reverse proxy hits an edge case, please [open an issue](https://github.com/hweihwang/deckloud-calendar-releases/issues) or email [support@deckloud.com](mailto:support@deckloud.com).

Deckloud is an independent personal project by Hoang Pham and is not affiliated with Nextcloud GmbH.
