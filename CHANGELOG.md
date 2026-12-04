# Changelog

All notable changes to Little Frames. Downloads are on the [Releases](https://github.com/juhyeonie/Little-Frames/releases) page.

## 1.1.0 (2026-12-04)

### Added
- **Adjust photo.** Zoom into a photo and drag it to choose exactly what shows in the frame. Open it from a
  Polaroid's right-click menu, or Settings → Widget → Photo.
  - Drag to reposition, scroll or use the slider to zoom (up to 5×), and preview it live on your desktop.
  - **Fill** covers the frame; **Fit** shows the whole photo with paper around it. **Reset** puts it back.
  - **Apply** saves it; **Cancel** (or Esc) leaves the photo as it was.
  - Each photo remembers its own framing, in every Polaroid and every frame style, whenever it comes round
    again, and after restarting or shutting down.
  - Your original image files are never changed.
- The photo thumbnails in Settings → Photos show each photo's framing.

### Changed
- While a photo is being adjusted, its Polaroid holds that photo instead of changing on the timer or on a
  click. Afterwards it waits a full rotation interval before changing.

## 1.0.1 (2026-09-29)

### Fixed
- Frames can always be dragged and repositioned. Before, they sometimes ignored the mouse until you opened
  the app, especially after **Win+D / Show desktop**. Whether a frame takes the mouse is now decided from the
  real cursor position and the frame's exact shape, tilt and resize corner included.
- After Show desktop, frames stay visible on the desktop instead of hiding behind it, and slip back behind your
  apps when your windows return.

## 1.0.0 (2026-09-28)

First release.

- Polaroid widgets that float on your Windows desktop: drag, resize from the corner, as many as you like
- Your own photos: drag & drop, pick individual photos, or choose a folder that's watched for new images
- A new random photo every hour (or 15m / 30m / 3h / daily), or click a frame to change it, with an
  instant-film "developing" transition
- Right-click menu, paper colours, tilt, shadows, washi tape and stickers
- Handwritten clock and date, and little messages under the photo, beside it, or on a sticky note
- "On desktop" or "Always on top" layers
- Remembers every position, size and style, and can start with Windows
