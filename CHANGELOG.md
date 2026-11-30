# Changelog

## 1.1.0

- New: optional timed saves, every 5, 10, 15 or 20 minutes of play in the world (off by default), kept in a ring of `Timed <n>` saves (5 by default, up to 50) in slots 331 to 380. Settings: a "DAO Quick Saves: Timed" section in the game's options and the Plugin Settings window, and a `[TimedSaves]` section in `daoquicksave.ini`.
- The plugin's version is written at the top of `daoquicksaves.log`.
- Existing saves, settings and slots are unchanged. The `.ini` of version 1.0 keeps working: the new section is added when the file is next written.

## 1.0.0

- First release: rotating quicksaves (F5, one save and one message, F9 reloads the most recent), first-visit zone saves with the zone's readable name, settings in `daoquicksave.ini` and in the options (with a "Reset DAO Quick Saves" button), compatible with the "Plugin Settings" window (Nexus mod 7114).
