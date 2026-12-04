# TomaszSmart/AndroidAPS – notes for this fork

*Polska wersja: [B-HUBIT.pl.md](B-HUBIT.pl.md)*

This is Tomasz's personal fork of [nightscout/AndroidAPS](https://github.com/nightscout/AndroidAPS).
It builds the **Android AAPS (full, master phone)** that his son uses, **signed with Tomasz's own
key**, with one change: AAPS shows the **CGM's own trend arrow** (Dexcom G7) instead of the arrow it
calculates. The iOS AAPSClient work lives in a different fork: `b-hubit/AndroidAPS`.

`CLAUDE.md` in this repository belongs to the official project (written for its developers'
Windows and Mac machines). This file is the part about the fork.

## Branches

| Branch | What it is | Build |
|---|---|---|
| `master` | Official `master` + the build workflow. Keep it in sync with **Sync fork**. | by hand |
| `dev` | Official `dev` + the build workflow. Keep it in sync with **Sync fork**. | by hand |
| `native-trend-arrow` | **The everyday build.** Latest official release + the trend arrow change + the workflow. | **on every push** |
| `dev-trend-arrow` | Official `dev` + the trend arrow. Only for testing a feature before its release. | by hand (`Run workflow`, branch `dev-trend-arrow`) |

Only `native-trend-arrow` builds on push: it is the only branch in the workflow's `push:` list.
Every other branch is built with **Actions → Build signed AAPS (fork) → Run workflow**, after you
choose the branch.

To bring `dev-trend-arrow` up to date: **Sync fork** on `dev`, then merge `dev` into
`dev-trend-arrow`. Do not merge `native-trend-arrow` into it: that branch carries release commits
(version number) that are not in `dev`.

The trend arrow change is two commits in `TrendCalculatorImpl.kt` (and its tests):
"Show the CGM source's trend arrow when current" and "Show the source arrow before bucketed data
exists". If the source sent an arrow for the newest reading, AAPS uses it; if not (or it is old),
AAPS calculates the arrow as before.

## The build workflow: "Build signed AAPS (fork)"

File: `.github/workflows/build-signed-fork.yml`.

1. Runs the trend arrow tests.
2. Builds the APK (`fullRelease` by default; `aapsclientRelease` can be chosen), or the Wear OS app
   (`module: wear`).
3. Signs it with the key from the repository secrets `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`,
   `KEY_ALIAS`, `KEY_PASSWORD`.
4. Uploads it to Google Drive, folder `AAPS/fork-builds` (secret `GDRIVE_OAUTH2`). The file name
   carries the variant and the branch name.

`sourceTag` builds an official tag (for example `4.0.1`) unchanged, only signed with this key.

## How to move to a new official release

1. **Sync fork** on `master`.
2. Merge `master` into `native-trend-arrow` (a pull request in this repository is enough). Conflicts
   can only come from `TrendCalculatorImpl.kt` or the workflow.
3. The push starts the build; the APK appears on Google Drive.
4. Before installing: export the settings in AAPS. Only install a version that is **not older** than
   the one on the phone – a lower database version deletes the AAPS history.

## Installing a dev build

A version with letters or `-dev` in it (for example `4.0.2-dev-a`) runs **open loop only** (no
closed loop, no SMB). To allow the closed loop, create an empty file named `engineering_mode` in the
`extra` folder of the AAPS folder on the phone and restart AAPS. Releases (`4.0.1`) do not need it.

## Rules

- Never commit the keystore or its passwords; they are only in the repository secrets.
- Commits are authored by Tomasz Biszczak, with a `Co-Authored-By: Claude` trailer when Claude
  wrote them.
- **No pull requests to nightscout/AndroidAPS from AI work** – the official CONTRIBUTING.md forbids
  AI-made PRs. Problems are reported as **issues**, and the issue says that AI helped.
- A workflow started by `push` runs in every repository the branch reaches. Do not push these
  branches to other repositories (it happened once with `b-hubit/AndroidAPS`).
