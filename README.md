# Supremacy Reborn

A modernized C++20 refactoring of the legacy 2018 CS:GO codebase, reorganized into clean modular subsystems for educational research and legacy build preservation.

---

## Original Project Background & Notes

> *The following is preserved from the original Supremacy release:*
>
> Supremacy Counter-Strike: Global Offensive cheat, originally by [interwebz.cc](https://interwebz.cc/). Good for learning, everything is commented. Open Source.
>
> Since the source has been going around awhile, and people thinking they're cool because they have this source I decided to release it. It's 90% a skeet paste, and the source should be good for people to learn from.
>
> Another thing is, people were literally trying to sell this source, and sell cheats based from this. If you do that, you're basically scamming people, don't do that, thanks.
>
> NOTE: Compile in Release x86 -- some morons need this information.
>
> The cheat was mainly composed of getting skeet users to dump the cheat modules, and then reversing the cheat(skeet), and implementing their functions into Supremacy. The menu was designed to make esoterik mad, and ultimately ending up cracking the cheat due to lack of modern security.

---

## Project Structure

The project has been organized into modular subsystems:

- **[`core/`](core/)**: Core client orchestration, entrypoint (`entry.cpp`), global state (`csgo.cpp`), master includes (`includes.h`), and feature implementations.
- **[`sdk/`](sdk/)**: Source Engine SDK structures, interfaces, mathematical libraries (`mathlib.h`), entity definitions, and engine memory allocators.
- **[`hooks/`](hooks/)**: Virtual Method Table (VMT) hooks, Windows procedure handlers (`wndproc.cpp`), and client/engine detours.
- **[`menu/`](menu/)**: GUI engine, interactive widgets (checkboxes, sliders, dropdowns, color pickers), and configuration system.
- **[`util/`](util/)**: Memory pattern scanning, hashing, string encryption (`xorstr.h`), and third-party libraries (`json.h`, `tinyformat.h`, `base64.h`).

## Build Requirements

- **Toolchain**: Visual Studio 2022 / 2026 Build Tools (v143 or v145 toolset)
- **Language Standard**: ISO C++20 Standard (`/std:c++20`)
- **Target Configuration**: `Release | x86` (Win32 dynamic library)
- **Windows SDK**: Windows 10 / 11 SDK (10.0+)

### Building from Command Line (MSBuild)

Run from a Developer Command Prompt or PowerShell:

```bash
msbuild supremacy_csgo.sln -p:Configuration=Release -p:Platform=x86
```

The compiled binary will be placed at:
```text
output/Release/csgocheat.dll
```

## Resolver Angle History

The existing per-player lag-record deque (up to 256 samples) now also preserves the
received network eye angles and lower-body yaw separately from the resolver-mutated
animation angles. Each new simulation record derives eye-yaw/LBY deltas and simulation
tick spacing from the previous non-dormant record.

For diagnostics, set the Source client console variable `developer 1` to print one
`anglehist` line per new enemy simulation sample. Set it back to `developer 0` to
disable the output. The logger reports network observations; it does not claim that
network eye yaw is the server's actual hitbox orientation.

The standing resolver ranks eight angle candidates using received history (eye-yaw/LBY
deltas and simulation spacing) plus per-enemy shot feedback. It uses a smoothed hit
rate and a bounded exploration term, so one early result cannot permanently lock a
candidate. The selected candidate is copied into the shot record at fire time.
Classified resolver misses update its miss count; matching `player_hurt` events
confirm hits and reverse any provisional miss for that same shot. Spread-classified
and unattributed outcomes do not train candidate scores.

The Aimbot tab now exposes three saved options:
- `adaptive resolver`: enables the log-driven standing candidate selector.
- `resolver debug (console)`: prints angle-history and candidate-selection diagnostics.
- `show angle history panel`: displays a live on-screen panel with the latest three
  received pitch/yaw/LBY samples per active enemy, their deltas, and the current
  client-side resolved angles/candidate feedback.

The panel distinguishes raw received angles from resolver-mutated animation angles.
Moving and airborne resolver paths retain their existing handling.

## Changelog & Modernization Notes

### Version 2.0
- **Modern C++20 Compliance**:
  - Upgraded compiler language standard to `/std:c++20`.
  - Replaced legacy allocator calls with `std::allocator_traits` in third-party and container utilities.
  - Resolved C++20 keyword conflicts (renamed reserved `default` identifier and `xor` namespace).
  - Fixed CRT `<cmath>` collision by renaming project math header to `mathlib.h`.
  - Enforced two-phase template lookup compliance for `CUtlVector` / `IMemAlloc`.
  - Fixed union initialization and reference-to-temporary bugs.
- **Modular Subsystem Refactoring**:
  - Migrated 145 flat source and header files into categorized subsystem folders (`core`, `sdk`, `hooks`, `menu`, `util`).
  - Preserved complete Git tracking and rename history.
  - Configured project include paths to guarantee clean resolution across all translation units.
