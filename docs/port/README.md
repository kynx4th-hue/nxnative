# Dual-product architecture: NXNative + Jump Force

Status: architecture proposal based on the current repository audit. No game profile or playable Jump Force build is claimed yet.

## Product decision

Build two installable iOS products from one repository. The standalone game embeds the existing game-specific runtime; the library app is a separate manager and shares data models and design components, not a live game process:

1. **NXNative** — a multi-game library and launcher companion. It owns the library UI, per-title metadata, install/export status, controller presets, app settings, and links to each game's standalone app.
2. **Jump Force** — a standalone game app generated from the existing per-game iOS packer. It must remain independently installable and launch without NXNative.

The first implementation should keep the two products decoupled. NXNative must not be a runtime dependency of Jump Force.

## What the repository already provides

- Native execution pipeline: Switch ARM64 game code is rewritten for Apple-platform constraints, then runs against the host implementation of Horizon services.
- Graphics compatibility: NVN, Vulkan and OpenGL paths are translated/replayed on Metal.
- iOS app shell: `dm/ios/project.yml`, `dm/ios/Sources/front_ios.m`, SwiftUI launcher/settings, virtual gamepad, FPS overlay, save sync and app lifecycle.
- Per-game packaging: `scripts/build_ipa_from_nsp.py` extracts and surveys a game, prepares a profile, rewrites modules, builds shader libraries, then calls `dm/ios/tools/build_ipa.sh`.
- Per-game identity: `build_ipa.sh` derives the display name/version from NACP and defaults the bundle identifier to `org.nxnative.<base-title-id-lowercase>`.

## Current architectural gap

The existing iOS target is **one game per generated app**:

- `dm/ios/project.yml` defines one `DmIOS` application target.
- `Launcher.swift` is the settings screen for the one game bundled into that app; it reads generated `dm/launcher.json`.
- `build_ipa.sh` requires one `GAME` profile and one set of rewritten modules, RomFS and shader libraries.
- `PROGRAMS_TSV` supports multiple programs belonging to one multi-program title; it is not a multi-game library.
- There is no NXNative multi-game catalog target or Jump Force profile in the current tree.

Therefore the current packer already provides most of the **Jump Force standalone app** path, but not the integrated multi-game library product.

## Proposed app boundaries

### NXNative library app

- Bundle ID: `org.nxnative.library` (proposed; verify availability before signing).
- SwiftUI app target, separate from the game-specific `DmIOS` target.
- Game catalog stored as versioned JSON in the app container; game files and per-title metadata live in separate directories keyed by title ID.
- Each card shows title, icon, build/update version, data status, last launch, and whether the standalone app is marked installed.
- Actions: import/manage a user-provided game package, prepare/export a standalone IPA, copy RomFS when using separate RomFS, open the standalone game app, inspect logs, and edit controller/profile preferences.
- The app cannot silently install another IPA or inspect arbitrary installed apps on iOS. Installation is delegated to the user's chosen sideloading tool. NXNative can export/share the IPA and use a per-title URL scheme to open a standalone app after it has been installed.
- The library must never claim an app is installed solely because an IPA file exists. Track states separately: package available, IPA exported, user marked installed, launch URL responded.

### Jump Force standalone app

- Bundle ID: `org.nxnative.0100183010f12000` (matches the existing packer's default pattern; final identity is configurable).
- Built by the existing per-game pipeline with a real Jump Force profile.
- Contains the iOS host, rewritten game modules, generated iOS shader libraries, launcher settings, and game identity.
- Can run with RomFS embedded or separate. For a large game, prefer separate RomFS and validate the exact image identity before launch.
- Has no dependency on the NXNative library app. It keeps its own Documents, saves, settings, logs and controller state.

### Shared code

Initially, share source and build tooling rather than introducing a new dynamic runtime framework. The standalone target uses the current game-specific host build. The library app uses shared catalog models and UI components, but does not load or execute guest game code. The current host is compiled with a selected `GAME` profile and game modules are embedded into the generated app; this is not yet a generic runtime that can load arbitrary game binaries at runtime.

Shared areas remain:
- `dm/host` — Horizon service host, lifecycle, file system, input, audio, networking and diagnostics.
- `dm/gfx` — NVN/Vulkan/OpenGL translation and Metal replay.
- `dm/ios/Sources` — iOS rendering surface, controller, launcher primitives, haptics, save sync and lifecycle.
- `dm/ios/tools` and `scripts` — resource generation, rewriting, shader build, IPA packing and validation.

## High-level structure

```text
NXNative repository
├── NXNativeLibrary (new iOS app target)
│   ├── Game Library / Import / Export
│   ├── Title Registry (title ID -> package/profile/build metadata)
│   ├── Standalone IPA hand-off
│   └── Open installed game via per-title URL scheme
│
├── JumpForce (generated standalone iOS app)
│   ├── Existing DmIOS iOS front end
│   ├── Jump Force rewritten modules
│   ├── Jump Force profile + shader libraries
│   └── Jump Force RomFS (embedded or separate)
│
└── Shared NXNative runtime source
    ├── dm/host
    ├── dm/gfx (Metal / NVN / Vulkan / GL)
    ├── dm/ios/Sources
    └── scripts + dm/ios/tools
```

## Runtime launch contract

- Standalone app registers a unique URL scheme derived from the title ID, e.g. `nxgame-0100183010f12000://launch`.
- NXNative declares the matching scheme in `LSApplicationQueriesSchemes`, attempts to open it, and reports a clear "install the standalone IPA first" state if unavailable.
- The URL handler only requests a normal game launch; it must not accept arbitrary file paths, shell commands, or executable code from the URL.
- A later in-process multi-game runtime is a separate architectural project. It would require profile selection, per-game module mapping, memory isolation, shader/resource routing, save namespaces and a host that is no longer compiled around one `GAME`. Do not pretend `PROGRAMS_TSV` already solves this.

## Storage contract

```text
Application Support/
  Library/
    catalog.json
    Games/
      0100183010F12000/
        metadata.json
        source/
        exports/
        logs/
Documents/
  env.txt
  log.txt
  saves/
  romfs.img       # standalone app only when separate-RomFS mode is used
```

The library should use Application Support for managed data, exclude regenerable caches from backup, and use security-scoped URLs for user-selected external files. Do not duplicate multi-gigabyte NSP files after a successful import unless the user explicitly requests a managed copy. Avoid storing secrets such as `prod.keys` in the catalog or logs.

## Build products

One CI run should eventually produce:
- `NXNative.ipa` — library/launcher companion.
- `JumpForce.ipa` — standalone game app, only after the Jump Force profile and all build inputs validate.
- `JumpForce-RomFS.img` (or a separate-RomFS package) with an identity manifest.
- Debug bundle: survey, profile diff, rewritten-module report, shader coverage, build log, Xcode/toolchain versions and IPA validation report.

The first milestone should build the library shell and the standalone target separately. Do not make a green library build imply that the game boots.

## Non-goals and constraints

- An NSP is a game package, not the game's original engine source code. This repository's approach does not require the original Unity/Unreal project, but it does require valid user-provided game data and any required keys.
- Do not commit, publish, or redistribute the user's NSP, decrypted game files, keys, RomFS or proprietary game assets.
- Do not copy Nintendo SDK headers/binaries or proprietary publisher code into a distributable app unless their license explicitly permits it. Keep third-party license notices intact.
- No claim of 60 FPS, App Store approval, or successful Jump Force boot until measured and validated on supported hardware.
