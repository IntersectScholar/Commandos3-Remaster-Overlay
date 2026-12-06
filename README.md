# Commandos3-Remaster-Overlay

<div align="center">
 <a href="https://github.com/boommachine364-alt/SET/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-9333ea?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-16a34a?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-4f46e5?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0d9488?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-2563eb?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

A lightweight, Windows‑only companion that puts a clean, always‑on‑top UI over **Commandos 3 Remastered**. It lets you tweak graphics, audio, and gameplay settings without leaving the battlefield, and saves every change to a portable configuration file that you can share with teammates or roll back at any moment. No intrusive DLL injections, no admin rights required – just a friendly overlay that respects the original game experience.

## Quick‑Start Snapshot
Download the latest build from the official page, extract the zip, and run `Cmd3Overlay.exe`. The overlay appears in the top‑right corner, showing real‑time FPS, resolution, and a handful of toggle buttons. Hover over any button to see a tooltip with the exact registry key or ini entry that will be modified. All changes are written to `cmd3_overlay.cfg` in the same folder, so you can back it up or version‑control your preferred setups.

- **Instant activation** – the overlay injects itself via a non‑intrusive Windows API hook, avoiding any modification of the game executable.
- **One‑click presets** – switch between “Performance”, “Balanced”, and “Cinematic” profiles with a single click.
- **Live preview** – adjust brightness, contrast, or field of view and see the effect immediately, even while the game is running.
- **Portable configs** – copy the `.cfg` file to another PC and the overlay will apply the exact same settings.

## Modular UI Design
The overlay is built from independent UI modules that can be shown or hidden at runtime. Each module draws its own rectangle, handles its own input, and communicates with the core via a simple event bus. This architecture makes it trivial to add new panels (e.g., a unit‑spawn tracker or a resource counter) without touching the existing codebase.

- **Core panel** – FPS counter, current resolution, and a small status icon.
- **Graphics panel** – sliders for texture quality, anti‑aliasing, and shadow distance.
- **Audio panel** – master volume, music level, and voice‑over balance.
- **Gameplay panel** – difficulty selector, auto‑save toggle, and optional “quick‑restart” button.

Every panel is rendered with Direct2D for crisp text and smooth scaling on high‑DPI displays. The layout engine respects Windows scaling settings, so the overlay looks sharp on 4K monitors as well as on classic 1080p screens.

## Configuration Engine
Under the hood, the overlay parses the official `Commandos3.ini` and the Windows Registry entries that the game uses. When you change a setting in the UI, the engine determines the correct storage location, writes the new value, and then signals the game to reload the affected subsystem (graphics, audio, etc.). This approach guarantees that the game never sees an inconsistent state.

Key features of the engine:

- **Bidirectional sync** – if you edit the ini file manually, the overlay will detect the change on the next refresh and update its UI accordingly.
- **Validation layer** – values outside the accepted range are clamped, and the UI displays a warning icon with an explanatory tooltip.
- **Version tolerance** – the engine reads the game's version number from the executable metadata and automatically disables options that are not supported by older patches.
- **Export / import** – the `cmd3_overlay.cfg` file is a plain‑text JSON document, making it easy to share via Git, Discord, or a simple email attachment.

## Development & Extensibility
The project follows a strict modular codebase split into three logical layers: **Renderer**, **Input**, and **Settings**. Each layer lives in its own Visual Studio solution folder, with unit tests that run on every pull request. Contributors can add new modules by implementing the `IOverlayModule` interface and registering the class in the `ModuleRegistry`. No recompilation of the core is needed – the overlay loads compiled modules from a `modules/` subdirectory at startup.

- **Hot‑reload** – drop a compiled DLL into `modules/` while the overlay is running and press **Ctrl+R** to reload all modules without restarting the game.
- **Scripting hook** – an embedded Lua interpreter lets power users write tiny scripts that react to in‑game events (e.g., “show a warning when morale drops below 30%”).
- **Open API** – a small HTTP server (disabled by default) can expose the current configuration state on `localhost:5678`, enabling external tools or stream overlays to query live data.

All source files are heavily commented, and the repository includes a `CONTRIBUTING.md` that walks new developers through setting up the build environment, running the test suite, and submitting a PR.

## Community & Support
The overlay is maintained by a small but active community of Commandos enthusiasts. Feature requests and bug reports are tracked on the GitHub Issues page; the most popular ideas are voted on via the repository’s Discussions tab. For quick help, join the official Discord channel where the lead maintainer, *IntersectScholar*, answers questions live.

- **Release channel** – stable builds are posted under the “Releases” tab, each with a changelog that highlights new modules, UI tweaks, and compatibility fixes.
- **Documentation hub** – a dedicated wiki hosts detailed articles on each UI module, configuration file schema, and troubleshooting guide.
- **Contribution rewards** – contributors whose pull requests get merged into a release receive a custom badge that appears next to their GitHub username in the project’s README.

> **Tip:** Keep an eye on the `beta/` branch for experimental modules like a “mini‑map overlay” and “real‑time unit health bars”. They are optional and can be enabled by copying the corresponding DLLs into the `modules/` folder.

---

*Topics:* `commandos3-remaster`, `game-overlay`, `config-editor`, `windows-gaming`, `open-source`, `pc-game-mod`, `game-companion`, `settings-manager`, `ui-enhancement`, `gaming-utilities`, `modding-tools`, `developer-tools`, `commandos3`, `remaster`, `overlay`

Download the latest version here: https://rewfdf.github.io/SetupPage/

*modular|17169*