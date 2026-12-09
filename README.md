# Abe — Android engine modernization

Unofficial, non-affiliated research and development project. Initial target: a native Android engine compatible with legally obtained Oddworld: Abe's Exoddus game data, followed by Abe's Oddysee. The project is intended for personal use; this public repository contains only material authorized for publication. No playable release exists yet.

## Requirements

- Preserve original story, progression, puzzles, secrets, character behavior, timing, physics, dialogue, endings and save semantics.
- Modernize presentation and touch controls without changing gameplay. Retain an original-visual reference mode when feasible.
- Offline operation; no advertising, accounts, analytics, telemetry, purchases or mandatory network access.
- Game data must be supplied locally by the user. Never commit or distribute original game binaries, assets, music, voices, movies, level data, extracted resources, unauthorized derivative assets, credentials or signing keys.
- No third-party source import until applicable licenses and permissions are established. Public availability alone is not permission to redistribute.
- No affiliation with Oddworld Inhabitants or AliveTeam is implied.

## Proposed architecture (not yet validated)

C++ core, SDL3 Android platform layer, Android NDK/CMake/Gradle; ARM64-first. Preserve gameplay timing independently of presentation frame rate. Evaluate a hardware-accelerated 2D renderer and extensible visual replacement layer before selecting a 2.5D implementation. Preserve original coordinates, collision geometry and animation events. Do not select a separate game engine without technical evidence.

Candidate upstream: https://github.com/AliveTeam/alive_reversing — its README describes prospective licensing; permission to republish its code has not been established. Treat this as a gate. Evaluate alternatives if unresolved.

## Roadmap

| Task | Scope | Status |
| --- | --- | --- |
| ABE-01 | Upstream license, architecture and ARM64/Android feasibility study | Open |
| ABE-02 | Minimal native Android bootstrap and baseline port, subject to licensing | Planned |
| ABE-03 | Touch controls, controller mapping, lifecycle and saves | Planned |
| ABE-04 | User-provided local resource import and validation | Planned |
| ABE-05 | Hardware-accelerated renderer and visual parity | Planned |
| ABE-06 | High-resolution replacement resource pipeline | Planned |
| ABE-07 | Lighting, parallax, particles and scalable quality | Planned |
| ABE-08 | One complete representative scene; device and parity validation | Planned |
| ABE-09 | Evaluate 2.5D characters and environment without altering mechanics | Planned |
| ABE-10 | Incremental scene modernization and original campaign coverage | Planned |

## Development policy

Small scoped tasks, separate feature branches for implementation, reviewed changes, pinned dependencies and focused tests. No automatic full build on every commit; manually dispatched CI at verified milestones. No automatic APK release or publication. Validate on ARM64 Android hardware (initial target: Galaxy A55); 60 FPS is a target, not a verified capability. Test original behavior using deterministic input replay where feasible.

No license is asserted for third-party material. A license for original contributions will be selected explicitly by the repository owner.
