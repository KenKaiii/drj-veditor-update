# Veditor

Long-form video editor for YouTube creators — local transcription, cleanup passes, B-roll, captions, and one-click export.

## Download

**[⬇ Download Veditor for Windows](https://github.com/KenKaiii/drj-veditor-update/releases/latest)**

Grab the `Veditor-Setup-*.exe` file from the latest release.

Requires Windows 10 or 11 (64-bit).

## Installing

1. Run the downloaded `Veditor-Setup-*.exe`.
2. Windows will show **"Windows protected your PC"**. This appears because the installer is not yet
   code-signed — it is not a virus warning.
   Click **More info** → **Run anyway**.
3. Choose an install location and finish the installer.
4. Launch **Veditor** from the Start menu.

On first launch Veditor downloads its speech-recognition model (about 1 GB). This happens once.

## Updating

Veditor updates itself. It checks this repository on startup, downloads new versions in the
background, and applies them on the next restart. No action needed.

## What's in this repository

Only the published installers and the `latest.yml` update feed. The application source lives in a
private repository; this one exists so the app can check for updates without requiring a login.
