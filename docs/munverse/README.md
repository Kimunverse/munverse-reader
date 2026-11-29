# Munverse Reader — M0 workspace

Status: bootstrap only; no compiled Munverse release yet.

Munverse Reader is a desktop multimedia publication reader derived from EDRLab Thorium Reader. This public repository contains no production credentials, private publications or proprietary assets.

## Branch policy
- `develop`: untouched upstream tracking branch.
- `munverse/develop`: integration and coding workspace.
- `munverse/main`: create from a validated baseline later.
- Feature branches: `feature/branding`, `feature/portable-runtime`, `feature/publication-bundle`, `feature/audiovisual-epub`, `feature/multilingual-epub`, `feature/songletter`, `feature/music-notation`, `feature/accessibility`, `feature/distribution`.
- Merge upstream deliberately; never force-push or publish upstream release artifacts under Munverse identity.

## Start here
1. Read root AGENTS.md and its referenced build, run, security and boundaries skills.
2. Read [architecture and milestones](ARCHITECTURE.md), [dependency baseline](upstream-baseline.json), and [test plan](TEST-PLAN.md).
3. Establish M1: reproduce a stock upstream build before changing app code. Node >=22; npm >=12 to satisfy the current package devEngines (engines alone says >=11). Follow upstream safe dependency installation guidance. Preserve lockfiles and record tool versions.
4. Use synthetic fixtures only. Keep credentials and production material outside this public fork.
5. Do not enable upstream telemetry, release publishing, signing or proprietary LCP components. Audit outbound traffic and release configuration before distributing.

Clone:
```bash
git clone --branch munverse/develop https://github.com/Kimunverse/munverse-reader.git
cd munverse-reader
git remote add upstream https://github.com/edrlab/thorium-reader.git
git remote -v
```

License: retain upstream BSD-3-Clause LICENSE, copyright notices and applicable third-party license notices in source and binary distributions. No EDRLab endorsement implied.
