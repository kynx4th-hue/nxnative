# Jump Force port audit

Status: **not yet surveyed or boot-validated**. This file records repository and Dropbox evidence; it is not a compatibility claim.

## Confirmed inputs

- Dropbox source folder: `/Port/Jump Force`.
- Base package: JUMP FORCE Deluxe Edition NSP, approximately 10.47 GB.
- Update package: JUMP FORCE Deluxe Edition Update v1.08 NSP, approximately 1.83 GB.
- The user confirmed this is the source folder for the NXNative Jump Force work.
- Required decryption material may be needed for NSP extraction. The current workflow expects the repository secret `PROD_KEYS` when the packages are encrypted; never put key contents in source control or logs.

## Repository findings

- Repository: `kynx4th-hue/nxnative`, default branch `main`.
- The base title ID used in the prior NXNative investigation is `0100183010F12000`.
- No `dm/games/0100183010F12000/` profile exists on the audited `main) tree.
- The game is therefore not currently represented by a committed, tested game profile.
- The repository README describes a native-execution pipeline, not a conventional source-code port: rewritten Switch ARM64 modules run on Apple silicon against the NXNative host and graphics translation layers.
- The repository has an iOS front end and a per-game IPA builder, but the generated app is tied to one game profile.

## Evidence still required from the actual packages

Run the existing survey/extraction pipeline against the Base + Update packages and retain the report. Do not guess the engine or graphics API from the game title.

The survey must establish:
- NACP title, base title ID, update title ID, display version and region/language data.
- Exact update version represented by the NSP metadata (do not infer it from the Dropbox filename alone).
- Main and subsdk module list, build IDs, SDK version, imports and rewrite-site census.
- Engine and graphics API evidence from modules and RomFS.
- RomFS markers, containers, package formats, shader sources and shader extraction route.
- Required system services/imports not yet implemented by the host.
- Memory layout and heap check results.
- Whether the previous immediate-launch crash reproduces on the current base+update pair, with the full log and faulting module/instruction.

## Known unknowns

- No Jump Force survey report has been produced in this branch yet.
- No Jump Force profile `game.tsv`, build rows, module list, shader tables or per-build patch file has been validated.
- No current iPhone boot test is recorded.
- No stable frame-rate target has been established. A 30 FPS cap was discussed previously, but support must be verified against the actual profile/runtime switches before exposing it as a supported setting.
- Previous troubleshooting discussed missing shader coverage, game-specific compression decoding and an Unreal allocator/vtable failure. Treat these as hypotheses until reproduced and tied to current logs and binary evidence.

## Acceptance gates

1. **Input integrity:** both packages download, hashes and sizes are recorded, NSP metadata is readable, and update layering selects the expected build.
2. **Survey:** a complete survey is produced and reviewed; no unknown engine/API or module dependency is silently guessed.
3. **Profile:** provisional profile generated, then promoted only after measured values and build IDs are reviewed.
4. **Host bring-up:** Mac host reaches `nnMain` and the first frame; each crash is diagnosed from logs/disassembly rather than hidden with broad stubs.
5. **Graphics:** shader coverage is complete enough for the tested scene; missing shaders are captured and translated; image correctness is checked.
6. **iOS build:** generated standalone IPA passes archive/structure/signature checks and installs on supported hardware.
7. **Device QA:** first launch, gameplay, touch/controller input, suspend/resume, saves, memory pressure, thermal behaviour and sustained frame pacing are tested.
8. **NXNative integration:** library metadata, export/share flow and URL hand-off to the standalone app are tested independently.

## Current result

**Audit started; no game build has been run from these inputs in this branch.** The next engineering action is to run a survey-only extraction using the confirmed Dropbox folder, then review the generated survey before creating a permanent game profile.
