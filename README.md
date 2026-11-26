# GHUB — Windows Games Hub

GHUB is a Windows desktop game library manager and launcher. It brings installed games from multiple storefronts and local folders into one unified library, enriches them with metadata and artwork, tracks play sessions and streaks, and provides a controller-friendly 10-foot Big Picture interface alongside a native PlayStation 5 DualSense control center.

## Download & Installation

Download the latest Windows installer from the [Latest Release](https://github.com/omarahmad293/ghub/releases/latest) page.

### Requirements

- **OS:** 64-bit Windows 10 or Windows 11.
- **Runtime:** Microsoft Edge WebView2 Runtime (already installed on most Windows systems; the installer can download the WebView2 bootstrapper automatically if needed, which requires an internet connection).

### Installer Options

- **`GHUB_0.1.0_x64-setup.exe`** — NSIS installer *(recommended, installs for the current user)*.
- **`GHUB_0.1.0_x64_en-US.msi`** — Windows Installer (`.msi`) package.

> [!NOTE]
> Because these installers are currently unsigned, Windows SmartScreen may display a warning ("Windows protected your PC") when you first run the setup file. Select **More info → Run anyway** if you choose to proceed.

## Screenshots

Captured from the Windows desktop application. The DualSense screenshot uses the built-in telemetry simulator. Select an image to view it at full size.

| Unified game library | Game details and metadata |
| --- | --- |
| [![GHUB game library with platform filters, cover artwork, and launch controls](screenshots/library.png)](screenshots/library.png) | [![GHUB game details showing artwork, ratings, launch controls, and related games](screenshots/game-details.png)](screenshots/game-details.png) |
| **Big Picture mode** | **DualSense control center (simulator)** |
| [![GHUB full-screen Big Picture library with controller navigation and game launching](screenshots/big-picture.png)](screenshots/big-picture.png) | [![GHUB DualSense simulator diagnostics showing connection and power telemetry with live input visualization](screenshots/dualsense.png)](screenshots/dualsense.png) |

## Key Features

### Unified Game Library

- **Quick onboarding & adding games:** Use **Add Games** to scan supported storefronts, pick custom library folders, or add games manually.
- **Search, filter, and sort:** Search your library, filter by one or more platforms, mark favorites, and sort by title, recently played, or installation size. Card density persists across launches, and returning from game details preserves your search, filters, sort order, scroll position, and focused card.
- **Manual management & match review:** Add games manually, edit launch executables, arguments, and working directories, and review ambiguous executable matches before launching. Overlapping storefront and folder discoveries are deduplicated automatically.
- **Safe cleanup & uninstallation:** Scans clean up library entries for uninstalled or deleted games when their install folder or executable is confirmed missing (while preserving unavailable drives, disabled folders, play history, and wishlist items). You can also run **Uninstall game...** using a Windows-registered uninstaller, detected uninstall executable, or protected folder removal.

### Supported Storefronts & Launchers

| Source | Game discovery |
| --- | --- |
| Steam | Installed-game manifests and Steam library folders. |
| Epic Games Store | Installed-game `.item` manifests. |
| EA App / Origin | Windows registry entries and EA/Origin library folders, including registered custom locations. |
| GOG | Installed-game registry entries. |
| Minecraft | Java Edition data in `%APPDATA%\.minecraft` and registered Bedrock Edition packages. |
| Custom folders | Recursive executable discovery with game-engine heuristics and filtering for installers, crash handlers, and helper programs. |

GHUB also detects and opens installed launcher clients for **Steam, Epic Games, EA App, GOG Galaxy, Ubisoft Connect, Battle.net, Riot, Xbox, and Minecraft**. *(Ubisoft Connect, Battle.net, Riot, and Xbox do not currently have dedicated game scanners; add accessible game folders or manual entries for games from those platforms. GHUB manages local installations and does not replace storefront clients, licenses, or DRM.)*

### Metadata, Artwork & Discovery

- **Rich game metadata:** Automatically fetches covers, hero artwork, descriptions, release dates, developers, publishers, genres, and ratings from IGDB, with Steam Store metadata and artwork available as a fallback.
- **Artwork & match control:** Fix incorrect matches manually, pick alternative covers, or run **Library options → Force refresh all artwork** to update cached covers. All downloaded artwork is cached locally.
- **Discovery & wishlist:** Browse the IGDB catalog, explore game series and **Similar games** (up to 12 recommendations), and save upcoming or unowned titles to your **Want to Play** wishlist.

### Playtime Tracking, Gaming Streak & Gaming Calendar

- **Session & playtime tracking:** Launches games via storefront protocols or executables and tracks active sessions, total playtime, and last-played timestamps (including supported launcher/child-process workflows). Configure GHUB to stay open, minimize, or hide to the tray during gameplay and restore automatically on exit.
- **Gaming streak:** Tracks current and best consecutive-day streaks, total days played, and the past 7 days of activity right in **All games**.
- **Gaming calendar:** Browse any month and inspect each day's sessions—including game title, storefront, start/end times, status, and duration—with overnight sessions split cleanly at local midnight. Unfinished sessions from unexpected closures are marked **Interrupted** at their last saved heartbeat rather than fabricating playtime.

### 10-Foot Big Picture Mode

- **Built for TV and couch setups:** Full-screen interface featuring **Home**, **All games**, **Favorites**, and **Want to Play**, plus shelves for recently played titles and favorites.
- **Controller & keyboard navigation:** Supports native DualSense input and standard gamepads alongside keyboard controls (`Q`/`E` or `L1`/`R1` to switch views, `/` or `L3` to search, `[`/`]` or `L2`/`R2` to sort, `Tab` or `Options` for the Quick menu, Arrow keys to navigate, `Enter` to confirm, `Escape` to go back).
- **Quick entry:** Open Big Picture from the desktop UI, by pressing the DualSense PS button, or by launching GHUB with `--big-picture`.

### Native DualSense Control Center

- **USB & Bluetooth HID support:** Inspect live battery status, connection type, sticks, buttons, triggers, motion sensors, and touchpad telemetry directly on Windows.
- **Lighting, rumble & triggers:** Customize RGB lightbar colors (including per-game lightbar sync), player indicator LEDs, rumble testing, and adaptive-trigger presets. Optionally pause GHUB DualSense effects and reduce polling while a game is running.
- **Built-in simulator:** Explore the DualSense interface even without a physical controller connected. *(A DualSense controller is completely optional.)*

### System & Storage Tools

- View CPU, memory, GPU, storage, and network details with available usage telemetry, plus drive capacities and game installation sizes.
- Configure Windows autostart, startup rescans, DualSense passthrough, and per-folder scanning in **Settings**, and inspect diagnostics, application logs, and crash reports.

## First-Run Setup

1. On first launch, choose **Add folder** to include any custom game directories, then select **Scan & continue** (or **Skip** to scan only supported storefronts).
2. Add, toggle, or remove custom folders anytime under **Settings → Library folders**.
3. Use **Tools → Review matches** if any discovered games have ambiguous executables.
4. *(Optional)* Connect a PS5 DualSense controller over USB or Bluetooth for controller telemetry, lighting, and adaptive trigger features.

## Local Data

GHUB stores its local database, artwork cache, and logs under `%APPDATA%\com.ghub.app`:

| Data | Location |
| --- | --- |
| Library, gaming-session history, settings, and cached metadata | `%APPDATA%\com.ghub.app\ghub.db` |
| Downloaded artwork | `%APPDATA%\com.ghub.app\media\` |
| Application log | `%APPDATA%\com.ghub.app\logs\ghub.log` |
| Crash reports | `%APPDATA%\com.ghub.app\logs\crash.log` |

## Credits & Attribution

- The DualShock 4 layout illustration used in the controller view is based on work by [Tokyoship](https://commons.wikimedia.org/wiki/File:Dualshock_4_Layout.svg) on Wikimedia Commons, licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
- Game metadata and artwork are powered by [IGDB](https://www.igdb.com/) and the Steam Store.
