**Happy New Year!** 🎄

This is version 1.0.0 of my independent port of The Fast and the Furious, one of the New Year releases of all my racing ports. Thank you to everyone who played, sent logs and told me what was broken. Many of the fixes in these games started with your reports.

1.0.0 doesn't mean finished. It's a new starting point, and I'll keep improving the games in the new year. Have a great 2027, and drive carefully, at least outside the game!

### Changes since 0.1.2

- **Many more controllers work at once.** The game now knows the button layouts of over two thousand models and systems from the list that the community keeps, for example 8BitDo pads in D-input mode. A controller that is not on the list joins when you press a button on it. Before, both did nothing. If buttons are in the wrong places, F1, Change keys swaps them.
- **A controller that comes back,** after an empty battery or a loose cable, belongs to the same player as before. If player 1's controller is lost, the game pauses by itself; when it is back, press ✕ to go on. F1, Change keys, Gamepad buttons, Controllers lets two players swap.
- **New default keys, made for driving.** W A S D or the arrow keys drive and move through the menus, Space is the handbrake. Before, the brake was on B and the left mouse button. If you never changed your keys, you get the new ones by themselves; if you changed any, all of yours stay, and F1, Change keys, "Put back the default keys" brings the new ones.
- **How to leave the game:** a short note at the start says that F1 opens the menu, where you can quit.
- **Computers without a usable graphics card:** the game no longer tries to draw with Microsoft's stand-in for a missing card, with which another of my ports crashed at the start. The processor draws the picture instead, and a note says why. That is too slow to play: you need a card with Direct3D 12 or Vulkan, or Metal on a Mac.
- **Setup on slow or busy computers:** if the vector programs cannot all be prepared, the setup now finishes and says so. The game compiles the rest while you play and can stutter then. Before, the setup stopped with an error.
- **Folder names on Linux:** the setup also works when the path of the data folder contains an apostrophe, round brackets or `&`.
- **Saving:** the memory card is now copied in small steps before it is written in the background, so that a save should hold up the game less.
- **RecompLauncher** starts the game directly, without a window of the port in between. On Windows, no empty console window stays beside the game any more; it can still flash for a moment.
- **Logs** now say when a second ran too slowly and what the processor was doing. If the game is slow for you, that line helps me.

**Coming from an earlier version:** start the new version with the same ISO. It runs the setup once more, which takes as long as the first time. Memory card, keys, settings and quick saves stay.

### Start here

The port needs your own **USA PS2 disc image of The Fast and the Furious (Eutechnyx, 2006, SLUS-21449)** as an `.iso`. No game files or BIOS are included.

