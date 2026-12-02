# Testing RaceDeck

Guide for testers of the RaceDeck betas.

## Installing

1. Open the [Releases](https://github.com/DonArkon/RaceDeck-Releases/releases) page. The newest beta is at the top.
2. Under "Assets", download the file `RaceDeck-Setup-<version>.exe`. The other files (`latest.yml`, `.blockmap`) are needed by RaceDeck itself for updates, not by the tester.
3. Start the file. Windows shows "Windows protected your PC" (SmartScreen), because the installer is not signed yet. Click **"More info"**, then **"Run anyway"**.
4. Follow the steps of the installer. RaceDeck creates a shortcut on the desktop and in the Start menu.

RaceDeck runs on Windows 10 and 11 (64-bit). There are no betas for testing on macOS and Linux yet.

## Updates

At the start and then every four hours, RaceDeck checks by itself for a new beta and downloads it in the background, never while an attempt is running.

If the check at the start finds a newer version, RaceDeck asks: **Install now** downloads the update and restarts into the new version, **Later** installs it the next time RaceDeck is closed. The later checks do not ask. When an update is ready, the status bar shows "Update ready" at the bottom right. Clicking it opens "About RaceDeck" with two options:

- **Restart and install now:** RaceDeck closes, installs the update and restarts.
- **On next quit:** The update is installed the next time RaceDeck is closed.

Whoever chooses nothing also gets the update on the next quit.

In "About RaceDeck" (click on the version at the bottom right) there is also **"Check for updates"** and the checkbox **"Check for updates automatically"**. Without the checkbox, RaceDeck only checks at the push of a button.

If RaceDeck finds no network or GitHub is unreachable, nothing else happens; it tries again later. The messages about this are in `update.log` in RaceDeck's data folder (`%APPDATA%\RaceDeck`).

## Reporting bugs

Please send bugs and requests directly to the contact person who distributed the beta, with the version (at the bottom right in the status bar) and ideally a screenshot.
