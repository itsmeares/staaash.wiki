# Desktop App

The desktop app keeps folders on your computer in step with folders in your drive. It lives in the tray (the small icons near the clock). When you save a file in a synced folder, it goes to your drive. When a file changes in your drive, it comes to your computer.

## What you need

- A Staaash server that is version 2.0 or newer. An older server does not work with the app.
- Windows, macOS or Linux, on Intel/AMD or ARM.

## Download

Open the [releases page](https://github.com/itsmeares/staaash/releases), pick the newest release, and download the file for your system from **Assets**:

| System | File |
| --- | --- |
| Windows | `.exe` installer (x64 or ARM64) |
| macOS | `.dmg` (one file for both Intel and Apple chips) |
| Linux | `.AppImage`, `.deb` or `.rpm` (x86_64 or ARM64) |

On macOS the app is not signed by Apple. If the first launch is blocked, open **System Settings**, then **Privacy & Security**, and press **Open Anyway**.

## Connect to your drive

1. Open the app.
2. Type your **Server address**, for example `drive.example.com`.
3. Press **Sign in with browser**. Your browser opens. Approve this computer there.
4. Back in the app, pick the folders to sync.

## Pick a sync mode

Each pair of folders has a mode:

- **Two-way.** Changes go both ways.
- **Download only.** Your computer gets what is in the drive. Nothing goes back.
- **Upload only.** Your computer sends files up. Nothing comes down.

You can leave out folders or file names you do not want to sync, under **Files to skip**.

## Settings you may want

- **Start at login.** Opens the app when you sign in to your computer.
- **Keep free on this computer.** Downloads stop when your free space drops below the number you set.
- **Upload limit** and **Download limit.** Slow the app down so it does not use all of your internet.
- **This computer's name.** The name that shows in your list of devices.

## Pause

Use the tray menu to pause syncing for 1 hour, 1 day, 1 week, or until you resume.

## Updates

On Windows and Linux the app updates itself. On macOS it tells you when a new version is ready to download.

## If it will not connect

- Check the address. Use the same one you use in the browser.
- Make sure the server is version 2.0 or newer. Look at the version on the admin **Overview**.
- Read [[Troubleshooting]].

## Devices

Each connected computer shows up as a device on your account. You can sign one out in **Settings** in the web app, or the owner can sign one out from your user page in the admin area.
