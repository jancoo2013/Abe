# ABE-01A — Android ARM64 feasibility audit

14 December 2026 · Galaxy A55 · offline · documentation only · [Issue 1](https://github.com/jancoo2013/Abe/issues/1)

## Decision

**Technical CONDITIONAL GO for investigation. Legal NO-GO for engine integration on present evidence.** No demonstrated fundamental ARM64 barrier, no demonstrated Android build. The largest avoidable mistake would be to fund a renderer before establishing rights and behavioral parity. If the immediate objective is playing an authorized copy, evaluate a supported licensed playback route first. Stop native work if no permissible path emerges.

The desktop engine has real non-Windows branches and handles some 64-bit pointers explicitly. Its legacy object layouts differ on LP64, but that does not by itself imply incompatible disk records. The mobile branches are incomplete. An Android wrapper cannot by itself fix them. No evidence warrants a rewrite.

## Evidence boundary

- Abe baseline [92940df18ccff9915169d7b7e289f1188c52b451](https://github.com/jancoo2013/Abe/tree/92940df18ccff9915169d7b7e289f1188c52b451) on `feat/abe-01-feasibility` matched the requested commit. Reviewed README, [ABE-01](ABE-01-feasibility.md) and issue body. No tracked AGENTS.md. Working branch `feat/abe-01a-arm64-feasibility`.
- **R** [AliveTeam/alive_reversing at fe6f54c4b349f344fccd1bc0bf0839ee58db7e34](https://github.com/AliveTeam/alive_reversing/tree/fe6f54c4b349f344fccd1bc0bf0839ee58db7e34).
- **L** [MrSapps/alive at 9c3a45d618a4f7a33a6f3da3987e2c1947d1588b](https://github.com/MrSapps/alive/tree/9c3a45d618a4f7a33a6f3da3987e2c1947d1588b).
- Both fresh default-branch checkout HEADs equalled those pins. Zero intervening default-branch changes to assess. No claim about other branches. Read-only source inspections in separate sibling directories, no submodule installation. Reviewed CMake edges, tracked includes, guards, selected call sites and file notices. No whole-program reachability analysis. Findings below are static unless marked **host**. Costs, portability expectations and proposed boundaries are estimates.
- R README describes a future license. No comprehensive present grant established. [GitHub licensing guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) distinguishes public visibility from reuse permission. Neither encouragement, local-only intent, a separately stored dependency nor an MIT predecessor settles this. Distinguish viewing, local adaptation, linking, distribution and rights in each original edition, including data and cinematics. No jurisdiction-specific exception or right to convert data assumed. No contact, game data, modifications or publication of engine material.

## Architecture map

Paths below are relative to R/Source. C = AliveLibCommon, E = AliveLibAE, O = AliveLibAO. Symbols identify inspection points. E is the primary scope.

|Subsystem and source|Observed boundary and dependencies|
|---|---|
|relive/Exe.cpp · main, WinMain, CheckRequiredGameFilesExist, AOMain|Desktop argument and working-directory selection, fallback between games, two LVL probes per game. Provides GetGameAutoPlayer, auto-splitter state and RunningAsInjectedDll returning false. Windows console and hook setup are guarded.|
|C/Sys_common.cpp, Sys_common.hpp, pch_shared.h · SYS_GetTicks, TWindowHandleType|Shared SDL window, performance counter converted to u32 milliseconds, message boxes and non-Windows Win32 aliases. C also supplies primitives, compression, replay, movie and hook infrastructure.|
|E/WinMain.cpp · Static_Inits_AE, WinMain_4EE631|AE_Sys_Main, InitOtherHooksAndRunTests and Game_Main_4949F0. RunTests calls InitGoogleMock and embedded checks. Static initialization and test setup share the startup path.|
|O/WinMain.cpp, O/Game.cpp · WinMain_48EF50, Game_Loop_437630|Separate AO entry and loop, shared C and AE facilities. O/Movie.cpp also references PSX decoders. Separate game state and data expectations.|
|E/Game.cpp · Game_Loop_467230, E/PsxDisplay.cpp · PSX_Display_Render_OT_41DDF0|Object updates, conditional AnimateAll, object and FG1 rendering, screen, event pump, ordering table display, pause/input and conditional frame advance. Replay sync points span phases. Camera swaps can inhibit updates.|
|E/Psx.cpp · PSX_VSync_4F6170, C/Sys_common.cpp|Mode-dependent waits using integer milliseconds and a 60-based divisor. Normal single-buffer path includes mode 2, other paths include mode 0 or skip the wait. Sequence work during waits differs under replay. No measured universal tick rate.|
|E/Renderer/IRenderer.{hpp,cpp}, SoftwareRenderer.cpp, E/PsxRender.cpp, VGA.cpp|CreateRenderer selects Software only. Palette, VRAM upload, clips, primitives and ordering precede SDL texture presentation. SDL_CreateRenderer with default driver does not certify GPU sprite rasterization.|
|E/Sound/{PsxSpuApi,SoundSDL,SDLSoundSystem,SDLSoundBuffer}.cpp|Sample and voice handling, SND_LoadSamples_SDL, signed 16-bit output, SDL_OpenAudioDeviceStream, AudioCallBack and Cinder ring buffer. Driver timing, underruns and interruptions untested.|
|E/Movie.cpp · DDV_Play_Impl_4932E0, C/Masher.{cpp,hpp}, E/Io.cpp|DDV frames and audio via Masher and Movie_IO callbacks. Headers read as native records. O/Movie.cpp holds PSXMDECDecoder and PSXADPCMDecoder for another path. No proof of codec parity.|
|E/LvlArchive.cpp · Find_File_Record_433160, E/ResourceManager.cpp · vLoadFile_StateMachine_464A70, OnResourceLoaded_464CE0|Sector-indexed LVL records, file I/O, resource references and a fixed byte heap. File offsets and process-local handles are distinct. C/PtrStream.hpp reads native integers.|
|E/Collisions.cpp · Raycast_Impl, C/FixedPoint_common.hpp · FP_FromInteger|Path lines and 16.16 coordinates depend on integer rounding. Host screen coordinates and display refresh are unsuitable collision inputs.|
|E/Sys.cpp · Sys_PumpMessages_4EE4F4, E/Input.cpp · Input_GetJoyState_SDL|SDL keyboard to virtual keys, focus, quit, joystick changes, gamepad axes and buttons, per-frame input state and settings. No complete Android lifecycle or touch path found.|
|E/GameSpeak.cpp · PushEvent_4218D0, Update_421920|Command events and history are game state. Validate simultaneous commands, holds and releases independently of audio output.|
|E/QuikSave.{hpp,cpp} · Quicksave_SaveToMemory_4C91A0, Quicksave_LoadFromMemory_4C95A0|World, switches and object records with sQuicksaveLoadFunctionTable_560C34. E/PauseMenu.cpp opens relative save names, E/MainMenu.cpp also uses FS::GetPrefPath.|
|C/BaseGameAutoPlayer.{hpp,cpp} · AutoFILE, BaseRecorder, BasePlayer|Pads, RNG, ticks, sync points, events and byte buffers. Versioned stream uses native POD reads/writes. Instrumentation for comparison, no guarantee of determinism.|
|Root CMakeLists.txt, 3rdParty/CMakeLists.txt, C/E/O CMakeLists.txt|Shared build graph includes logging, tests, SDL and Cinder, plus platform-dependent targets. See matrix below.|

## ARM64 register

A = standalone, B = desktop, C = original-process injection, D = development/tests. Severity refers to the stated path. S = localized, M = several boundaries, L = cross-system validation. A risk is not an observed crash.

|Path, symbol and scope|Evidence and consequence|Disposition and effort|
|---|---|---|
|A · C/Types.hpp Bool32, C/pch_shared.h BOOL · medium|**Host** long is 8 bytes on LP64 versus 4 on Windows LLP64. DWORD and LONG shims use unsigned int and int. E/Io.cpp sIOSyncReads_BD2A5C, E/Sys.cpp sAppIsActivated_BBBA00 and C/Masher.hpp Movie_IO callback returns use Bool32. A return type is not an embedded 8-byte save field. No corrupted save demonstrated.|Specify widths at ABI boundaries, check callback declarations together and audit persisted fields. Do not mechanically replace ftell's long. M.|
|A · C/FunctionFwd.hpp ALIVE_ASSERT_SIZEOF · high validation gap|Non-MSVC ordinary assertions become true. Tracked line-start macro search under Source/AliveLib* found 539 ordinary uses and 129 ALWAYS uses. ALWAYS remains active, e.g. E/Abe.hpp Abe_SaveState 216. E/QuikSave.hpp ordinary 0x2000 check is inactive.|Assert external sizes, offsets and alignment independently. Keep native object checks ABI-specific. Compare fixtures before accepting writes. L.|
|A/B · C/Primitives_common.hpp PrimHeader, .cpp SetPrimExtraPointerHack/GetPrimExtraPointerHack · medium|**Host** 24 bytes vs legacy 12. Win32 splits pointer bits into two fields and reconstructs them. Non-Windows uses a real hackPtr alongside tag. This is evidence of an existing adaptation.|Verify consumers use native strides. Never persist pointer-bearing commands as fixed packets. M.|
|A · E/Camera.hpp Camera, E/CreditsController.hpp, E/Sound/PsxSpuApi.cpp · high risk|Two-byte packing in Camera includes DynamicArrayT and u8**. Sound records also use one-byte packing. Packed member access may be supported while escaped misaligned pointers remain unsafe.|Distinguish wire data from live objects. Check offsets, array strides and alignment under sanitizers. M–L.|
|A · E/LvlArchive.hpp LvlHeader_Sub, .cpp Find_File_Record_433160 · high|One-element trailing array indexed by record number. Additional backing storage does not establish valid C++ array bounds. E/ResourceManager.cpp uses a 5,120,000-byte u8 heap and typed header views. E/DynamicArray.cpp already allocates and copies with sizeof(void*).|Validate lengths, counts, products, alignment and lifetimes. Stress allocation, resource relocation and stale handles. M–L.|
|A · C/PtrStream.hpp ReadT, C/Masher.cpp header reads, C/PSXADPCMDecoder.h SoundFrame · high risk|Native order, memcpy or raw reads and packed byte records. Little-endian Android ARM64 matches expected byte order but does not ensure valid bounds or layout. Movie_IO pointers are separate from DDV headers.|Validate little-endian records and truncated inputs with independent size and offset checks. M.|
|A · E/Animation.cpp Invoke_CallBacks_40B7A0 · high risk|A u32 view into frame data supplies a callback table index, then a native function is invoked. Alignment, bounds and callback sequencing matter. This is not a serialized function address.|Validate data extent, indices and callback counts on permitted fixtures. L.|
|A · E/Io.cpp IO_Seek, IO_Seek_Sync_4EAFC0 · medium|SDL_SeekIO returns a signed 64-bit position or −1. Narrowing to s32 loses range. Testing nonzero does not distinguish −1 from a positive position. No failing movie observed or active use of that callback established.|Separate position and status, check seek-to-zero, errors and range. S–M.|
|A/D · C/BaseGameAutoPlayer.hpp AutoFILE::Write/Read, .cpp SaveBuffer · high for interchange|Native sizeof and padding, vector length narrowed to u32. POD does not ensure stable cross-ABI representation.|Compare decoded fields and canonical hashes, validate lengths and version. Keep replay distinct from saves. M.|
|A · C/FixedPoint_common.hpp FP_FromInteger, operator+=, E/Collisions.cpp Raycast_Impl · high parity risk|**Host** FP remains four bytes. Signed left shift of negative inputs in C++17 and signed overflow are unsafe if reached. Width alone cannot guarantee identical behavior.|Check extrema, negative coordinates, rounding and optimized builds against reference traces. M–L.|
|A · E/Input.cpp MOBILE, E/DebugHelpers.cpp FS::GetPrefPath · high if enabled|All five gTouchController matches are uses, no tracked declaration found. SDL returns char*, assigned to s8* (signed char*) then used for std::string. **Host** isolated conversion rejected. MOBILE is absent from the config template.|Treat mobile branch as incomplete. Require a defined input owner and checked path types. M.|
|A · O/MusicController.cpp DoClearObject · medium, AO only|Integer 1 converted to a non-null object sentinel to distinguish deletion from null. Not evidence of a dereference.|Check comparisons and lifetime, prefer an explicit state if adaptation is permitted. M.|
|B · E/Sound/SoundDSound.cpp SND_LoadSamples_DSound, E and O Animation.cpp alignment checks · high if reused|DirectSound casts buffer pointers to u32 in an 8-bit branch excluded by USE_SDL3_SOUND. Frame pointer casts at E:856 and O:936 are MSVC non-Win64 only.|Exclude these paths. Use pointer-width operations if separately needed. S.|
|C · C/Function.hpp ALIVE_VAR/ARY/PTR, BrainIs, SetBrain, C/Function.cpp SetVTable · critical if activated|Hardcoded address remapping, four-byte member-function representations and vtable writes. The guard involving !_WIN64 can compile on Linux. RunningAsInjectedDll is false in relive. Normal branches use local storage and typed functions.|Keep standalone invariant and exclude redirection. Never infer member-pointer width from a data pointer. M.|
|C/B · C/ExportHooker.cpp mRealStubs, C/Function.hpp NOT_IMPLEMENTED, AliveDllAE/AO · critical only for original hooking|Win32 code addresses narrowed to u32, MSVC x86 inline assembly and Detours. Windows launcher also calls ExportHooker. No corresponding standalone ARM requirement identified.|Exclude hook targets and Windows diagnostics. S.|
|D · E/PauseMenu.cpp DumpMenus, E/WinMain.cpp RunTests · high if dump invoked, medium build risk|DumpMenus has literal addresses and a commented call. Conversely embedded tests actually run on AE startup.|Exclude dump. Account for test symbols before any attempt to remove GoogleTest. M.|

No confirmed unconditional standalone pointer truncation from the searched casts. This is a bounded negative finding. Searches included reinterpret_cast, C-style integer casts, pointer-sized integers, address literals, pointer copies, pack directives, assembly, Windows guards, long aliases and struct checks. Templates, implicit narrowing and indirect calls require target diagnostics.

## Dependency and license matrix

R gitlinks from `git submodule status` and .gitmodules. R-local snapshots use the full R pin above. License labels describe the inspected files only. Android / ARM64 entries are projections unless identified as platform support. No Android binary dependency closure was measured.

|Repository and exact reference|License evidence|Android / ARM64 and runtime decision|
|---|---|---|
|AliveTeam/alive_reversing R · C, E, O, Masher, ADPCM, camera decompression|Comprehensive grant unverified. No independent clearance inferred for bundled codecs.|Unproven / unproven. Core conditional, O deferred.|
|R C/PSXMDECDecoder.cpp and .h, also L src/oddlib/PSXMDECDecoder.cpp|**GPL-2.0-or-later** file notices, libbs provenance. Review separately from parent terms.|Unverified / unverified. Built into C target sources. O/Movie.cpp direct use, no direct E use located. Compiled archive membership alone cannot establish final inclusion. Verify link map before excluding.|
|[libsdl-org/SDL release-3.4.14](https://github.com/libsdl-org/SDL/tree/release-3.4.14) including Java glue|LICENSE.txt zlib. Windows CI downloads 3.4.14, Linux installs libsdl3-dev. Root find_package has no version constraint.|Android supported / ARM64 candidate. Required by selected backend. Match headers, Java and native library, freeze artifact hashes before use.|
|R 3rdParty/Cinder/cinder, Cinder project headers|BSD-2-Clause style notices including audio/dsp/RingBuffer.h, no separate version found.|Portable candidate / likely. SDLSoundSystem.hpp uses RingBufferT. Replaceable with comparable tested buffering.|
|R 3rdParty/EasyLogging++ · muflihun/easyloggingpp 9.95.3|Header declares MIT. Check complete notices before packaging.|Android branches / likely. Linked logger and startup initialization. Replaceable.|
|google/googletest 98a0d007d7092b72eea0e501bb9ad17908a1a036 including Google Mock|LICENSE BSD-3-Clause|Unbuilt / likely. Current startup and embedded tests require it, even without tools. Removable only after isolation.|
|Neargye/magic_enum 58833fa067361a769892149b27b06cf60d89bf46|LICENSE MIT|Header-only candidate / likely. O/Mudokon.cpp and SecurityDoor.cpp diagnostics. No E requirement found.|
|nothings/stb c9064e317699d2e495f36ba4f9ac037e88ee371a|LICENSE MIT or public domain option|Portable candidate / likely. E/Renderer/StbImageImplementation.hpp defines implementation, no active include of wrapper found. Verify before omission.|
|hjiang/jsonxx 0b8e472a10b10af14b0a214c6377f9142f4f70a5|LICENSE MIT|Untested / likely. Tools/relive_api BaseProperty. Exclude.|
|lvandeve/lodepng 7fdcc96a5e5864eee72911c3ca79b1d9f0d12292|LICENSE zlib-style|Untested / likely. Tools/relive_api ApiFG1Reader. Exclude.|
|nlohmann/json 293f67f9ff1a3c7d16cf0959c95761e89b9b64e9|LICENSE.MIT|Untested / likely. Tools/relive_api JsonUpgrader. Exclude.|
|paulsapps/Detours 5e081ec7a295b8b090392f579e4dd75e997b88bb|Fork license unverified, license retrieval unsuccessful|No / x86 target here. Exclude.|
|R 3rdParty/DxOld and Windows SDK libraries Winmm, dsound, xinput, imm32|Header grant unverified, platform terms separate|Windows only in this graph. Exclude.|
|Android NDK libc++, Bionic libc, libm, dl, log, android, JNI/framework|No NDK selected. Verify selected LLVM runtime notices and Android component terms. System libraries distinct from packaged C++ runtime.|Platform / ARM64. Required according to configuration. Threads via platform. Check shared versus static C++ runtime.|
|SDL 3.4.14 CMake Android audio, video and graphics backends|SDL source terms above. OS driver and platform terms separate.|Android / ARM64 platform interfaces. OpenSL ES, AAudio, GLESv1_CM/GLESv2, EGL and dynamic loading depend on options and device. Do not infer all are DT_NEEDED. Verify actual backend and runtime loads.|

CMake project_warnings, generated config, precompiled headers and Gradle are build inputs. CPack, Debian zenity suggestion, desktop assets packaging, tools, standalone tool tests and DLLs need no Android runtime equivalent. Final closure requires configured compile and link commands, linker map, ELF NEEDED inspection, packaged Java dependencies, dynamically loaded drivers and all notices. No SDK version or transitive SBOM is asserted.

### Earlier engine cross-check

L LICENSE gives MIT terms for covered material. Its README redirects exact AI/behavior work to R. Its own GPL decoder and different gitlinks preclude treating the whole tree as uniformly MIT. L/CMakeLists.txt links Alive to AliveLib and libvorbis. AliveLib brings gl3w, oddlib, jsonxx, sqstdlib, squirrel, STK, nativefiledialog, libdeflate, ImGui and soxr. oddlib brings SDL2, threads, platform-specific rt and lodepng. Desktop OpenGL loading and GTK dialog paths require reassessment. These are **not R dependencies**.

L gitlinks below identify the separate dependency snapshots. All are unbuilt for Android and ARM64. No permission inferred across pins.

|L component|Pinned notice and implications|
|---|---|
|xiph/vorbis 143caf4023a90c09a5eb685fdd46fb9b9c36b1ee, L/3rdParty/ogg|Vorbis COPYING BSD-style, Ogg framing.c cites BSD-style terms, full text unverified. Portable codec candidates.|
|hjiang/jsonxx ee83361fa21f1cec5ee1cff3037e6a5d31f370d8, ocornut/imgui 9da53bcecdc2273fef86f032ad55c36393c38ebd, thestk/stk f13866e6964d61c92588927287fd0a063ee8b3ce|MIT, MIT, permissive STK LICENSE respectively. Verify backend, audio and bundled notices.|
|paulsapps/squirrel 2186a3fe2132d00ed89f0ee6769c382034435ac6, paulsapps/soxr-0.1.2 b12dc93ee615e725b867871e1237e09d6f793ca5, paulsapps/libdeflate 021e692a7b7f6eebfb4c7de87402375f6ee29654, lvandeve/lodepng 3fe852a6d3ba16bd56905d08bb5fb51d07790a5b|Exact grants unverified here. Scripting, resampling, decompression and image code need separate checks.|
|paulsapps/nativefiledialog 3f9699912f3c1a723a113a79c3f5b0ed4b514d7f, L gl3w, external SDL2 and desktop GL|Dialog fork unverified, gl3w UNLICENSE, system versions unresolved. Replace desktop picker and assess graphics backend.|
|L paulsapps/boost_1_63_mini 5be8a5c149ac95e1219a293f716013d0c1472e4d, g-truc/glm 773389c400f789e1ee20f388e3049ab0117f9dca, paulsapps/sqrat 5793ae967d6a7faad773c1025c2c091093a83fba, miloyip/rapidjson 5e8a382c1978d3546349386063723cb713dbfcf9, memononen/fontstash 7e837c205fde6ac416685131653e1f3c722bb027|GLM, RapidJSON and Sqrat references found in headers. Complete inclusion and notices unverified. L is a comparison candidate only, no complete dependency clearance.|

## Actual probes

x86_64-linux-gnu, Debian G++ 14.2.0-19, make, pkg-config and java available. No cmake, ninja, clang/clang++, aarch64-linux-gnu-g++, gradle, javac, sdkmanager or adb on PATH. Filesystem search found no NDK toolchain file or SDL3 installation. Nothing installed. No CMake configuration, Android compilation, object generation, link, game execution, APK, CI or device run.

From R/Source, used G++ with `-std=c++17 -fsyntax-only -x c++ -`, unmodified headers supplied via `-include`, independent assertions via stdin. The negative assertions below were deliberate comparisons.

|Input|Actual result|
|---|---|
|C/Types.hpp, Bool32 expected 4|Exit 1, “static assertion failed”, “the comparison reduces to ‘(8 == 4)’”. u32 4, pointer 8 and Bool32 8 together passed.|
|C/Primitives_common.hpp, PrimHeader expected 12|Exit 1, “the comparison reduces to ‘(24 == 12)’”. Size 24 and alignment 8 passed.|
|C/FixedPoint_common.hpp|FP size 4 and alignment 4 passed.|
|C/Masher.hpp|Alone failed at line 100, “ ‘BYTE’ has not been declared”. With C/pch_shared.h first and bundled EasyLogging include directory, Movie_IO 40, Masher_Header 16, Masher_VideoHeader 24 and Masher_AudioHeader 20 passed.|
|C/Types.hpp, synthetic assignment matching MOBILE pointer types|“invalid conversion from ‘char*’ to ‘s8*’ {aka ‘signed char*’}”. SDL 3.4.14 include/SDL3/SDL_filesystem.h confirms the return type. No complete mobile translation unit tested.|
|E/Animation.cpp syntax only with -IAliveLibCommon|First missing easylogging++.h. Retried adding -I../3rdParty/EasyLogging++/EasyLogging/src and -I../3rdParty/Cinder. E/stdafx.h:9 fatal error, “../AliveLibCommon/relive_config.h: No such file or directory”.|

Root UpdateConfigHeader invokes options.cmake which writes inside the source tree. No generation attempted under the read-only constraint. Missing generated input is an environment/build-order limitation, not an ARM compiler diagnostic.

## Android build and platform feasibility

The following are evaluation criteria for a generic Android host. No integration or game reconstruction is approved.

1. **Build boundary.** Pin mutually compatible JDK, Gradle wrapper, Android Gradle Plugin, SDK, NDK, CMake, Ninja and SDL artifacts after checking the selected release. Use Android externalNativeBuild with the NDK toolchain, C++17 and arm64-v8a. Choose minSdk against the pinned SDL and device requirements. Check ABI, shared runtime duplication, exported entry, native library alignment and 16 KB page compatibility. An x64 desktop CI recipe proves none of these.
2. **Process boundary.** SDL 3.4.14 SDLActivity.java expects SDL_main and defaults to libmain.so. A shared native target with matching SDL glue and activity lifecycle is required. Desktop WIN32 executable packaging, console, cwd probing, command line, crash handling, auto-splitter and desktop dialogs are not a ready Android entry. Root unconditional target setup, precompiled header reuse and config output need separate review.
3. **Can AE stand alone?** Plausible, not established. E links C, logging, GoogleTest, Cinder, SDL and warning settings, with no direct O link. No E include of AliveLibAO or AO:: use found in scoped search. C/AnimResources.cpp has combined metadata and AO constants. O references AE facilities and CMake has platform-dependent AE_LIB handling. relive/Exe.cpp directly owns both launch paths and shared symbols. Dropping O from the existing executable alone is insufficient. A future permitted link audit must check unresolved symbols, force-link and static initializer requirements, common decoder inclusion and the final map. Keep the platform contract game-neutral and separate data and save namespaces.
4. **Lifecycle and audio.** Desktop focus events alone do not model Android background, process death or surface loss. Quiesce work at a consistent boundary, release transient contacts, suspend audio safely, persist checkpoints before termination risk, reset elapsed-time baselines and recreate lost textures and streams. Test interruption during import, audio callback and video playback. Never rely on a final shutdown callback.
5. **Storage.** For independently authorized inputs, use the system document or directory picker and stream into a staged app-private location. A content URI is not a native path. Validate size, available space, normalized names, duplicates, traversal and completeness before promotion. Handle cancellation, unavailable providers and revoked access. Keep writable saves and settings separate, use atomic replacement and retain last good state. Verify cold restart, not just resume. App-private data can disappear on uninstall. No network permission, broad storage access or automatic upload.
6. **Display and input.** Inspect the selected SDL renderer driver and measure actual frame times. Handle insets, aspect ratio and touch transformation. Test multi-contact identifiers, controller hotplug, cancellation, focus loss and duplicate synthetic events. Separate timestamps from frame presentation. No A55 performance or battery measurements exist.

Reference checks — [SDL Android](https://wiki.libsdl.org/SDL3/README-android), [pinned SDLActivity](https://github.com/libsdl-org/SDL/blob/release-3.4.14/android-project/app/src/main/java/org/libsdl/app/SDLActivity.java), [pinned SDL build](https://github.com/libsdl-org/SDL/blob/release-3.4.14/CMakeLists.txt), [NDK ABI guide](https://developer.android.com/ndk/guides/abis), [page sizes](https://developer.android.com/guide/practices/page-sizes), [document access](https://developer.android.com/training/data-storage/shared/documents).

## Presentation and fidelity limits

|Objective|What the observed interface supports|Additional cost or blocker|
|---|---|---|
|Higher output resolution and filtering|OutputSize, BltBackBuffer, CreateBackBuffer and SDL nearest/linear paths|Low for scaled presentation. More output pixels cannot recover missing source detail. Verify aspect, palette edges and pixel alignment.|
|GPU sprites|Draw overloads, SetClip, SetTPage, palette calls and Upload provide a partial boundary|High. Software primitives, texture-page semantics, clipping, transparency and ordering require parity tests. A GPU final blit alone is insufficient.|
|HD replacements|Upload knows rectangles and bit depth|High. No general stable asset identity, pivot, variant or rights metadata in that API. Requires separately authorized art.|
|Layers and parallax|FG1 and screen passes show existing order|Medium to high. Existing occlusion order does not supply depth, disoccluded pixels or complete layers.|
|Lighting and shadows|Possible compositing stage for independent presentation|High for accurate results. Materials, light placement, normals, occluders and receiving surfaces are missing.|
|Particles|Additional purely visual pass feasible|Medium. Isolate random state, lifetime and performance budget. No gameplay side effects.|
|2.5D|A renderer can present additional geometry|Very high. No general geometry, rigging, depth or hidden surfaces supplied. Stop at a cost review before any scene reconstruction.|

E/Animation.cpp has actor-specific callback arrays, DecodeCommon, Invoke_CallBacks_40B7A0 and UploadTexture. Frame processing can execute logic. Calling it again to draw an extra frame risks double events. E/Game.cpp and E/PsxDisplay.cpp also interleave timing and drawing. Treat existing render methods as potentially stateful until audited.

For any authorized comparison, record a reference edition, options, clocks, input, RNG and event order. In particular options.cmake enables ORIGINAL_PS1_BEHAVIOR and ORIGINAL_GAME_FIXES by default. The intended reference edition and bug policy remain undecided. Compare state at logical boundaries, present immutable visual snapshots at independent rates, and change no simulation state during repeated presentation. Test 30/60 display rates, stalls and resume against matching traces. A first divergence in callback count, collision result, command history, camera transition or restored state blocks fidelity claims. Replay against the same engine tests consistency only. Original-reference evidence is separately required.

## Alternatives and stopping rules

Costs are relative engineering estimates. Device costs are hypotheses, not benchmarks.

|Route|Rights uncertainty|Fidelity evidence|Risk and effort|Device demand|Visual scope|Maintenance|
|---|---|---|---|---|---|---|
|A. Native R under a confirmed grant|High now|Strongest native candidate, no parity proof|High, ABI and platform work|Potentially moderate|High for 2D, costly beyond|Track upstream and local differences|
|B. Independent host around R|Host separable, same engine gate|Same ceiling as A|Medium host, high total if core changes needed|Similar to A plus boundary costs|Limited by exposed data|Cleaner platform isolation, version coupling remains|
|C. Earlier L|Lower for MIT-covered files, mixed dependencies|README documents a different behavior goal|Very high, older GL, scripting and parity gaps|Unknown, more subsystems|Flexible, substantial work|Old forks and broader dependency graph|
|D. Independent engine|Independent code still leaves content rights|No existing parity evidence|Extreme development and validation cost|Design-dependent|Highest design freedom|Entire burden local|
|E. Licensed emulator with supported lawful edition|Conditional on emulator, software, media and any firmware terms|Potentially strongest for the same edition, accuracy untested|Low to medium if supported|Potentially higher CPU, latency and battery|Mostly scaling and filters|External compatibility dependency|

**Primary for the native objective — A, conditional only.** B is useful as an isolated platform experiment but cannot remove source or rights blockers. **Fallback for the personal playback objective — E**, only after verifying a specific supported edition and terms. No particular emulator, firmware or game entitlement was validated. If E cannot be cleared, stop. Do not default to C or D.

Reconsider the native route if rights remain unavailable, if a representative fidelity comparison implies replacing most simulation systems, or if layout fixes require redesigning most live objects. Drop modernization independently if it depends on recreating extensive artwork or geometry. Absence of a measured ARM failure does not justify months of work.

## Minimum proof and next decision

**Recommended next task after review — ABE-01B, rights and edition decision only.** Check existing public grants, edition terms and documented supported playback options without contacting anyone. Record permitted acts and exclusions separately for engine, dependencies, data and playback. If unresolved, keep integration closed. This has higher decision value than building a shell first.

**Optional later ABE-02A**, separately authorized, independent platform proof only. Use original geometric shapes, synthetic input, a test tone and generated records. No engine, game data, downloaded content or network permission. Require a verified ARM64 shared library and hardware driver, identical logical state hashes at 30/60 presentation FPS, no duplicate or stuck input, interruption-safe audio, canceled import safety and exact save recovery after process restart. Record device, OS, selected versions, frame-time distribution and failure logs. A pass establishes platform viability only.

**Remaining gates** include confirmed rights, Android toolchain and transitive dependency closure, standalone linkability, target layouts and alignment, representative permitted reference fixtures, save compatibility, timing and cinematic sync, and on-device validation. No implementation started. No change to main or issue status.
