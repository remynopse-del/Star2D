# Starlink packaging and sample-format audit

Audit target: `remynopse-del/Star2D`, branch `starlink/bootstrap`.

## Confirmed repository conventions

- `tools/ci/make_game.py` documents that a Star2D project is a directory packaged into an encrypted ZIP, and that scene code is compiled by running the project in the Star2D editor. The generated `dex/scenes.dex` is included in the exported APK.
- The script reads orientation from the first sorted non-private JSON file in `configs/`, using its `or` field (`portrait` maps to portrait; otherwise landscape).
- The package process takes the generated runtime template from `app/src/main/assets/files/template.zip`, uses `app/src/main/assets/java/manifest.xml`, and adds project data under `assets/project.zip`.
- The repository has focused Java source-level test fixtures under `tools/behaviors_test/` and `tools/blocks_test/`; animation test sources are under `tools/anim_test/`.
- The current workflow file `.github/workflows/build-template.yml` is scoped to `master` and commits generated template assets to `master`. It must not be manually dispatched for routine Starlink branch testing without changing its ref behavior.

## Packaging risks requiring remediation before production use

1. **Non-reproducible version marker:** `make_game.py` writes `assets/version` from Python's process-randomized `hash()` plus elapsed-time data. This makes equivalent builds produce different markers and complicates reproducibility. Replace with an explicit deterministic project/build version or content digest.
2. **Network dependency without integrity pin:** the script downloads `kxml2-2.3.0.jar` from Maven Central at build time without a committed checksum verification. Pin the expected SHA-256 and fail closed on mismatch; ideally use a verified dependency cache.
3. **Signing fallback:** when no keystore is provided, the script generates a new local keystore. That may be acceptable for local debug/test builds but is unsuitable for stable update identity or release automation. Separate debug/test and release modes; release mode must require a supplied protected keystore and must never silently generate one.
4. **Argument validation:** validate version code, package ID, app label, keystore presence, alias and passwords before doing work; avoid leaking secrets in subprocess output.
5. **Archive safety:** validate project archive paths and reject symlinks, path traversal, duplicate normalized names and unreasonable file counts/sizes before packaging; test ZIP output against the same policy.
6. **Temporary cleanup:** the script creates a temporary build directory but does not explicitly clean it on success/failure. Use a managed temporary-directory context and cleanup tests.
7. **Icon conversion:** the current first matching PNG/JPG/JPEG is copied to a drawable path named `icon.jpg` without explicit format conversion or density handling. Validate input and generate correctly encoded Android icon resources.
8. **Ads configuration:** test disabled, test-mode and production-ID branches with manifest fixtures; ensure test application IDs cannot accidentally ship in production builds.

## Recommended test plan

- Unit tests for project config parsing, orientation, package/application ID validation and version metadata.
- Archive tests for path traversal, symlink entries, duplicate names, large files and excluded directories.
- Manifest tests for placeholders, permissions, app label, orientation and ad markers.
- APK smoke tests: ZIP integrity, package metadata, ABI list, DEX presence, zipalign, apksigner verification and stable signing certificate.
- Reproducibility test: same source and pinned dependencies should yield identical normalized contents and build metadata.
- Device test: install, launch, render, touch, audio, pause/resume, storage and update-over-install on actual Android hardware.

## Starlink decision

Do not rewrite the Star2D exporter yet. First build a minimal known-good Star2D project using the editor's own project format, then add isolated regression fixtures for each issue above. Keep release signing and any distribution secrets out of this repository and CI logs. Do not treat source inspection as a passing build or device test.
