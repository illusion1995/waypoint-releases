# Waypoint downloads

**Waypoint** is a DayZ launcher for Windows, built around clean mod management: your mods,
mod profiles, a server browser that flags fake player counts, one-click joining with
missing-mod downloads, crash logs, and a Zombie theme.

## Download

👉 **[Get the latest version](https://github.com/illusion1995/waypoint-releases/releases/latest)**

Under **Assets** on that page:

- **`Waypoint-win-Setup.exe`**: the installer. Run it, and Waypoint opens when it's done.
  It installs for your Windows user only (no admin rights) and adds Start menu and desktop shortcuts.
- **`Waypoint-win-Portable.zip`**: no install. Unzip it anywhere and run `Waypoint.exe`.

You can ignore the other files; they're for updates.

## Before you start

- Windows 10 or 11 (64-bit), Steam running and signed in, and DayZ installed.
- **Windows may say "Windows protected your PC"** the first time, because the app isn't
  code-signed. Click **More info → Run anyway**.

## Updating

From version 0.7.1, **Waypoint updates itself**. It checks shortly after it starts and every
6 hours, and downloads a new version in the background. When one is ready, the bottom of the
sidebar says so. Click **Restart to update**, or keep going: it installs next time you close
Waypoint. You can check by hand, or turn this off, in Settings → Updates.

On 0.7.0? Download the newest `Waypoint-win-Setup.exe` above and run it once. Your settings,
profiles and favourite servers are kept (they live in `%APPDATA%\Waypoint`).

## Uninstalling

Windows Settings → Apps → Installed apps → Waypoint → Uninstall. To remove your settings too,
delete the `%APPDATA%\Waypoint` folder.

## Is it safe for my game?

Waypoint never changes DayZ's game files or injects anything. It only starts the game with
normal command-line parameters, and DayZ runs with BattlEye as usual. Mods are subscribed,
downloaded and removed through Steam itself.

---

This repository only holds the downloads. The source code is private.
