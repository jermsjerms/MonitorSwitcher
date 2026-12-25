# Changelog

All notable changes to this project are documented here. Versions match the GitHub releases.

## [1.3.1]
- Fixed: layout restore after a PC restart - monitors are now found by their unique ID instead of Windows' startup numbering, which made restoring more reliable.
- Fixed: the startup restore prompt now offers clear choices (restore / forget the saved layout), ending restore loops.

## [1.3.0]
- Custom restore hotkey: click Change... next to Restore hotkey and pick your keys; the choice is saved to config.json. Conflicting shortcuts are detected and reported.
- More reliable "Turn on" for monitors and TVs: the app remembers the layout from just before a monitor was disabled and uses it to bring it back.

## [1.2.0]
- Turn individual monitors off and on: right-click any monitor in the list, or use the Turn selected monitor off / on buttons. Turned-off monitors stay listed, greyed out.

## [1.1.0]
- Monitors now show their brand and model (e.g. Dell U2723QE).
- New app and system tray icon; the window sizes itself so every column is visible.
- More reliable restore, including edge cases.

## [1.0.0]
- First public build: pick a monitor and switch primary, optional default monitor for automatic switching, optional "turn off other monitors while active", Ctrl+Alt+M restore hotkey, and automatic layout restore when the app closes.
