# NXNative dual-app implementation roadmap

## Phase 0 — Repository audit (in progress)
- [x] Inspect repository structure, iOS target, native front end, Metal backend, packer and profile rules.
- [x] Confirm the existing app is generated per game and that the current launcher is a per-game settings screen.
- [x] Confirm Jump Force has no committed profile under title ID `0100183010F12000`.
- [x] Record the Dropbox Base + Update source and the known unknowns.
- [x] Add a safe survey-only workflow mode (default on) with the Jump Force base title ID and no IPA upload.
- [ ] Trigger the survey workflow and inspect its report.
- [ ] Review the survey and establish exact engine/API/module requirements.

## Phase 1 — Jump Force bring-up
- [ ] Generate provisional profile from the survey.
- [ ] Build rewritten modules and Mac host for the selected profile.
- [ ] Reproduce the first-launch failure with full logs and identify the first fault.
- [ ] Resolve general host/runtime defects first; add build-ID-gated profile patches only when justified.
- [ ] Build complete shader libraries and validate scene output.
- [ ] Record a tested profile note and regression baseline.

## Phase 2 — Standalone Jump Force iOS app
- [ ] Generate standalone IPA from the validated profile.
- [ ] Set display name, icon, unique bundle ID and per-title launch URL scheme.
- [ ] Keep FPS counter enabled for debug builds; do not force a frame cap until the runtime setting is proven.
- [ ] Validate embedded and separate RomFS paths; prefer separate RomFS for the large game if installation limits require it.
- [ ] Install and test on supported iPhone hardware.

## Phase 3 — NXNative library app
- [ ] Add a separate SwiftUI app target and stable library bundle identifier.
- [ ] Add versioned game catalog, title metadata model, import/export state and per-game settings.
- [ ] Add game cards, detail screen, logs and storage management.
- [ ] Add IPA export/share flow and explicit user-driven sideload hand-off.
- [ ] Add per-title URL scheme launch from the library into installed standalone apps.
- [ ] Test missing-app, wrong-version, missing-RomFS and stale-library states.

## Phase 4 — Shared CI and release
- [ ] Build NXNative library IPA and Jump Force standalone IPA as separate jobs/artifacts.
- [ ] Keep no-cache behaviour where required; record Xcode, SDK and tool versions.
- [ ] Upload only user-authorized outputs to Dropbox; never upload keys or decrypted source packages.
- [ ] Attach survey, profile diff, debug logs, RomFS identity and IPA validation report.
- [ ] Gate release on device QA; do not infer game success from IPA compilation alone.

## Future work — in-process multi-game runtime
The current host and generated app are profile-specific. A true single-app runtime that directly runs multiple games without switching standalone apps needs a separate design and implementation for runtime profile selection, guest module loading, per-game memory and save isolation, shader routing, and resource lifecycle. The existing multi-program support covers multiple programs in one title, not arbitrary separate games.
