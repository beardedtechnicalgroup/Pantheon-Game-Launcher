# Pantheon Game Launcher — Complete Feature List

**Version 1.0.1** · **Bearded Technical Group (EST. 2026)**

Every feature listed below is implemented directly in the Pantheon Game Launcher Electron/TypeScript/React codebase.

---

## 1. Multi-Storefront Auto-Discovery & Library Deduplication
- **7-Storefront Parallel Library Scanner (`src/main/scanner.ts`):** Scans all supported storefronts simultaneously via `Promise.all` and sorts the unified catalog alphabetically:
  - **Steam:** Parses `libraryfolders.vdf` across all configured Steam drives and reads `appmanifest_*.acf` entries (automatically excluding Steamworks Common Redistributables `228980` and SteamVR `250820`), extracts local cover art from `appcache/librarycache`, resolves direct game executables or falls back to `steam://run/<appId>`, and populates `steam://uninstall/<appId>`, Steam Store, and Steam Community Discussions links.
  - **Epic Games:** Reads `C:\ProgramData\Epic\EpicGamesLauncher\Data\Manifests\*.item` (filtering out incomplete installs, non-application entries, DLC add-ons via `MainGameAppName`, and Unreal Engine/plugin categories), plus multi-drive folder-scan fallback (`C:\`, `D:\`, `E:\`) with human-readable title normalization, direct `.exe` resolution, and `com.epicgames.launcher://` launch/uninstall URIs.
  - **GOG Galaxy:** Queries Windows Registry (`HKLM\SOFTWARE\WOW6432Node\GOG.com\Games` & `HKLM\SOFTWARE\GOG.com\Games`), reads `exe`, `launchParam`, local Launch/Play `.lnk` shortcuts, and local `.ico`/`.png` artwork.
  - **Ubisoft Connect:** Queries `HKLM\SOFTWARE\WOW6432Node\Ubisoft\Launcher\Installs` and `HKCU\Software\Ubisoft\Launcher\Installs`, detects direct executables or falls back to `uplay://launch/<id>/0` and `uplay://uninstall/<id>`.
  - **Battle.net:** Queries 32-bit and 64-bit Windows Uninstall registry trees for Blizzard Entertainment / Battle.net titles, applies specialized executable resolvers (World of Warcraft `_retail_`/`_classic_`/`_classic_era_`, Diablo III `-launch`, Diablo IV, and generic `-launch` detection), and resolves bundled Blizzard artwork.
  - **Legacy Games:** Scans `Legacy Games` directories across `C:\`, `D:\`, and `E:\` (skipping launcher directories).
  - **Xbox / PC Game Pass:** Scans `C:\XboxGames`, `D:\XboxGames`, and `E:\XboxGames` (prioritizing `Content\` subdirectories).
- **Heuristic Direct-Executable Finder (`findGameExe`):** Recursively inspects up to 3 directory levels while filtering out crash reporters, redistributables, uninstallers, anti-cheat stubs (`EasyAntiCheat`, `BattlEye`), web engines, helpers, and updaters; ranks title-matching binaries highest and falls back to root `*Launcher.exe` only when no direct game binary exists.
- **Intelligent Cross-Source Deduplication (`deduplicateGames`):** Eliminates duplicate entries by `(platform, appId)` and normalized launch target (`exe` + arguments or store URI) while merging missing cover art, store URLs, forum URLs, and uninstall URIs—while deliberately preserving distinct emulator ROM entries that share one emulator binary with different CLI flags.
- **One-Click Drive Rescan (`↻`)** in the vault toolbar to refresh newly installed or removed titles at any time.

---

## 2. Cover Art Resolution & Adaptive Card Rendering
- **Privileged Local Artwork Protocol (`pantheon-art://local?path=...`):** Securely streams local images from disk with strict extension allowlisting (`.jpg`, `.jpeg`, `.png`, `.webp`, `.ico`).
- **Bundled Resource Cover Matcher:** Ships 30+ high-resolution cover art assets in `resources/` with fuzzy title matching (`EXPLICIT_ART_MAP`) for Blizzard and major PC titles.
- **Local Steam Library Cache Reader:** Scans Steam's `appcache/librarycache` prioritizing portrait `600×900` capsules before headers, heroes, logos, and icons.
- **Multi-Source Online Poster Resolver with Persistent Cache (`poster_cache.json`):**
  - Cleans edition suffixes, trademark symbols, and emojis before matching.
  - Queries **Steam `IStoreBrowseService/GetItems/v1`** (resolving hashed Steam CDN capsule/header paths), **Steam legacy Fastly/Cloudflare CDNs**, **Steam `appdetails` & `storesearch`**, **GOG Catalog API**, and **Wikipedia REST summaries**, verifying candidate URLs via HTTP `HEAD` checks before caching.
- **Adaptive Portrait & Landscape Cards (`GameCard` & `ModalPoster`):** Automatically detects landscape artwork (`naturalWidth > naturalHeight * 1.15`) and frames it cleanly over a blurred backdrop; renders local icon art in a HUD frame or displays a styled Pantheon emblem fallback when offline.
- **Color-Coded Platform Badges** distinguishing Steam, Epic Games, GOG, Battle.net, Ubisoft, Legacy Games, Xbox, and custom categories on every card.

---

## 3. Direct Game Launching, Live Process Tracking & Telemetry
- **Robust Launch Engine (`pantheon:open-external`):**
  - Parses quoted and unquoted executable paths with full command-line arguments (`parseLaunchTarget`) and spawns binaries detached with `cwd` set to the executable's directory (with automatic `shell.openPath` fallback on spawn error).
  - Supports Windows `.lnk` shortcuts via `shell.openPath`.
  - Validates external URIs against a strict protocol allowlist (`https:`, `http:`, `steam:`, `com.epicgames.launcher:`, `goggalaxy:`, `uplay:`, `battlenet:`).
- **Quick Launch & Detail Launch:** Launch immediately from the hover **`▶ INITIALIZE`** button on any card or via **`▶ INITIALIZE REALM / PLAY`** inside the Game Detail Modal.
- **Live Active Process Detection:** Tracks directly spawned game child processes in real time, displaying a pulsing green **`RUNNING`** badge on game cards and **`ACTIVE PROCESS // RUNNING`** inside the Game Detail Modal.
- **Persistent Playtime & Launch Telemetry (`game_stats.json`):**
  - Automatically increments **Launch Count** and records **Last Played** timestamp on every launch.
  - Accumulates elapsed session **Playtime** automatically when a spawned game process exits, formatted cleanly (`s`, `m`, `h m`) and pushed live to the UI.
- **Favorites System:** Star/unstar (`★` / `☆`) any game from the top-right corner of its card or from the Game Detail Modal, persisted in `game_stats.json`.
- **Storefront & Uninstall Actions:** Direct buttons for **Store Database**, **Intel / Forums** (Steam discussions), **Purge / Uninstall Realm** (for store titles with uninstall URIs), and **Purge from Pantheon Vault** (for custom games).

---

## 4. Standalone Realms & Per-Game Overrides
- **Link Standalone Realms (`AddRealmModal` / `+ ADD REALM`):**
  - Browse for any `.exe` or `.lnk` file (auto-fills title from filename and triggers automatic online cover-art lookup).
  - Choose from preset categories (**Standalone (.exe)**, **GOG**, **Battle.net**, **Ubisoft Connect**, **Xbox / PC Game Pass**, **Emulator**), reuse previously created custom categories, or define a new **Custom Category** (up to 32 characters).
  - Assign cover art via auto-resolved URL, manual image URL, or local file picker (`.jpg`, `.jpeg`, `.png`, `.webp`).
  - Persists custom titles in `custom_games.json`.
- **Per-Game Target & Metadata Overrides (`GameDetailModal` → `✎ EDIT TARGET`):**
  - Override **Title**, **Launch Target (`.EXE` / CLI arguments)** with Browse picker, and **Cover Art** (URL or local image picker) for *any* scanned or custom game.
  - Saves non-destructively to `game_overrides.json` with a one-click **Reset** button to restore auto-detected defaults.

---

## 5. Search, Filtering, Sorting & Secret Stealth Mode
- **Real-Time Search** filtering installed realms instantaneously by title.
- **Dynamic Sector / Platform Filter Bar** showing `ALL` plus every detected storefront and user-created custom category, alongside live header telemetry counters (**TOTAL REALMS** and active **SECTOR**).
- **4 Persistent Sort Modes** (`localStorage`): **A–Z**, **Favorites**, **Recent** (most recently played first), and **Platform**.
- **Stealth Mode (Secure Hidden Vault):**
  - Hide any game from the main grid via **`🔒 SECURE / HIDE`** or restore it via **`🔓 RESTORE TO VAULT`** (`hidden_games.json`).
  - **Secret 5-Click Unlock:** Clicking the header version badge (`v1.0.1`) 5 times within a 2-second window toggles Stealth Mode, illuminating the badge in pulsing crimson (`v1.0.1 [SECURE]`) and revealing hidden games until locked again.

---

## 6. Integrated Comms / Discord Nexus
- **Built-In `✦ COMMS / DISCORD` Tab:** Embeds `https://discord.com/app` in an isolated persistent Chromium partition (`persist:discord`) so login sessions persist across restarts.
- **Keep-Alive Background Architecture:** Keeps the Discord `<webview>` mounted when switching back to the **Realms Vault** so voice channels and notifications stay active uninterrupted.
- **Pre-Configured Media & Screen-Share Permissions:** Sets a modern desktop Chrome user-agent and automatically permits microphone/audio capture, notifications, fullscreen, and `desktopCapturer` display capture with system audio loopback.

---

## 7. Cyber-HUD Themes, Tactical SFX & Desktop Integration
- **5 Live-Switchable Cyber-HUD Themes** (persisted in `localStorage`):
  - **Cyan Nexus**
  - **Void Violet**
  - **Overdrive Crimson**
  - **Bio Emerald**
  - **Solar Amber**
- **Built-In WebAudio Tactical Sound Engine (`SoundEngine.ts`):** Synthesizes low-latency hover chirps, triangle click tones, sine warp sweeps, and sawtooth launch sweeps with a persistent header mute toggle (`🔊` / `🔇`).
- **System Tray & Configurable Close Button Behavior (`CloseActionModal`):**
  - Supports **Ask Every Time**, **Minimize to System Tray**, and **Exit Program** (`app_settings.json`).
  - Interactive close prompt with **"Remember my choice going forward"** checkbox, header preference button (`TRAY` / `EXIT` / `ASK`) with **Minimize to Tray Now**, and full System Tray context menu (**Open Pantheon**, **Check for Updates / Restart to Update**, **On Close** radio submenu, **Quit Pantheon**).
- **Single-Instance Application Lock** automatically restoring and focusing the running Pantheon window if launched a second time.
- **Global `Escape` Key Dismissal** closing any open modal cleanly, paired with animated status/error toast notifications.

---

## 8. Licensing, Obfuscation, Installer & Auto-Updates
- **BTG Ed25519 Offline Licensing (`btg-Pantheon`):**
  - Activates and deactivates against `https://license.beardedtechnicalgroup.ca/api/activate` and `/api/deactivate`.
  - Computes a deterministic 64-char SHA-256 HWID from WMI (`Win32_ComputerSystemProduct`, `Win32_BaseBoard`, `Win32_Processor`), Windows Registry (`MachineGuid`, `HardwareConfig\LastConfig`, `BIOS\BaseBoardProduct`, `CentralProcessor\0`), and CPU info.
  - Verifies raw UTF-8 `lease_json` Ed25519 signatures using a 4-part split embedded public key and XOR-encoded SPKI DER prefix, storing the 30-day offline lease at `%APPDATA%\BeardedTechnicalGroup\btg-Pantheon\license.dat`.
  - Runtime HMAC-SHA256 `sessionSeal` and live on-disk `license.dat` SHA-256 tamper verification gating window launch, library scans, game launches, stats recording, and JSON file writes.
  - Silent online lease refresh at startup with immediate remote revocation handling (deletes local lease, destroys tray, closes vault, and opens Activation Screen).
  - In-app **⚙ LICENSE** modal (`LicenseSettingsModal`) showing verification badge, masked key, copyable HWID, offline grace expiration, manual 30-day lease refresh, and confirmed **Deactivate This PC**.
- **IIS Generic Auto-Updater (`electron-updater`):**
  - Polls `https://beardedtechnicalgroup.ca/downloads/Pantheon/latest.yml` 8 seconds after launch and every 4 hours in packaged installs (`autoDownload` + `autoInstallOnAppQuit`, SHA-512 verification + `.blockmap` delta support).
  - Manual **Check for Updates** from the System Tray menu, live bottom-left download progress banner, and one-click **Restart & Update** installation.
- **Protected Release Packaging:** Release build pipeline (`npm run build:locked`) applies `javascript-obfuscator` (RC4 string array, control-flow flattening, dead-code injection) to main, preload, and renderer bundles before generating the single-file x64 NSIS installer (`BTG-Pantheon-Setup-v1.0.1.exe`) and atomic IIS deployment (`npm run deploy:update`).
