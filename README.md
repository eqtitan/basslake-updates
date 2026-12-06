# basslake-updates

Update files for the Bass Lake prototype's in-game updater. This branch (`updates`) holds:

- `latest.json`: the newest build number, the oldest APK build it works with (`min_apk`), and the patch file.
- `patches/build-N.pck`: a Godot resource pack that replaces the game's scripts and shaders.

The game reads `latest.json` from raw.githubusercontent.com when it starts, downloads a newer patch in the background, and loads it the next time it opens. The repository must be public for phones to reach it.

## Beta testers
Download Big Tourney Fishing: https://github.com/eqtitan/basslake-updates/raw/updates/apk/BigTourneyFishing.apk
(The old link, apk/BassLake.apk, gets the same file.)
Install it once. After that, the game updates itself when you open it.