- Documentation: English by default, with a Polish copy (`X.md` + `X.pl.md`).

## For a new Claude session

Read this file first. Tomasz moved his Claude account in December 2026, so earlier chats are not
available; this file is the record of what was done and decided. Write to Tomasz in Polish.

### Devices

- Main AAPS (full, master phone, closed loop): Samsung S21 FE – built from `native-trend-arrow`.
- AAPSClient on an Android tablet – built from `native-trend-arrow` (`aapsclientRelease`).
- Wear OS app – built from `native-trend-arrow` (`module: wear`).
- Two AAPSClient installs on iOS – built in `b-hubit/AndroidAPS`, not here.

### Log

**2026-12-01**
- `master` synced to official `4.0.1`, `dev` synced to official `4.0.2-dev-a` (merge commits, no
  conflicts; they differ from the official branches only by the workflow, and `master` also by these
  notes).
- `dev-trend-arrow` rebuilt: current official `dev` + the two trend arrow commits + these notes
  (before, it was the same commit as `dev`, without the arrow).
- Branch table corrected: only `native-trend-arrow` builds on push.
- Signed 4.0.1 builds on Google Drive `AAPS/fork-builds`, all from `native-trend-arrow`:
  - `AAPS-fullRelease-native-trend-arrow-20261201-da65ad4.apk` (phone; code identical to `895a154`)
  - `AAPS-wear-fullRelease-native-trend-arrow-20261201-895a154.apk` (watch)
  - `AAPS-aapsclientRelease-native-trend-arrow-20261201-895a154.apk` (tablet)
- Cross-check of the trend arrow change against the official app (result: **display only**):
  - `TrendCalculator` is used in 5 places, all display: overview (BG circle, trend text, dialog
    status bar), home screen widgets, the persistent notification, data sent to the watch.
  - Not used by the loop/APS, SMB, automations, SMS, Nightscout upload, Garmin, Tizen or
    OpenHumans (those use glucose deltas or the stored reading's own arrow).
  - Nothing is written: it reads a locked copy of the readings (`getBgReadingsDataTableCopy`).
  - Official `TrendCalculatorImplTest` cases are unchanged (4 tests added, none removed) and pass.
  - Deliberate differences from official: with a smoothing plugin on, the value shown is smoothed
    but the arrow is the raw Dexcom arrow (official 4.0.0 always calculates from bucketed data –
    upstream commit `97495eb3f0`); with fewer than 3 readings the source arrow is shown where the
    official app shows none. "NOT COMPUTABLE" from the sensor maps to `NONE`, so AAPS calculates.

### Open points

- `dev` is behind official `dev` again (21 commits on 2026-12-04). Sync when needed.
- `TrendCalculatorImpl.kt` is in `commonMain` but uses `System.currentTimeMillis()` (JVM only).
  Android builds are fine; it will not compile for iOS. Change it (use the project's clock) before
  porting the arrow to the iOS AAPSClient in `b-hubit/AndroidAPS`.
- The full official unit suite (`unit-tests.yml`) has not been run in this fork: its job only runs
  here when the repository variable `RUN_CI` is `true`, which would also run it on every push to
  `master`/`dev`. Not set – Tomasz has to decide.

### Working notes

- Maven Central sometimes answers HTTP 429 in the test job. It is not a code error: re-run only the
  failed job (`gh run rerun <id> --failed`); the APK is not rebuilt.
- A full clone is large. `git clone --filter=blob:none` (history without file contents) is enough
  for syncing; `git merge-tree --write-tree` + `git commit-tree` merges without a checkout.
- Commits that only change notes carry `[skip ci]`, so they do not start a build.
- Building and uploading: `gh workflow run build-signed-fork.yml --ref native-trend-arrow
  -f variant=fullRelease -f module=app` (or `variant=aapsclientRelease`, or `module=wear`).
