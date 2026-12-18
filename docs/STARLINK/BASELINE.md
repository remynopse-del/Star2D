# Starlink baseline audit

Audit date: 2026-12-18
Repository: `remynopse-del/Star2D`
Working branch: `starlink/bootstrap`
Upstream: `star4droid/Star2D`

## Account inventory and duplicate avoidance

The linked account returned 43 repositories. Existing game-development foundations include:
- `remynopse-del/Star2D` (fork of `star4droid/Star2D`)
- `remynopse-del/godot`

The following research candidates did not appear by repository name in that inventory:
- `wsdx233/Love2Droid`
- `love2d/love-android`
- `4ian/GDevelop`
- `GDevelopApp/GDevelop-examples`
- `Orama-Interactive/Pixelorama`
- `defold/defold`
- `libgdx/libgdx`
- `cocos2d/cocos2d-x`
- `Sketchware-Pro/Sketchware-Pro`

This is a name-based inventory check, not proof that no differently named fork or equivalent project exists. The GitHub connector available in this session supports repository listing, search and read operations, but does not expose a fork-creation operation. No new forks were created.

## Star2D repository facts

- The account repository is a public fork of `star4droid/Star2D`.
- Default branch: `master`.
- Audited master commit: `465462f94b046cc523e66ae22bdf2bb3222ac199`.
- License reported by GitHub: Apache-2.0.
- App module: `app/`; game runtime/template module: `template/`.
- App Gradle configuration: compile SDK 36, min SDK 24, target SDK 36, Java source/target 21, Gradle wrapper 9.2.1.
- Native build is configured through CMake; the existing APK workflow installs NDK r28c.
- Existing template validation script: `tools/verify_template.py`.
- Template freshness/check and generation script: `tools/make_template.py`.
- The editor exports games using a generated prebuilt template; changing runtime code requires rebuilding and validating that template.

## Existing build and quality automation

Existing workflows include:
- `.github/workflows/android-build.yml`: manually dispatched release APK build.
- `.github/workflows/build-aab.yml`: manually dispatched APK/AAB release workflow with optional distribution integrations.
- `.github/workflows/build-template.yml`: template generation.
- `.github/workflows/build-desktop.yml` and `build-worldbuilder.yml`, plus other project workflows.

Existing documentation describes a CI game packaging path in `tools/ci/make_game.py`, and template verification checks APK structure, manifest, dex, native libraries, runtime classes and template/source hash.

## Risks and follow-up checks

1. **Unit tests are disabled in the app Gradle configuration.** Do not treat a successful Gradle build as adequate functional coverage. Add focused tests or executable verification tasks where practical.
2. **Release signing must be verified.** The Gradle release signing configuration falls back to the debug signing configuration when a keystore file is absent. The AAB workflow reports a debug signature as a warning. Starlink release automation must fail closed if a production signing key is absent or invalid.
3. **The AAB workflow depends on repository secrets and external distribution configuration.** Do not run a store upload or release publishing step as part of ordinary validation.
4. **Physical-device behavior is not established by CI.** Confirm install, launch, rendering, touch, audio, storage, orientation, ABI compatibility and exported-game behavior on the target Android phone.
5. **Template artifacts are generated.** Never hand-edit generated template ZIPs or manifests; use the documented build and verification scripts.
6. **Upstream and fork drift is not yet measured.** Compare branch histories and changed files before making engine changes or proposing upstream PRs.
7. **No fork operation is available through the connected GitHub toolset in this session.** Use the official GitHub fork pages for additional candidate repositories; no duplicate forks were attempted.

## Candidate evaluation notes

- **Love2Droid**: most directly aligned alternative phone-based Lua authoring/runtime/export workflow. Requires hands-on verification of release APK, offline setup, permissions, signing and target-device behavior.
- **LÖVE Android**: packaging/runtime foundation; upstream build instructions require JDK, Android SDK, NDK and CMake, so it is not a turnkey phone-only authoring IDE.
- **GDevelop**: strong visual event-based game authoring, but evaluate phone usability and packaging constraints before selecting it as a phone-first dependency.
- **GDevelop Examples**: reusable samples and learning material; evaluate individual project licenses and engine compatibility.
- **Pixelorama**: useful sprite/animation asset tool; verify whether the intended workflow is practical on a phone.
- **Defold, libGDX, Cocos2d-x**: capable engine/framework alternatives, but their editor/build workflows are not the first choice for an Android-only development environment.
- **Sketchware Pro**: native Android app builder; potentially useful for companion tools, but not a core game engine.

## Next technical milestone

Create and validate one tiny Star2D 2D sample game before touching engine internals. The sample should include a title screen, touch movement, collision, one level, pause/restart and save/load. Export a debug APK, install it on physical hardware, run a ten-minute smoke test, and record results. Only then expand the engine or add more backends.
