# ABE-01 — Feasibility study (preliminary)
Date: 2026-12-09. Status: static inspection only; implementation and upstream reuse remain gated.

## Pinned references
- R.E.L.I.V.E.: [fe6f54c4b349f344fccd1bc0bf0839ee58db7e34](https://github.com/AliveTeam/alive_reversing/tree/fe6f54c4b349f344fccd1bc0bf0839ee58db7e34).
- Earlier ALIVE: [9c3a45d618a4f7a33a6f3da3987e2c1947d1588b](https://github.com/MrSapps/alive/tree/9c3a45d618a4f7a33a6f3da3987e2c1947d1588b).
- Abe baseline: 5f1e6a4bcb3c408189a536d6f04b739a8767aefc.
Both upstream branch heads were resolved through GitHub. No third-party code or assets imported.

## Decision and licensing
R.E.L.I.V.E. is the preferred compatibility candidate, not an approved dependency. Its README describes a future GPL-compatible license, likely MIT; that is not a confirmed present grant. The earlier ALIVE repository exposes a 2015 MIT license and documents a shift to the newer project specifically for exact AI/behavior reproduction. The earlier engine is a fallback, not evidence of full campaign parity. MIT-covered code may be reused with required notices after file/dependency verification. Do not assume it licenses game data or later project contributions.
A local external dependency is technically attractive but is not a substitute for permission. Do not republish or build unauthorized derivative source. Obtain a clear grant or select an appropriately licensed implementation; no contact with maintainers has been made.

## Observed architecture at pinned R.E.L.I.V.E. revision
| Path | Finding |
|---|---|
| CMakeLists.txt | Desktop-oriented C++17 build; SDL3; common, AO, AE, executable, tools, tests, assets targets |
| Source/relive/CMakeLists.txt | Executable target links both game libraries; Windows resource files; Android shared-library entry target must be evaluated |
| Source/relive/Exe.cpp | Desktop entry and game selection; checks local LVL files in working directory; non-Windows main delegates to WinMain wrapper |
| Source/AliveLibCommon/CMakeLists.txt | Shared decoders, fixed-point support, replay, platform code; conditional Windows audio/input and 32-bit Detours |
| Source/AliveLibCommon/Types.hpp | Bool32 aliases long; LP64 Android makes long 64 bits; audit usages and layout before modifying |
| Source/AliveLibCommon/Function.hpp | Original-address redirection and 32-bit function-address handling; distinguish standalone path from injection-only code |
| Source/AliveLibAE/Renderer/IRenderer.hpp | AE renderer interface includes palette and upload operations and backbuffer blit; a rendering seam exists but is legacy PSX-oriented |
| Source/AliveLibAE/Animation.cpp | Gameplay frame callbacks for Abe and enemies; decodes/uploads sprite data; preserve exact simulation events when replacing presentation |
| Source/AliveLibAE/ResourceManager.cpp | LVL resource lookup and loading; legacy serialized format must remain independent of native pointers |
| Source/AliveLibAE/QuikSave.cpp | Object-specific restore table; save compatibility requires fixture tests |
| Source/AliveLibAE/Input.cpp | SDL gamepad and explicit command mappings, including GameSpeak and chant; touch controls should map to existing command semantics |
| Source/AliveLibCommon/BaseGameAutoPlayer.hpp | Recorder for input, RNG, ticks, synchronization and object states; raw POD serialization needs cross-ABI checks |

## Dependency inventory (not a completed license audit)
Root .gitmodules lists Detours, googletest, magic_enum, jsonxx, stb, lodepng and nlohmann/json. 3rdParty/CMakeLists.txt additionally defines Cinder, EasyLogging++ and DxOld. Common library links Cinder, EasyLogging++, googletest and SDL3; Detours conditional on desktop Windows 32-bit.
Expected upstream licenses for independent candidate dependencies: SDL3 zlib; googletest BSD-3-Clause; magic_enum MIT; stb dual public-domain/MIT; nlohmann/json MIT; lodepng zlib; EasyLogging++ MIT; Cinder BSD-style; Detours MIT in modern upstream. These labels are provisional, not verified against vendored files, fork revisions or submodule gitlinks. jsonxx and DxOld remain unverified. Before adoption record exact dependency revisions, applicable notices, transitive dependencies and any exceptions. Do not pull all desktop dependencies into Android automatically.

## Risks and validation
- High: licensing of current game engine. Hard gate for reuse.
- High: native pointer width, integer narrowing, long/Bool32, alignment, packed resources, function-address mappings. Audit all serialization and native layout assertions; distinguish LP64 from desktop Windows LLP64. A successful x64 desktop build is not ARM64 proof.
- High: animation callbacks, RNG and timing; do not replace fixed-step gameplay with display delta time. Determine original tick rate empirically; do not assume 30 Hz.
- Medium/high: Android lifecycle, entry point, storage, permissions, audio interruption and asset paths. Import user-supplied files through Android document picker into app-private storage or an appropriately supported local directory; do not rely on desktop cwd or unrestricted storage.
- Medium/high: native audio/video codec portability (PSX ADPCM/MDEC and Masher are present in common sources); actual playback untested.
- Medium: build graph contains desktop tools/tests/resources. Isolate runtime-only target, exclude injection and desktop-specific targets from Android; no unsupported changes to simulation to make compilation succeed.
- High: renderer abstraction alone does not supply scene depth, lighting or 3D models. Keep reference renderer and add a separate visual mapping layer, preserving collision coordinates and frame-event timing.

## Proposed ABE-02A: independent Android platform bootstrap
Implement independently authored Android project using pinned, license-verified SDL3 and Android NDK/CMake/Gradle. No upstream game source, assets or external engine download. ARM64-v8a; choose toolchain and minSdk with evidence. Build one native shared library using SDLActivity lifecycle; draw an original procedural test scene with hardware acceleration, fixed-step test simulation, touch/gamepad input, pause/resume, and local app-private save. No INTERNET permission, ads, accounts, analytics or publishing. Do not claim this bootstrap is a game port.
Focused tests: fixed-step state reproducibility across 30/60 presentation FPS; input mapping; pause/resume and save round-trip; manifest permission check; inspect arm64 ELF. One manually authorized public CI build at a milestone; no automatic push/PR build. Device validation remains with owner.

## Later ABE-02B: engine integration gate
Only after confirmed reuse permission or verified alternative: pin source and dependency revisions; isolate standalone runtime; configure ARM64; compile and address actual diagnostics; test local data loading and representative scene; compare deterministic input/RNG/events, collisions, camera transitions, saves and endings against reference. Keep original assets outside repository and public CI. Do not claim full parity until campaign coverage is demonstrated.

## Unresolved items
No compilation or Android device testing performed. Exact submodule gitlinks and per-file licenses not fully audited; no exhaustive static ABI scan, original tick-rate measurement, save fixture or resource validation yet. This is a partial ABE-01 report; issue stays open. ABE-02A is separable from the licensing gate and is recommended as the next bounded task after coordinator review.
