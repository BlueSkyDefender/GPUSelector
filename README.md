# GPU Selector

**Multi-GPU Game Launcher for Windows & Linux**

GPU Selector is a game launcher that lets you choose which GPU to use for each game. Built for multi-GPU desktop setups, it provides a single interface for managing games, emulators, and modding tools like ReShade, Depth3D, DXVK, and dgVoodoo2.

From v1.3.6, GPU Selector, its installer and its injectors are signed by Jose Negrete.

## Features

- **Multi-GPU Forcing** - Launch any game on a specific GPU (Intel, NVIDIA, AMD) using multiple force methods
- **Background Programs** - Move browsers, chat apps and launchers to another GPU, so your main GPU stays free for games
- **Game Library** - Automatically detects games from Steam, Epic Games, GOG, EA App, Ubisoft Connect, Xbox, Battle.net, Amazon Games, itch.io, Heroic, Nexon and other launchers
- **Emulator Support** - Manage emulators with ROM scanning and per-emulator configuration
- **ReShade Integration** - Install, configure, and manage ReShade with version selection, add-on support, inject mode, proxy DLL mode, and launcher injection mode
- **Quick Inject** - A small arrow at the top left switches ReShade modes without opening the ReShade card
- **Depth3D** - One click installs SuperDepth3D and the Enhanced Generic Depth add-on, with per-game settings from Overwatch.fxh
- **Auto Depth** - Other depth shaders get the right depth per game, scaled to fit the screen. Your own settings always win
- **Overlay Guard** - Keeps the Discord overlay out of Vulkan and OpenGL games, where it can crash them
- **4 GB Memory and Memory Fix** - Old 32 bit games can use more memory, so ReShade does not run out
- **Mod Managers** - Start a game through Mod Organizer 2, Vortex, Reloaded-II and more, and still add ReShade
- **DXVK / VKD3D-Proton** - Translate DirectX 8-12 to Vulkan for improved performance on modern GPUs
- **dgVoodoo2** - Run legacy DirectX 1-9 and 3dfx Glide games on modern systems
- **WineD3D / Zink** - Additional graphics translation layers for compatibility
- **Translation Layer Updates** - DXVK, VKD3D-Proton, dgVoodoo2, WineD3D and Zink check for new versions by themselves
- **Running Windows** - Make any window Borderless Fullscreen or Borderless at the same size, pin it on top, lock the cursor, and save profiles that apply by themselves
- **Custom Games & Apps** - Add any executable as a custom game or application
- **Multi-Launch** - Launch games with multiple executables simultaneously
- **HDR Per Game** - Turn HDR on for one game only
- **Brightness Controls** - Per-game and desktop brightness with dual-range sliders, IOCTL fallback, and gamma ramp support
- **DPI Fix** - Automatic DPI awareness correction for games and Electron apps at non-100% display scaling
- **Modding Cards** - Cards add mods for a game or a tool, ready to play, like the DOOM card
- **Modding Codex** - Browse a curated database of community-driven game preservation and modding projects
- **Linux/Wine Support** - Runs under Wine with automatic detection, adapted UI, and launcher injection as the default ReShade method
- **Auto-Update Checker** - Checks GitHub for new releases on startup with a Discord-style notification icon
- **Guides** - The book at the bottom left opens the guides for the tab you are on
- **Easter Egg Themes** - Over 45 hidden themes triggered by searching for iconic game titles

## GPU Force Methods

| Method | API Support | Requirements |
|--------|------------|--------------|
| Windows GPU Preference | DX10+ | None |
| Disable Device | All APIs | Admin |
| Vulkan Hide ICD | Vulkan | One admin prompt |

## ReShade Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| Inject Mode | Remote DLL injection at runtime | UWP, protected games, multi-game setups |
| Proxy DLL Mode | Deploy ReShade as a proxy DLL next to the game | Maximum compatibility |
| Launcher Injection | Generate a launcher script to run the injector alongside the game | Windows and Wine/Linux (default on Wine) |
| Vulkan Layer Mode | ReShade as an implicit Vulkan layer | Vulkan-only games |

## Modding Cards

- **Cards on the House** - Cards made by us, like the DOOM card with hundreds of DOOM mods, map packs and games
- **Load from URL or File** - Add a card from a link or from your PC
- Custom mod cards can be created and shared as JSON files

## System Requirements

- **OS:** Windows 10 or later (x64)
- **Runtime:** WebView2 (pre-installed on Windows 10/11)
- **Hardware:** Any multi-GPU desktop system (integrated + dedicated, or multiple dedicated GPUs)
- **Linux:** Runs under Wine 9.0+ with `winetricks vcrun2022` and WebView2 installed in the Wine prefix

## Installation

### Windows
1. Download `GPUSelectorSetup.exe` from the [Releases](https://github.com/BlueSkyDefender/GPUSelector/releases) page
2. Run the installer and follow the prompts
3. Launch GPU Selector from the Start Menu or Desktop shortcut

### Linux (Wine)
1. Download `GPUSelector-Linux.run` from the [Releases](https://github.com/BlueSkyDefender/GPUSelector/releases) page
2. Install dependencies: `winetricks vcrun2022`
3. Run: `sh GPUSelector-Linux.run` and follow the prompts
4. Once installed, launch it from your desktop menu, or run `wine GPUSelector.exe` from the install folder

## Getting Started

1. GPU Selector will automatically scan for installed games on first launch
2. Select a game from the library
3. Choose your preferred GPU from the dropdown
4. Click Launch

Guides: [blueskydefender.github.io/GPUSelector](https://blueskydefender.github.io/GPUSelector/)

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `/` or `F` | Focus search bar |
| `Escape` | Clear search / Close dialogs |
| `1-6` | Switch tabs (GPUs, Games, Emu, Apps, Mods, Settings) |

## Accessibility

- Dyslexia-friendly mode with OpenDyslexic font support
- High DPI scaling with compact mode for 250%+ displays
- Chameleon mode that syncs with your Windows accent color
- Full keyboard navigation

## License

Free Software - Personal Non-Commercial Use Only. See [LICENSE](LICENSE) for full details.

## Credits

- **Launcher Injection Mode** based on [cmd_inject](https://github.com/Stereo-3D/cmd_inject) by tjandra

## Author

**Jose Negrete** (Depth3D)

- GitHub: [BlueSkyDefender](https://github.com/BlueSkyDefender)

---

*GPU Selector v1.3.6*
