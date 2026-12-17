# WAN'ER AUDIO

A personal music listening website inspired by the TANGZU Wan'er SG 2 Black Edition.

## Run locally
Open this folder in VS Code and run: python -m http.server 8000
Then visit http://localhost:8000. No build step or dependencies required.

## Personal library persistence
- Import MP3, FLAC, WAV, M4A, OGG and other browser-supported audio files with Add music.
- Imported audio files are stored in IndexedDB in this browser on this device.
- Imported tracks remain available after refreshes and browser restarts.
- Favourites, recently played tracks, shuffle/repeat preferences and volume are saved in localStorage.
- Files stay on your device and are not uploaded to a server.

## Playback
- Play/pause, previous/next, shuffle, repeat, seek, volume and queue.
- Search, favourites and recently played.
- Browser audio codec support varies. Some formats (including FLAC) depend on the browser and operating system.

## Important
- Clearing this website's browser storage/site data will delete the saved local music library.
- The library is local to this browser profile and device; it does not automatically sync to another device or browser.
- Add only audio files you have the right to use. The website does not bypass streaming services or DRM.

Independent personal fan project; not affiliated with TANGZU or Apple.
