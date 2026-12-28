**Draft. Version 1.0.1 is not released.** The newest release is [1.0.0](https://github.com/PipeKnight/the-fast-and-the-furious/releases/tag/v1.0.0).

### Changes since 1.0.0

- **The first picture comes sooner when the graphics driver has nothing stored yet,** as at the first start or after a driver update. Before, the window stayed black until the graphics programs of all four resolutions were built. Now the game waits only for the resolution you chose and prepares the others while it is already running.
- **No silent black window:** if preparing the graphics card takes a moment, the window says so. The same goes for a change of resolution in the quick menu that is not prepared yet.
- **Windows keeps the finished graphics programs.** With Direct3D 12 they were compiled again at every start. Now they are kept after the first time and read from the disk.

**Coming from an earlier version:** the setup runs once more, which takes as long as the first time. Memory card, keys, settings and quick saves stay.