- **Windows x64:** [Download the portable EXE](https://github.com/PipeKnight/the-fast-and-the-furious/releases/download/v1.0.0/FastFurious-Windows-x64.exe), run it and select the ISO. The [Easy Setup ZIP](https://github.com/PipeKnight/the-fast-and-the-furious/releases/download/v1.0.0/FastFurious-Easy-Setup-Windows-x64.zip) contains that same EXE and the RecompLauncher profile.
- **Linux x64:** run the [AppImage](https://github.com/PipeKnight/the-fast-and-the-furious/releases/download/v1.0.0/FastFurious-Linux-x64.AppImage), or extract the [tarball](https://github.com/PipeKnight/the-fast-and-the-furious/releases/download/v1.0.0/FastFurious-Linux-x64.tar.gz) and run `FastFurious/AppRun`.
- **Apple Silicon, macOS 15+:** open the [DMG](https://github.com/PipeKnight/the-fast-and-the-furious/releases/download/v1.0.0/FastFurious-macOS-arm64.dmg) and copy FastFurious to Applications. The [macOS ZIP](https://github.com/PipeKnight/the-fast-and-the-furious/releases/download/v1.0.0/FastFurious-macOS-arm64.zip) holds the same app for RecompLauncher. The app is ad-hoc signed.

Windows downloads its build tools on first use, about 260 MB, and so does Linux if the system lacks them (320 MB, 1.5 GB in the game's data folder). Linux needs Python 3.10+ and curl. macOS needs [build dependencies](https://github.com/PipeKnight/the-fast-and-the-furious/blob/v1.0.0/README.md#download). The programs are not signed with a paid certificate, so Windows and macOS may warn about an unknown publisher.

Setup compiles the game locally and plays the first race unseen, so that less has to be compiled while you play. It took 14 to 33 minutes on four busy processor cores. Keep the ISO available for play.

### Driving

| Key | In a race | In the menus |
| --- | --- | --- |
| W A S D or arrow keys | gas, brake and reverse, steering | move |
| Space | handbrake | |
| Left Shift or N | nitrous | |
| E / Q | gear up / gear down | |
| X | clutch kick | |
| C | look back | back |
| F / M | flash / map | |
| Enter | gas | choose |
| Esc | pause | back |
| F1 | quick menu | quick menu |

E, Q, X, F and M follow the game's own controller page; I have not seen their effect in a test yet. The keys are made for Type 1, the game's own setting. Its User Define page lists neither the D-pad nor the right stick for driving. If you use that, give keys to "Steer left (LS)", "Steer right (LS)", Cross and Square in F1, Change keys. On a controller, ✕ is the gas, □ the brake and R1 nitrous.

The quick menu holds quick saves, picture, resolution, keys and quit. For analog triggers, launch with `--controls racing-triggers`. Wheel input is available with `--controls wheel`; I have not tried it in this game.

When the computer stays too slow for three seconds, the game leaves out pictures instead of running in slow motion. If you would rather see every picture, make a text file named `switches.txt` with the line `PS2_SKIP_PICTURES=0` and put it next to `keys.ini` in the data folder: `%LOCALAPPDATA%\FastFuriousRecomp` on Windows, `~/.local/share/FastFuriousRecomp` on Linux or `~/Library/Application Support/FastFuriousRecomp` on macOS. A lower resolution in the quick menu often helps more.

### What I tested

Test programs did this on a Linux server without a real screen, with an NVIDIA RTX 4000 SFF Ada:

- **The first Career race** from power-on to the saved result: won, $6,000 paid. All 262 pictures I kept and the memory card were identical to 0.1.2. So were 169 seconds of sound, compared before the last small changes to keys, notes and logs.
- **Controllers:** with virtual ones only. A pad with an unknown layout, one with a layout from the list, and one that was pulled out and put back in the middle of the race. The race went on where it had stopped.
- **No graphics card:** the game starts, the note comes and goes.
- **The new keys,** pressed in the game's window by a test program: driving, steering, nitrous, looking back, braking, pausing and going on in the first race, and moving, choosing and going back in the menus. An untouched key file of 0.1.2 got the new keys.

### Known limits

- **I have not played it by hand.** One player reports that 0.1.0 runs well at 2× on a Core i7-12700K with a GeForce GTX 1080 Ti and slows down a little at 3×. Real controllers, sound, films, a real Windows PC with this version and a Mac still need someone to look and listen.
- **AMD and Intel graphics cards, a real SteamOS and a Steam Deck are untested.** If it does not work for you there, please send me the newest file from the `logs` folder.
- I only had a repacked US image to test with, one that starts with a language menu. Its English program differs from the original one in two bytes, the names of a file it opens. The setup accepts both programs, but I have not been able to try the original disc.
- I have not driven races after the first one, and I have not tried multiplayer.
- **Speed:** the race needs 60 pictures a second. On slow cores of an i5-13500 with an RTX 4000 SFF Ada, 0.1.1 reached 73 at 1× and 61 at 2× with two cores, and 100 or more with four. 3× and 4× need a very strong graphics card. I have not measured weak ones. If the game is slow, choose 1× in the quick menu.
- New vector programs can still stutter on first use.
- The film before the race shows a faint grey strip below the picture while there are subtitles. I do not know yet whether the console shows it too.
- The game has no 16:9 option of its own.

If something goes wrong, open an issue with your system, your graphics card and the newest file from the `logs` folder. Please do not post disc data.

[Setup and options](https://github.com/PipeKnight/the-fast-and-the-furious/blob/v1.0.0/README.md) · [What I observed](https://github.com/PipeKnight/the-fast-and-the-furious/blob/v1.0.0/docs/STATUS.md) · [Checks and limitations](https://github.com/PipeKnight/the-fast-and-the-furious/blob/v1.0.0/docs/ACCEPTANCE.md) · [Test by hand](https://github.com/PipeKnight/the-fast-and-the-furious/blob/v1.0.0/docs/HAND-TEST.md)

The icon is the game's official cover art. It belongs to its owners, Universal and Bandai Namco, and is [not covered by the MIT licence](https://github.com/PipeKnight/the-fast-and-the-furious/blob/v1.0.0/packaging/ICON.md).

I use AI coding tools to help implement and test the port.
