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
| [remynopse-del/Pixelorama](https://github.com/remynopse-del/Pixelorama) | `Orama-Interactive/Pixelorama` | `master` | Identical at check |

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

## Remaining gates

- Run Lua syntax validation and import the sample into Love2Droid.
- Playtest touch coordinates, movement, collision, pause and restart on a physical Android device.
- Export and install a game APK; verify package metadata, signature and ABI coverage.
- Compare all five forks again before merging upstream changes; do not auto-sync or merge blindly.
- Evaluate LÖVE Android packaging, GDevelop and Pixelorama independently; their source trees and build systems are not interchangeable.

No build, CI run or physical-device test is claimed by this inventory update.
