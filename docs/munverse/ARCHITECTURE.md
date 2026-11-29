# Architecture and implementation handoff

## Objective
Build a branded, cross-platform multimedia publication runtime based on Thorium, while preserving standard EPUB interoperability and accessibility. Aurora Helada is the reference project; use synthetic substitutes in this public repository.

## Design
- Retain Electron main, preload, renderer boundaries and upstream security model. Do not expose Node.js or arbitrary filesystem access to publication scripts.
- Introduce project-owned modules under src/munverse only where appropriate to those boundaries; use projects/munverse-builder for standalone tooling and test/munverse for synthetic test coverage. No production code directories are claimed to exist yet.
- Reader extensions: audiovisual overlays, persistent language selection across manual and automatic navigation, Songletter synchronized lyrics/audio, MusicXML rendering, tablatures, MIDI, accessible alternate Braille resources. Feature-detect and preserve standard EPUB fallback.
- Publication package: versioned JSON manifest identifying publications, relative resource paths, SHA-256 checksums, media types, languages, accessibility alternatives and entrypoint. Reject traversal, absolute paths, symlinks escaping the root, invalid hashes and unsupported schema versions.
- Runtime modes: installed (OS app data), portable (explicit writable media profile with safe fallback), read-only media (local user data; never write to DVD). Launch only supported local publication resources; do not run code supplied by a package.
- Distribution: separate native binaries by OS and architecture; Windows portable EXE, macOS signed/notarized app, Linux AppImage, USB and optical data layouts. Browser and mobile are later independent targets, not Electron binaries.
- Privacy: local-only by default, no third-party analytics or auto-publishing; explicit network consent. No production LCP keys or unsupported DRM bypass.
- Licensing: preserve all upstream notices; audit bundled dependencies, fonts, score engines and codecs before shipping.

## Milestones and gates
| Stage | Exit evidence |
|---|---|
| M0 | Source baseline, branch, dependency ledger, handoff and test plan committed |
| M1 | Stock Thorium dependency install, build, smoke test and recorded OS/toolchain/commit |
| M2 | Branded application identity, icons, strings, app data isolation and no unintended upstream telemetry |
| M3 | Installed/portable/read-only runtime, deterministic package manifest and local opening |
| M4 | Synthetic EPUB audiovisual, multilingual, Songletter, notation and accessibility experiments |
| M5 | Reproducible Windows portable package plus USB and disc layouts; platform matrix |
| M6 | Aurora reference integration using authorized assets outside public source |
| M7 | Accessibility, security, offline, code signing, notarization, licenses and distribution QA |

Do not claim a milestone passed without recorded evidence. Start M1 on munverse/develop and preserve upstream source until stock build is verified.
