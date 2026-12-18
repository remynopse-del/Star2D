# Starlink fork inventory and implementation status

Checked against the connected GitHub account `remynopse-del` on 2026-12-18.

## Forks confirmed

The account inventory now contains 48 repositories. All five additional Starlink repositories are present as actual GitHub forks, not merely links:

| Account fork | Upstream parent | Default branch | Compared status |
|---|---|---|---|
| [remynopse-del/Love2Droid](https://github.com/remynopse-del/Love2Droid) | `wsdx233/Love2Droid` | `main` | Identical at check |
| [remynopse-del/love-android](https://github.com/remynopse-del/love-android) | `love2d/love-android` | `main` | Identical at check |
| [remynopse-del/GDevelop](https://github.com/remynopse-del/GDevelop) | `4ian/GDevelop` | `master` | Identical at check |
| [remynopse-del/GDevelop-examples](https://github.com/GDevelopApp/GDevelop-examples) | `GDevelopApp/GDevelop-examples` | `main` | Identical at check |
| [remynopse-del/Pixelorama](https://github.com/Orama-Interactive/Pixelorama) | `master` | `master` | Identical at check |

Each fork was confirmed through GitHub repository metadata (`fork=true`, parent and source fields). GitHub compare endpoints reported `status=identical`, `ahead_by=0`, `behind_by=0`, and `total_commits=0` for all five at the time of this audit.

Existing Star2D and Godot repositories remain the primary existing foundations; they were not re-forked.

## New implementation branch

A Starlink demo branch was created on the Love2Droid fork:

- Branch: `starlink/demo-vertical-slice`
- [Open branch](https://github.com/remynopse-del/Love2Droid/tree/starlink/demo-vertical-slice)
- [Game source](https://github.com/remynopse-del/Love2Droid/blob/starlink/demo-vertical-slice/examples/starlink-touch-demo/main.lua)
- [Project configuration](https://github.com/remynopse-del/Love2Droid/blob/starlink/demo-vertical-slice/examples/starlink-touch-demo/conf.lua)
- [Import and verification notes](https://github.com/remynopse-del/Love2Droid/blob/starlink/demo-vertical-slice/examples/starlink-touch-demo/README.md)

The sample is a portrait-first LÖVE 12.0 touch game: steer a player, collect orbs, avoid barriers, score, pause, time out and restart. It uses source-only Lua and no external assets.

## Latest validation and Android packaging work

Updated 2026-12-18:

### Love2Droid prototype

- Added a headless Lua regression suite at `examples/starlink-touch-demo/tests/test_game.lua`.
- CI now validates Lua syntax, runs the gameplay regression suite, packages the game as a `.love` archive, and uploads the artifact.
- Latest successful run: [GitHub Actions run 50297570226](https://github.com/remynopse-del/Love2Droid/actions/runs/50297570226).
- Covered checks: score persistence, pause/timer behaviour, saved-score loading, and obstacle collision recovery.
- The latest verified `.love` artifact was downloaded and its ZIP contents inspected. It contains root-level `conf.lua` and `main.lua`.
- [Downloadable game package workflow](https://github.com/remynopse-del/Love2Droid/actions/runs/50297249710).

### Android APK packaging branch

A separate implementation branch now exists on the `love-android` fork:

- [starlink/android-apk](https://github.com/remynopse-del/love-android/tree/starlink/android-apk)
- Embedded source: `app/src/embed/assets/main.lua` and `conf.lua`.
- Prototype app ID: `org.starlink.touchrunner`.
- Display name: `Starlink Touch Runner`; portrait orientation; version `0.1.0`.
- CI workflow was extended to request `assembleEmbedNoRecordRelease` and upload the unsigned APK artifact.

The fork's Actions API currently shows no workflow runs for this branch, so an APK build is **not yet confirmed**. The connected GitHub tools do not expose a workflow-dispatch action. If the branch remains without a run, enable Actions for the fork in GitHub and rerun the workflow.

### Current Android toolchain audit

The checked-in `love-android` Gradle configuration currently pins Gradle 9.6.0, Android Gradle Plugin 9.5.0, compile/target SDK 37, min SDK 24, NDK 30.0.16248370, CMake 3.21+, and ABIs `armeabi-v7a`, `arm64-v8a`, and `x86_64`. Upstream CI uses Java 17 and recursive submodules.

**Upstream README discrepancy:** its quick-start still lists SDK API 34 and NDK 26.1.10909125. The checked-in Gradle configuration and CI workflow are newer; use those as the current source of truth pending an upstream README correction.

### Remaining physical-device gates

- Launch the `.love` package in Love2Droid and test on Android.
- Obtain a successful embedded APK CI build, then inspect package metadata, signing state, permissions and ABIs.
- Install and playtest the APK on a physical device, including pause/resume lifecycle and saved-score persistence.
- Add sound and sprite animation after runtime stability is confirmed.
- Continue separate compatibility evaluation of GDevelop, GDevelop examples and Pixelorama; do not mix their project formats into the LÖVE pipeline.

## Remaining gates

- Import the already syntax- and regression-tested sample into Love2Droid.
- Playtest touch coordinates, movement, collision, pause and restart on a physical Android device.
- Export and install a game APK; verify package metadata, signature and ABI coverage.
- Compare all five forks again before merging upstream changes; do not auto-sync or merge blindly.
- Evaluate LÖVE Android packaging, GDevelop and Pixelorama independently; their source trees and build systems are not interchangeable.

No build, CI run or physical-device test is claimed by this inventory update.
