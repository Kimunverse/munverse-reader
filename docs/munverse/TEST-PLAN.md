# Verification plan

## M1 baseline
Record commit, OS, CPU architecture, Node and npm versions. Read upstream AGENTS.md and its safe dependency installation, build and run skills. Preserve both lockfiles. Run upstream type checks, lint, tests and build; record exact commands, exit codes and logs. Open synthetic reflowable EPUB, fixed-layout EPUB, PDF and audio publication; verify navigation, keyboard access, bookmarks and restart. No production accounts.

## Runtime regression
- Offline launch with network disabled; no unintended requests.
- Windows x64 first; then ARM64, macOS Intel/Apple Silicon, Linux as available.
- Read-only media simulation: no writes to package directory; state stored locally.
- Writable USB: portable state opt-in; unplug/reinsert and permission failure; safe fallback.
- Paths with spaces, Unicode and long names; malformed manifest, missing asset, bad checksum, path traversal and malicious publication scripts rejected or safely isolated.
- Standard EPUB fallback on third-party readers, persistent language across manual and auto navigation, audiovisual overlay fallback, lyrics/audio alignment, MusicXML render, Braille resource selection and assistive technology.
- Record package size, startup, media playback and accessibility behavior. Test actual optical media later; do not infer from directory simulation.
- Review third-party licenses, SBOM, signing and release permissions before public distribution.

Status: planned; no tests executed by the bootstrap.
