# Subtitle Manager
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

Subtitle Manager is now available — may it serve you well.  
Happy watching, and happy subtitling!

Subtitle Manager is an IINA plugin for browsing subtitle cues, adjusting subtitle sync, and copying subtitle lines with timestamps. It provides the same subtitle management UI in both the IINA sidebar and a detachable standalone window.

## Features
- Subtitle track tabs (selected primary/secondary tracks shown first)
- Cue list browser with timestamps and subtitle text
- Sync controls: `-0.5`, `+0.5`, manual delay apply, sync selected, reset, find current sync
- Double-click a cue to seek playback to that subtitle position
- Search that highlights matches and jumps between them (`Enter` / `Shift+Enter`)
- Timestamped copy of the current/selected subtitle line
- Attach external subtitle files from the UI
- Optional auto-hide standalone window in fullscreen (show on pause / hide on play)
- Compact sidebar mode with shortened controls and resizable time column

## Supported Platform
- macOS
- IINA plugin runtime (Subtitle Manager is an IINA plugin, not a standalone app)

## Installation
1. Install the `.iinaplgz` package using IINA's plugin installation flow.
2. Open IINA.
3. Open the plugin UI from the plugin menu:
   - `Show Subtitle Manager Sidebar`
   - `Show Subtitle Manager Window`

## Quick Start
1. Open a video with subtitles in IINA.
2. Open Subtitle Manager (sidebar or window).
3. Select a subtitle track tab.
4. Click a cue to inspect it, or double-click to seek to that cue.
5. Use sync controls to adjust subtitle timing.
6. Press `Cmd+C` (or use the Copy button/menu item) to copy a subtitle line with timestamps.

## Usage Notes

### Copy Behavior
- `Cmd+C` copies the selected cue, or the currently active cue, as a timestamped line.
- If you highlight text inside the cue list, `Cmd+C` copies the selected text instead of forcing "copy current cue".
- Native menu item:
  - `Copy Current Subtitle (Timestamped)` (shortcut is configurable; default is `Cmd+Option+C`)

Copy format:
- `HH:MM:SS.mmm ~ HH:MM:SS.mmm Subtitle text...`

### Search Behavior
- Search does not filter or isolate rows.
- It highlights matches and keeps a focused match near the current playback/selection context.
- Keyboard:
  - `Enter`: next match
  - `Shift+Enter`: previous match
  - `Esc`: clear search

### Sidebar vs Window
- The plugin UI is available in:
  - Sidebar tab (`Subtitles`)
  - Standalone window (`Subtitle Manager`)
- The toolbar includes a context-sensitive button:
  - Sidebar shows `W` (open/detach window)
  - Window shows `SB` (show sidebar)

### Auto-hide Window in Fullscreen (Optional)
When enabled:
- Fullscreen + paused: window can be shown
- Fullscreen + playing: window auto-hides

Manual override:
- While fullscreen + playing, using `Show Subtitle Manager Window` can force-show the window.
- Using the same command again hides it and returns to normal auto-hide behavior.

## Shortcuts
Default plugin shortcuts (configurable in plugin Preferences):
- Show Subtitle Manager Sidebar: `Cmd+Option+S`
- Show Subtitle Manager Window: `Cmd+Option+E`
- Copy Current Subtitle (Timestamped): `Cmd+Option+C`

If you want to use a conflicting shortcut (for example `Cmd+C`) for the plugin menu item, use macOS App Shortcuts:
- System Settings -> Keyboard -> Keyboard Shortcuts -> App Shortcuts
- Add an entry for IINA with the exact menu title:
  - `Copy Current Subtitle (Timestamped)`

## Preferences
IINA -> Preferences -> Plugins -> Subtitle Manager

Available options include:
- Show/hide Subtitle Manager OSD messages
- Auto-hide window in fullscreen
- Configure menu shortcuts (applied after plugin reload or app restart)

## Permissions
Subtitle Manager requests:
- `show-osd`: show action feedback (copy success/failure, sidebar reload, toggle messages)
- `file-system`: read subtitle files and use reliable clipboard copy methods on macOS

## Privacy
- Subtitle Manager does not intentionally send data over the network.
- Subtitle parsing and clipboard actions are handled locally on your machine.

## Known Limitations
- Embedded / bitmap-based subtitle tracks may not expose a full cue list through IINA/mpv.
  - In that case, the plugin shows a message instead of the full list.
  - Current-line copy can still work via mpv subtitle properties.
- Standalone window close behavior (red titlebar X) may be interpreted inconsistently on some IINA/WKWebView builds when auto-hide is enabled.
  - The plugin uses best-effort heuristics (heartbeat + visibility) to improve this.
- Some keyboard shortcuts may conflict with IINA or macOS menu shortcuts.

## Release Notes
- Final release notes: `Subtitle Manager/RELEASE_v1.0.md`
- Detailed behavior history / changelog: `Subtitle Manager/DOCUMENTATION.md`

## License
Copyright (C) 2026 Uzay Teker

This project is licensed under the GNU General Public License, version 3
or (at your option) any later version (`GPL-3.0-or-later`).

See [`LICENSE`](LICENSE).
