# Deckloud Calendar

Independent native calendar and tasks app for Nextcloud and CalDAV servers. It shows your appointments, Nextcloud Tasks (`VTODO`), and dated Nextcloud Deck cards in one offline-first app that talks directly to your own server.

This repository holds desktop downloads, update files, `SHA256SUMS.txt`, and the public issue tracker.

## Status and downloads

| Platform | Status | Download | Requirements |
| --- | --- | --- | --- |
| Mac (Apple Silicon) | Live (`v0.1.1`) | [macos-arm64-DeckloudCalendar.dmg](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/macos-arm64-DeckloudCalendar.dmg) | macOS 14 or later on Apple Silicon. Signed and notarized. Intel Macs are not supported. |
| Mac (Homebrew) | Live (`v0.1.1`) | `brew install --cask hweihwang/nextcloud-deck/deckloud-calendar` | macOS 14 or later on Apple Silicon |
| Windows | Live (`v0.1.1`) | [win-x64-DeckloudCalendar-Setup.zip](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/win-x64-DeckloudCalendar-Setup.zip) | Windows 11 x64. Extract and run Setup (unsigned; SmartScreen may warn). Portable zip also in Releases. Winget (`Deckloud.Calendar`) is pending review in [microsoft/winget-pkgs#505716](https://github.com/microsoft/winget-pkgs/pull/505716). |
| Linux (Flatpak) | Live (`v0.1.1`) | `flatpak install https://deckloud.com/flatpak/com.deckloud.Calendar.flatpakref` | x86_64 and arm64. Updates via `flatpak update`. |
| Linux x64 / arm64 | Live (`v0.1.1`) | [x64 Setup.tar.gz](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/linux-x64-DeckloudCalendar-Setup.tar.gz) · [arm64 Setup.tar.gz](https://github.com/hweihwang/deckloud-calendar-releases/releases/latest/download/linux-arm64-DeckloudCalendar-Setup.tar.gz) | Tested on Ubuntu 24.04. Needs GTK 3, WebKitGTK 4.1, and an unlocked Secret Service keyring. Plain `.tar.gz` archives also in Releases. |
| iPhone and iPad | `1.0.0` waiting for Apple review | Coming soon | iOS or iPadOS 17.0 or later |
| Android | Closed testing (day 10 of 14) | Coming soon | Google Play |

Deckloud Calendar updates itself on macOS, on Windows when installed with Setup, and on Linux when run from the Linux installer's folder (Flatpak updates with `flatpak update`). Every release includes `SHA256SUMS.txt`.

## What it does

- **Direct sync with your own server:** connects directly to Nextcloud (via browser Login Flow v2, no app password needed) or standard CalDAV servers, with no relay server and no server plugin.
- **Appointments, tasks, and Deck cards together:** Today, list, day, 3-day, week, month, and year views; CalDAV tasks (`VTODO`) with due/start dates, priorities, tags, subtasks, and repeats; dated Nextcloud Deck cards next to your schedule, plus dragging undated Deck cards onto the week on desktop to schedule them.
- **Built for offline and clarity:** edits queue locally when offline, conflicts show both versions so you pick what to keep, and before saving an invited event the app shows who will be notified.
- **Desktop productivity:** collapsible sidebar, quick search (`Cmd+K` / `Ctrl+K`), menu bar and system tray next meeting with 1-click join, and deep links to open cards straight in Deckloud Desktop.

## Tested CalDAV servers

Verified with automated create, edit, and delete tests:
- **Passed:** Nextcloud, Radicale, Baïkal, Stalwart, DAViCal, Xandikos, and Cyrus.
- **Not supported yet:** SOGo (existing items failed to display in tests).
- **Not tested yet:** iCloud, Fastmail, mailbox.org, and Synology Calendar. No Google Calendar sign-in yet.

## Pricing, organizations, and privacy

- **Free with up to 2 accounts** (all calendar views, tasks, dated Deck cards, offline sync, local alerts, `.ics` import/export, backup and restore).
- **Deckloud Pro** (one-time purchase on desktop) adds more accounts, saved views, templates, bulk task edits, task time planning, free-time finding, and calendar sets, and shares across Deckloud, Deckloud Calendar, and Deckloud Notes.
- **Organizations:** reads managed offline organization licenses (from Deckloud Calendar's policy or Deckloud's shared policy file) with zero background billing requests to `api.deckloud.com`.
- **Privacy:** your calendars, events, tasks, attendees, and server URLs travel directly between your computer and your server. Release builds send anonymous setup, usage, and error reports that never include titles, locations, attendees, or server addresses, and can be switched off anytime in **Settings > Privacy** or via MDM.

## Other Deckloud apps

- [Deckloud](https://deckloud.com) for Nextcloud Deck ([desktop releases](https://github.com/hweihwang/nextcloud-deck-desktop-releases))
- [Deckloud Notes](https://deckloud.com/notes/) for Nextcloud Notes ([desktop releases](https://github.com/hweihwang/deckloud-notes-releases))
- [Homebrew tap](https://github.com/hweihwang/homebrew-nextcloud-deck) for installing all three Mac apps

## Source code and support

Deckloud Calendar is closed source; this repository holds releases, checksums, and issues. If your CalDAV server or reverse proxy hits an edge case, please [open an issue](https://github.com/hweihwang/deckloud-calendar-releases/issues) or email [support@deckloud.com](mailto:support@deckloud.com).

Deckloud is an independent personal project by Hoang Pham and is not affiliated with Nextcloud GmbH.
