# Changelog

## JellyMark UI v3.4.0 — 2026-12-01

- Series Progress, Watch History and Statistics open instantly: they are calculated in the background a few seconds after Jellyfin loads and kept for 20 minutes. They recalculate after 20 minutes, after a library scan on the server, when Jellyfin is reloaded, or with the page's Refresh button. Opening a page during a background run waits for that run instead of starting another.
- Statistics has its own Refresh button.

## JellyMark UI v3.3.0 — 2026-12-01

- JellyPi mode: the same script runs lighter on JellyPi. It turns on when JellyNav is running or the device has an ARM processor, and can be forced with `localStorage.setItem('jellypi:mode', 'on' | 'off')`. Every feature stays; it drops the live glass blur and transitions, refreshes the Watchlist every 2 minutes instead of 30 seconds, and batches page updates.
- The background Watchlist refresh pauses while the browser tab is hidden or a video is playing.

## JellyMark UI v3.2.5 — 2026-12-01

- Bookmark buttons on movies, shows and seasons no longer ask the server about each card; the Watchlist already loaded answers them. Episodes ask once and reuse the answer. On a busy Home page this removes dozens of requests every 30 seconds.
- The Watchlist tab check skips its layout work when the tab bar hasn't changed.

## JellyMark UI v3.2.4 — 2026-12-01

- The Watchlist tab now sits right after SeerrFin's Discover tab when Discover is present, and after Favorites otherwise.

## JellyMark UI v3.2.3 — 2026-10-16

- Keep Watchlist exclusively in the top navigation; remove the duplicate Jellyfin sidebar entry, including any leftover entry from an older build.

## JellyMark v3.2.1 — 2026-09-30

First public JellyMark release, part of the larger JellyPi project.

- Standalone Watchlist based on and adapted from KefinTweaks Watchlist by ranaldsgift, with MIT attribution and license notices included.
- Bookmark controls, movie/show filters, and theme-aware styling.
- Series Progress, season-based Watch History, and viewing statistics.
- Import/export and playlist tools.
- Optional two-way Watchlist sync between paired users on two Jellyfin servers.
- Simple installation instructions, direct downloads, and SHA-256 checksums.

Includes Watchlist UI 3.2.1 and JellyMark Sync 3.0.1. Existing Watchlists, browser settings, and navigation hooks are preserved. This release does not add playback-state sync or TV remote controls.
