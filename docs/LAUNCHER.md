# RecompLauncher features

[recomplauncher.json](../recomplauncher.json) claims every feature that RecompLauncher counted on 26 December 2026. Its page for the game then showed three of four, because the published versions do not yet say `"opens": "game"`. "Tested" means what
`tools/check_profile.py` did with the package contents on Linux: it runs the profile's own commands with a real disc image,
without the launcher and without a real screen. The launcher itself has not been tried.

| Feature | Where in the profile | Evidence |
| --- | --- | --- |
| Easy Setup | `inputs`, `start` | The profile lies at the top of the Windows and macOS ZIPs, the AppImage and the tarball; `tools/check_artifacts.py` compares each with the source. The game starts with the profile's command. |
| Settings in the launcher | `settings` | The game started with every choice: display mode, internal resolution, controller layout. That a choice looks right on a screen is untested. |
| Save backups | `saves` | The game names its memory card and writes `keys.ini` exactly where the profile says. A card copied to that place, as a restored backup would be, was read. The card keeps profile, money, car and part after a restart. |
| Straight to Game | `start.opens` | New in 0.1.3-dev. Started with the profile's command on a virtual Linux screen, the AppImage showed one window from the first second to the end, the game's own. The Windows EXE lets go of its console when a launcher starts the finished game: see STATUS.md. Tested under Wine with a made-up game, not with the launcher itself and not on a Mac. |
| Setup step | `prepare` | The profile's command refuses a wrong file, and ends with code 0 when the game is already built. Fresh setups with the same tool, on Linux and under Wine, built the game from the disc without a window and printed rising progress. |
| Checks the player's copy | `inputs.check` | The profile names the serial `SLUS-21449` and the file `ARCHIVE.AR`. The setup refuses a wrong file with a `wrong-input game` line, and a changed boot program with a reason. |
| Mods | - | Not claimed. The game has no mod support. |
