# Pantheon Game Launcher

![Version](https://img.shields.io/badge/version-1.0.1-06b6d4?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?style=flat-square&logo=windows)
![Runtime](https://img.shields.io/badge/Electron%2044-TypeScript%205.9-47848F?style=flat-square&logo=electron)
![Frontend](https://img.shields.io/badge/React%2019-Tailwind%20CSS-61DAFB?style=flat-square&logo=react)
![Publisher](https://img.shields.io/badge/Bearded%20Technical%20Group-EST.%202026-0f172a?style=flat-square)

**One cyber-HUD vault for every PC storefront—direct game launching, playtime telemetry, custom realms, stealth mode, and integrated Discord comms.**

Pantheon unifies installed games across **Steam, Epic Games, GOG Galaxy, Ubisoft Connect, Battle.net, Legacy Games, Xbox / PC Game Pass**, and standalone `.exe`/`.lnk` titles into a single fast Windows launcher. It launches games directly without juggling seven storefront clients, tracks launches and session playtime, resolves crisp cover art locally and online, hides private titles behind a secret Stealth Vault, and embeds persistent Discord voice/chat right beside your library.

> Looking for the complete feature inventory? See **[FEATURES.md](FEATURES.md)** for a full itemized breakdown of every implemented capability.

---

## Screenshot Showcase

### Unified Realms Vault (Cyan Nexus) & Storefront Sector Filtering
Auto-discovers libraries across 7 PC storefronts in parallel, deduplicates entries cleanly, resolves portrait/landscape cover art automatically, and filters by platform or custom category in one click.

| Realms Vault — Cyan Nexus Theme | Platform Sector Filter (Steam) |
| :---: | :---: |
| ![Pantheon Realms Vault — Cyan Nexus](screenshots/01-vault-cyan-nexus.png) | ![Pantheon Platform Sector Filter — Steam](screenshots/10-platform-filter-steam.png) |

### Game Details, Playtime Telemetry & Target Overrides
Inspect live process status, launch counts, accumulated playtime, and executable paths—or click **Edit Target** to override any title, executable/CLI arguments, or cover artwork (URL or local file) with one-click reset.

| Game Detail Modal & Telemetry | Edit Target & Custom Cover Art Mode |
| :---: | :---: |
| ![Pantheon Game Detail Modal](screenshots/02-game-detail-modal.png) | ![Pantheon Game Detail Edit Mode](screenshots/03-game-detail-edit-mode.png) |

### Link Standalone Realms & Integrated Discord Comms
Add indie `.exe` builds, mods, shortcuts, or emulators into preset or custom categories with automatic poster resolution, and switch instantaneously to the built-in **Comms / Discord** tab with persistent login and voice/screen-share permissions.

| Link Standalone Realm (`.EXE` / `.LNK`) | Integrated Comms / Discord Nexus |
| :---: | :---: |
| ![Pantheon Add Realm Modal](screenshots/04-add-realm-modal.png) | ![Pantheon Comms / Discord Nexus](screenshots/11-comms-discord-nexus.png) |

### Five Cyber-HUD Themes & Secret Stealth Mode
Switch live across **5 Cyber-HUD themes** (*Cyan Nexus*, *Void Violet*, *Overdrive Crimson*, *Bio Emerald*, *Solar Amber*) and protect private titles with **Secure / Hide**—unlocked only via a secret 5-click trigger on the header version badge (`v1.0.1 [SECURE]`).

| Void Violet | Overdrive Crimson |
| :---: | :---: |
| ![Pantheon Theme — Void Violet](screenshots/05-theme-void-violet.png) | ![Pantheon Theme — Overdrive Crimson](screenshots/06-theme-overdrive-crimson.png) |

| Bio Emerald | Solar Amber |
| :---: | :---: |
| ![Pantheon Theme — Bio Emerald](screenshots/07-theme-bio-emerald.png) | ![Pantheon Theme — Solar Amber](screenshots/08-theme-solar-amber.png) |

![Pantheon Stealth Mode Unlocked](screenshots/09-stealth-mode-unlocked.png)

---

## Key Capabilities

- **7-Storefront Parallel Auto-Discovery:** Simultaneously scans **Steam** (`libraryfolders.vdf` + `appmanifest_*.acf`), **Epic Games** (manifests with DLC/engine filtering + multi-drive fallback), **GOG Galaxy** (Registry + `.lnk`/icons), **Ubisoft Connect** (Registry), **Battle.net** (Uninstall registry + Blizzard exe resolvers), **Legacy Games**, and **Xbox / PC Game Pass** (`XboxGames`), then deduplicates overlapping installs while merging missing metadata.
- **Direct Executable Launching & Playtime Telemetry:** Resolves primary game binaries via a heuristic executable finder (skipping crash handlers, anti-cheat stubs, redistributables, and uninstallers), spawns games detached with proper working directories and parsed CLI arguments, displays a live **RUNNING** badge while active, and records **Launch Count**, **Last Played**, **Favorites**, and elapsed **Playtime**.
- **Multi-Source Cover Art Pipeline:** Serves local artwork securely via a custom privileged `pantheon-art://` protocol, matches 30+ bundled Blizzard/PC covers, reads Steam's local `librarycache`, and falls back online through **Steam `IStoreBrowseService` → Steam CDN → Steam `appdetails`/`storesearch` → GOG Catalog → Wikipedia REST** with persistent caching (`poster_cache.json`).
- **Standalone Realms & Per-Game Overrides:** Add any `.exe` or `.lnk` under preset or custom categories (up to 32 chars) via **+ Add Realm**, and override title, target path/arguments, or artwork on any game with instant **Reset to Default**.
- **Stealth Mode (Hidden Vault):** Mark any game **Secure / Hide** to remove it from the grid; click the version badge 5 times within 2 seconds to toggle `[SECURE]` visibility.
- **Integrated Comms / Discord Nexus:** Persistent `<webview>` (`persist:discord`) kept alive in the background so Discord voice/chat stays connected while browsing your vault, pre-configured with microphone, notification, fullscreen, and screen-capture loopback permissions.
- **5 Cyber-HUD Themes & WebAudio Tactical SFX:** Instant theme switcher with synthesized WebAudio hover/click/warp/launch feedback and header mute toggle.
- **System Tray & Configurable Close Behavior:** Single-instance lock plus configurable close action (*Ask Every Time*, *Minimize to Tray*, *Exit Program*) accessible from the header, close prompt, and tray context menu.

---

## Architecture & Tech Stack

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Main Process** | Electron 44, Node.js, TypeScript (`src/main/`) | Parallel 7-storefront scanner (`scanner.ts`), detached process launcher & playtime tracker, `pantheon-art://` local image protocol, persistent JSON storage (`userData`), System Tray, Ed25519 licensing engine (`licensing.ts`), and `electron-updater` manager (`updater.ts`). |
| **Preload Bridge** | Electron `contextBridge` (`src/preload/index.ts`) | Typed `window.pantheon` IPC bridge exposing vault actions, dialogs, stats, licensing, tray/close settings, and real-time push events. |
| **Renderer UI** | React 19, TypeScript 5.9, Tailwind CSS 3.4, Vite 8 (`src/renderer/`) | Realms Vault grid, adaptive portrait/landscape `GameCard`, `GameDetailModal`, `AddRealmModal`, `CloseActionModal`, `LicenseSettingsModal`, `ActivationScreen`, 5 Cyber-HUD themes, WebAudio `SoundEngine`, and embedded Discord `<webview>`. |
| **Build & Packaging** | `electron-vite` 6, `javascript-obfuscator`, `electron-builder` 26 | TypeScript compilation, release JS obfuscation (`scripts/obfuscate.mjs`), extra cover-art bundling (`resources/`), NSIS x64 single-file installer, `.blockmap` delta maps, and IIS `latest.yml` publishing. |

---

## Installation (Single-File Installer)

Pantheon Game Launcher ships as a single **Windows x64 NSIS installer**:

- **Installer:** `BTG-Pantheon-Setup-v1.0.1.exe`
- **Install Features:** Interactive directory selection, Desktop & Start Menu shortcuts, bundled cover-art resources, and preservation of user data (`custom_games.json`, `game_stats.json`, `game_overrides.json`, `hidden_games.json`, `poster_cache.json`) across upgrades and uninstalls.

### System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 (64-bit / x64) | Windows 10 or Windows 11 (64-bit / x64) |
| **CPU** | Dual-core x64 | Quad-core x64 |
| **RAM** | 4 GB | 8 GB+ (especially with embedded Discord active) |
| **Storage** | 250 MB free disk space | 250 MB+ SSD space |
| **Network** | Required for initial activation & online cover lookup | Broadband for Discord Comms, cover art resolution, license refresh & auto-updates |

---

## Licensing & Auto-Updates

### BTG Ed25519 Offline-Capable Licensing
- **Product ID:** `btg-Pantheon`
- **Activation & Deactivation Endpoints:** `https://license.beardedtechnicalgroup.ca/api/activate` and `/api/deactivate`
- **Hardware Binding:** Computes a deterministic 64-character SHA-256 Hardware ID (HWID) combining WMI (`Win32_ComputerSystemProduct.UUID`, `Win32_BaseBoard.SerialNumber`, `Win32_Processor.ProcessorId`), Windows Registry (`MachineGuid`, `HardwareConfig\LastConfig`, `BIOS\BaseBoardProduct`, `CentralProcessor\0`), and CPU topology.
- **Cryptographic Verification:** Verifies signed 30-day leases locally with a 4-part split embedded Ed25519 public key and XOR-encoded SPKI DER prefix against raw UTF-8 `lease_json` bytes. Enforces in-memory HMAC-SHA256 `sessionSeal` and live on-disk `license.dat` tamper detection before window launch, vault scans, game launches, and data writes.
- **Offline Operation:** Persists the signed lease at `%APPDATA%\BeardedTechnicalGroup\btg-Pantheon\license.dat` for **30 days offline**, silently refreshing online at startup and immediately locking to the Activation window if revoked (HTTP 403).
- **Seat Management:** Open **⚙ LICENSE** in the top header to view masked license key, HWID, offline grace countdown, manually refresh the 30-day lease, or **Deactivate This PC** to release the machine slot.

### Automatic IIS Release Updates
- **Update Feed:** `https://beardedtechnicalgroup.ca/downloads/Pantheon/latest.yml` (`electron-updater` generic provider)
- **Verification & Delta Downloads:** Validates installer **SHA-512** checksums against `latest.yml` and leverages `.blockmap` files for efficient updates.
- **Update Cadence:** Checks automatically 8 seconds after startup and every 4 hours in packaged installs (`autoDownload` + `autoInstallOnAppQuit`), plus manual **Check for Updates** from the System Tray menu. Displays a bottom-left download progress and **Restart & Update** banner when ready.

---

## Building from Source & Deployment

### Prerequisites
- [Node.js](https://nodejs.org/) 20+ & npm
- Windows 10/11 x64

### Development & Testing

```powershell
# Install dependencies
npm install

# Run scanner, launch-target parser & deduplication unit tests
npm test

# Type-check main, preload, and renderer TypeScript targets
npm run typecheck

# Launch in Electron hot-reload dev mode
npm run dev
```

### Production Single-File Installer & IIS Release Deployment

```powershell
# Standard Windows NSIS build (unobfuscated)
npm run build:win

# Protected release build (typecheck -> electron-vite build -> JS obfuscation -> NSIS installer + blockmap + latest.yml)
npm run build:locked

# Output artifacts in dist\:
#   - BTG-Pantheon-Setup-v1.0.1.exe
#   - BTG-Pantheon-Setup-v1.0.1.exe.blockmap
#   - latest.yml

# Deploy atomically to IIS downloads share (or run full release with `npm run release:win`)
npm run deploy:update
```

---

## Project Structure

```text
pantheon/
├── package.json                       # Scripts, Electron 44 / React 19 / electron-updater deps
├── electron-builder.yml               # NSIS x64 packaging, extraResources & IIS publish feed
├── electron.vite.config.ts            # Main / Preload / Renderer Vite build config
├── README.md                          # Project documentation
├── FEATURES.md                        # Complete itemized feature inventory
├── src/
│   ├── main/
│   │   ├── index.ts                   # App lifecycle, IPC handlers, tray, poster resolver, launcher
│   │   ├── scanner.ts                 # 7-storefront parallel scanner, exe finder & deduplicator
│   │   ├── scanner.test.mjs           # Node test suite for parser, exe finder, Epic & dedup
│   │   ├── licensing.ts               # BTG Ed25519 offline lease, WMI/Registry HWID & tamper seal
│   │   └── updater.ts                 # electron-updater generic IIS polling & install lifecycle
│   ├── preload/
│   │   └── index.ts                   # Typed contextBridge window.pantheon API
│   ├── shared/
│   │   └── types.ts                   # Shared TypeScript domain & IPC interfaces
│   └── renderer/src/
│       ├── App.tsx                    # Main Cyber-HUD shell, Vault grid, Discord tab & banners
│       ├── themes.ts                  # 5 Cyber-HUD theme palettes
│       ├── audio/SoundEngine.ts       # WebAudio tactical synthesizer (hover, click, warp, launch)
│       └── components/                # GameCard, GameDetailModal, AddRealmModal,
│                                      # CloseActionModal, LicenseSettingsModal, ActivationScreen
├── resources/                         # App icons (.ico/.png) & bundled PC/Blizzard cover artwork
├── scripts/
│   ├── obfuscate.mjs                  # Release JS obfuscation pass for main, preload & renderer
│   ├── deploy-update.mjs              # Atomic IIS publisher (web.config, EXE, blockmap -> latest.yml)
│   └── iis-updates.web.config         # IIS MIME mappings & no-cache headers
└── screenshots/                       # Product screenshots
```

---

## Publisher & License

**Pantheon Game Launcher** — Engineered and published by **Bearded Technical Group** *(EST. 2026)*.  
Proprietary commercial software. Licensed per machine via Bearded Technical Group's Ed25519 activation system. All rights reserved.
