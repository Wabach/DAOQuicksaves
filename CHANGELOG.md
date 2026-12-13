# Changelog

## 1.1.1

- Fixed: the plugin no longer keeps asking the game to save while you are in combat, where the game refuses. Timed saves and first-visit zone saves now wait until the game is back in exploration mode, then save once. If the game still refuses a save for another reason, the plugin tries three times, a few seconds apart, then gives up (zone saves) or waits for the next interval (timed saves), instead of looping. The game plays a save sound at each request, which is what made the loop audible.
- F5 in combat is now left to the game, which refuses it with its own message, instead of being taken silently.
- The log says once when a save is waiting, with the game mode (0 = exploration, 1 = combat).

## 1.1.0

- New: optional timed saves, every 5, 10, 15 or 20 minutes of play in the world (off by default), kept in a ring of `Timed <n>` saves (5 by default, up to 50) in slots 331 to 380. Settings: a "DAO Quick Saves: Timed" section in the game's options and the Plugin Settings window, and a `[TimedSaves]` section in `daoquicksave.ini`.
- The plugin's version is written at the top of `daoquicksaves.log`.
- Existing saves, settings and slots are unchanged. The `.ini` of version 1.0 keeps working: the new section is added when the file is next written.

## 1.0.0

- First release: rotating quicksaves (F5, one save and one message, F9 reloads the most recent), first-visit zone saves with the zone's readable name, settings in `daoquicksave.ini` and in the options (with a "Reset DAO Quick Saves" button), compatible with the "Plugin Settings" window (Nexus mod 7114).
