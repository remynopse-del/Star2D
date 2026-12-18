# Project Starlink

Phone-first Android Game Development & APK Studio.

## Mission

Build, test, debug, and package 2D and 3D Android games from an Android phone, prioritizing free and open-source components. Keep the upstream Star2D engine intact; Starlink work is isolated on the `starlink/bootstrap` branch until reviewed.

## Existing foundations

- **Star2D** (`star4droid/Star2D`): primary on-device 2D editor/runtime and APK export foundation. This account already has a fork at `remynopse-del/Star2D`.
- **Godot**: already present in the account; evaluate as a secondary engine for broader 2D/3D genres.
- **LÖVE Android** (`love2d/love-android`): alternative Lua packaging/runtime, not a replacement for Star2D.
- **Love2Droid** (`wsdx233/Love2Droid`): promising on-device Lua IDE/runtime; verify releases, build reproducibility, permissions and device compatibility before adopting.
- **GDevelop** (`4ian/GDevelop`) and its examples: evaluate as a visual event-based authoring option; do not assume its desktop/web workflows are fully phone-native.
- **Pixelorama** (`Orama-Interactive/Pixelorama`): asset-authoring candidate; assess touch usability and Android support before integration.
- Defold, libGDX, Cocos2d-x and Sketchware Pro remain optional research candidates, not immediate dependencies.

## Architecture principles

1. Prefer a modular toolchain over merging unrelated engines.
2. Star2D is the first on-device authoring and export path.
3. Treat Godot, LÖVE, GDevelop and Defold as separate engine backends/adapters.
4. Keep game projects portable and source-controlled; do not lock user projects to one editor.
5. Keep signing keys, passwords, tokens and provider credentials out of source control.
6. Build reproducibly in CI where possible; verify final APKs on physical Android hardware.
7. Respect each upstream project's license, attribution and asset provenance.

## Milestones

### M0 — Baseline and compatibility
- Record upstream commit, branch, license and current build instructions.
- Verify Android SDK/NDK/JDK/Gradle requirements against upstream.
- Inspect CI workflows, tests, known issues and release artifacts.
- Establish a device test checklist for install, launch, touch input, orientation, storage, audio, rendering and APK export.
- Keep this branch isolated; do not modify upstream engine behavior until a reproducible issue is found.

### M1 — First vertical slice
- Create a minimal 2D sample: title screen, player movement, collision, one level, pause/restart and save data.
- Export a debug APK from the phone.
- Install and test on a physical Android device.
- Record build logs, APK metadata, crashes and performance observations.

### M2 — Asset and gameplay toolkit
- Sprite sheets, animation, tilemaps, fonts, audio, particles and reusable UI.
- Reusable platformer, top-down RPG, arcade and survival templates.
- Validate asset licenses and include attribution manifests.

### M3 — Build and release pipeline
- CI checks for formatting, unit tests and build tasks.
- APK/AAB artifact generation where supported.
- Separate debug and release signing; release credentials only in protected secrets.
- Verify package ID, version, ABI coverage, permissions and signature.

### M4 — AI-assisted development
- Generate scripts and content from explicit project specifications.
- Diagnose compiler/runtime errors from logs.
- Require diff review and tests before accepting generated changes.
- Never execute untrusted project scripts as if they were sandboxed.

### M5 — Multi-engine expansion
- Add optional Godot/LÖVE/GDevelop workflows only after the Star2D vertical slice is stable.
- Define a portable project manifest for engine, version, assets, build settings and test results.

## Definition of done for the first vertical slice

- Project opens in the chosen phone editor.
- Game can be played without network access after assets are present.
- APK installs and launches on the target device.
- Touch input, audio, rendering and orientation work.
- No crash during a 10-minute smoke test.
- Build instructions and test evidence are documented.
- No secrets or unlicensed assets are committed.

## Immediate next actions

1. Inspect Star2D build workflows and test coverage.
2. Compare the current fork against upstream and identify local divergence.
3. Audit Android compatibility and release signing behavior.
4. Build the smallest sample game before changing engine internals.
5. Evaluate Love2Droid and LÖVE Android as independent alternatives.
