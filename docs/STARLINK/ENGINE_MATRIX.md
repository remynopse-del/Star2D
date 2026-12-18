# Starlink engine and tooling integration matrix

This document tracks the additional upstream repositories selected for Starlink. It does not imply that forks have been created; repository forks must be created through GitHub's fork operation, which is not exposed by the connected GitHub actions in this workspace.

## Account inventory

The linked account `remynopse-del` currently exposes 43 repositories. The following upstream repositories were not present by repository name in that inventory at the time of this check:

- `wsdx233/Love2Droid`
- `love2d/love-android`
- `4ian/GDevelop`
- `GDevelopApp/GDevelop-examples`
- `Orama-Interactive/Pixelorama`

Existing `remynopse-del/Star2D` and `remynopse-del/godot` remain excluded from duplicate fork recommendations. Name matching is not proof that no differently named equivalent exists.

## Selected repositories and intended use

| Upstream | Starlink role | Priority | Integration boundary |
|---|---|---:|---|
| [Love2Droid](https://github.com/wsdx233/Love2Droid) | Phone-first Lua/LÖVE authoring, play, debug and APK export | P1 | Keep as a separate Android app/toolchain; validate license notices, signing and project backup behavior before depending on it. |
| [LÖVE Android](https://github.com/love2d/love-android) | Lower-level Android packaging/runtime for LÖVE projects | P2 | Build reproducible game APKs from source; pin compatible LÖVE/SDK/NDK versions. |
| [GDevelop](https://github.com/4ian/GDevelop) | Event-based no-code 2D/3D and multiplayer authoring option | P2 | Evaluate web/mobile authoring and Android export separately; do not assume desktop IDE is phone-usable. |
| [GDevelop Examples](https://github.com/GDevelopApp/GDevelop-examples) | Reusable sample projects and behavior references | P2 | Import examples as learning/test fixtures; preserve their individual licenses and attributions. |
| [Pixelorama](https://github.com/Orama-Interactive/Pixelorama) | Sprite, tileset and frame-animation asset production | P3 | Treat as an asset pipeline tool, not an Android game runtime; test web/mobile viability before promising on-device use. |

## Existing foundations

- [Star2D fork](https://github.com/remynopse-del/Star2D/tree/starlink/bootstrap): primary phone-first 2D authoring/export baseline; its runtime is based on LibGDX and Box2D.
- [Godot fork](https://github.com/remynopse-del/godot): full engine alternative and future 2D/3D backend.

## Compatibility and adoption gates

1. Keep each engine/toolchain isolated; no shared Gradle, native library, or SDK version changes until tested.
2. Record upstream commit/tag, license files, third-party notices, Android minimum SDK, ABI coverage, build tool versions, and release signing behavior before adopting.
3. Never import a sample project wholesale into the Star2D runtime. Convert assets and gameplay concepts through documented, testable adapters.
4. Back up Love2Droid projects before app upgrades/uninstalls; the upstream README documents app-specific project storage and uninstall data-loss risk.
5. Treat headless tests as supplemental. Require real Android installation, launch, touch, audio, rendering, storage, orientation and export checks.
6. Do not upload signing keys, API tokens, or private project data to CI logs or generated sample projects.
7. Use a pinned, reproducible build and verify APK package metadata, ABI set, signature and SHA-256 before distribution.

## Immediate work order

- P1: inspect Star2D sample project formats and build a first small playable 2D vertical slice.
- P1: evaluate Love2Droid's latest release and source/build/test instructions; create a small Lua sample only after its project format is confirmed.
- P2: inspect LÖVE Android's pinned submodules and packaging tasks; prepare a minimal `main.lua` APK fixture.
- P2: classify GDevelop editor/runtime/export dependencies and test whether a browser workflow is practical on Android.
- P2: catalogue GDevelop examples by genre and license.
- P3: test Pixelorama's web build and asset export formats; retain Godot as the known desktop-oriented source dependency unless Android usability is proven.

## Current status

No new forks have been created by this workflow. The available GitHub connection supports repository inspection and branch/file writes, but exposes no fork-creation action. The links above are the upstream repositories; use each repository's GitHub **Fork** action to create the account-owned fork. No APK build or physical-device test has been performed by this documentation update.
