**Draft. Version 0.1.3 is not released.** The newest release is [0.1.2](https://github.com/PipeKnight/the-fast-and-the-furious/releases/tag/v0.1.2).

### Changes since 0.1.2

- **Many more controllers get their right button layout at once,** from the list that the community keeps for over two thousand models and systems, for example 8BitDo pads in D-input mode. One that is not on the list joins when you press a button on it. Before, they did nothing. If the buttons are in the wrong places, F1, Change keys swaps them.
- **A controller that comes back,** after an empty battery or a loose cable, belongs to the same player as before. If player 1's controller is lost, the game pauses by itself; when it is back, press ✕ to go on. F1, Change keys, Gamepad buttons, Controllers lets two players swap.
- **Computers without a usable graphics card:** the game no longer tries to draw with Microsoft's stand-in for a missing card, with which another of my ports crashed at the start. The processor draws the picture instead, and a note says why. That is too slow to play: you need a card with Direct3D 12 or Vulkan, or Metal on a Mac.
- **Folder names on Linux:** the setup also works when the path of the data folder contains an apostrophe, round brackets or `&`.
- **Saving:** the memory card is now copied in small steps before it is written in the background, so that a save holds up the game less.
- **RecompLauncher** starts the game directly, without a window of the port in between. On Windows, no empty console window stays beside the game any more; it can still flash for a moment.

**Coming from an earlier version:** the setup runs once more, which takes as long as the first time. Memory card, keys, settings and quick saves stay.
