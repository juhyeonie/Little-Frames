# Little Frames

<p align="center">
  <a href="https://juhyeonie.github.io/Little-Frames/"><img src="og-image.png" width="720" alt="Little Frames: your favourite photos, pinned to your desktop as tilted pastel Polaroids"></a>
</p>

Your favourite photos, pinned to your Windows desktop as little Polaroids.

**Website:** [juhyeonie.github.io/Little-Frames](https://juhyeonie.github.io/Little-Frames/)

## Download

Get the latest version from **[Releases](https://github.com/juhyeonie/Little-Frames/releases/latest)**:

- **Little Frames Setup x.y.z.exe**: the installer (recommended). Installs for your account only, no admin prompt.
- **Little Frames x.y.z.exe**: portable version, runs without installing.

Windows 10 and 11 (64-bit). The app isn't code-signed yet, so the first time you run it Windows SmartScreen may say it
"protected your PC". Choose **More info → Run anyway**.

To check a download is genuine, compare its SHA-256 with the one listed next to the file on the release page:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Little.Frames.Setup.1.1.0.exe" -Algorithm SHA256
```

## What's new in 1.1.0

- **Adjust photo:** zoom into a photo and drag it to choose exactly what shows in the frame, with Fill and Fit
  options. Right-click a Polaroid → **Adjust photo…**. Each photo remembers its framing, and your original
  files are never changed.
- The thumbnails in Settings → Photos show each photo's framing.

Already on an earlier version? Install 1.1.0 over it; your photos, frames and settings are kept. Full history: [CHANGELOG](CHANGELOG.md).

## What it does

- Multiple Polaroid widgets that float on your desktop: drag them anywhere, resize from the corner
- Your own photos: drag & drop, pick individual photos, or choose a folder
- A new random photo every hour (or every 15 minutes up to once a day), or click a Polaroid to change it right away
- Zoom and reposition each photo inside its frame (Fill or Fit)
- Paper colours, tilt, shadows, washi tape and stickers, a handwritten clock, and little messages
- Sits on the desktop behind your apps, or stays always on top
- Remembers every position, size and style, and can start with Windows
- Works across multiple monitors; if one is unplugged, its Polaroids move back into view

Your photos never leave your PC.

## Your settings

Everything Little Frames remembers (your photo list, each Polaroid's position and style, and how each photo is framed)
lives in one file: `%APPDATA%\Little Frames\little-frames.json`. To back up your layout, quit Little Frames from the
tray and copy that file somewhere safe; copy it back the same way to restore it. Your photos themselves stay where they are.

## Help and feedback

Found a bug or have an idea? [Open an issue](https://github.com/juhyeonie/Little-Frames/issues). It helps to mention your
Windows version and the Little Frames version (listed under Settings → Apps → Installed apps in Windows,
or in the name of the file you downloaded).

## Uninstalling

Open **Settings → Apps → Installed apps**, find **Little Frames**, and choose **Uninstall**. (For the portable
version, just delete the .exe.)

Your frames and settings are kept, so they come back if you reinstall. To remove them too, delete the
`%APPDATA%\Little Frames` folder. Little Frames never copies or changes your photos, so nothing in your
picture folders is touched either way.

---

Designed and developed by **Justine Pelgone**. This repository only hosts the downloads and the website.
