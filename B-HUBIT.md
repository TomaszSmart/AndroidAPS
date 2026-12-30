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
4. Uploads it to Google Drive (secret `GDRIVE_OAUTH2`), into a folder per version:
   `AAPS/fork-builds/<version> <branch name with spaces>`, for example
   `AAPS/fork-builds/4.0.2 native trend arrow`. A build of an official tag (`sourceTag`) goes to
   `<tag> oficjalny z moim kluczem`. The workflow creates the folder when it does not exist. The file
   name carries the variant, the branch name, the date and the commit.
   - The workflow probably sees only the folders it created itself (its Google sign-in seems to
     have access only to its own files: there are two `AAPS/fork-builds` folders on the Drive).
     A folder made by hand with the same name may not be used, and the workflow would make its own
     one next to it. Let the workflow create the folders.
   - The Claude Google Drive connector cannot move or delete files that the workflow uploaded.
     Tidy up such files in Drive by hand.
   - Start builds of the same version one after the other, not at the same moment: two builds that
     both find no folder can each create one.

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

**2026-12-29 – update to 4.0.2**
- `master` synced to official `4.0.2` (`0ea8a1a`, merge commit, no conflicts).
- `master` merged into `native-trend-arrow` (no conflicts). `TrendCalculatorImpl.kt` and its test
  are the same in official 4.0.1 and 4.0.2, so the arrow change was taken over as it was. The
  database version is still 36, so going from 4.0.1 to 4.0.2 keeps the history.
- Trend arrow tests passed on the merged 4.0.2 code.
- Workflow: the APK now goes into a folder per version on Drive (see above). The first two 4.0.2
  builds were stopped so that they would not upload to the old place; only the watch APK
  `AAPS-wear-fullRelease-native-trend-arrow-20261229-00f4671.apk` was already in
  `AAPS/fork-builds` and is the same code as the new one (it can be deleted by hand).
- Signed 4.0.2 builds in `AAPS/fork-builds/4.0.2 native trend arrow`, all from
  `native-trend-arrow` commit `339ce71`:
  - `AAPS-fullRelease-native-trend-arrow-20261229-339ce71.apk` (phone)
  - `AAPS-wear-fullRelease-native-trend-arrow-20261229-339ce71.apk` (watch)
  - `AAPS-aapsclientRelease-native-trend-arrow-20261229-339ce71.apk` (tablet)
- What 4.0.2 changes for this setup (release notes): the master phone only uploads to Nightscout
  and takes nothing back from it; AAPSClient changes reach the master only through client control
  (pair the client, switch on "Allow client control" on the master); Nightscout 15.0.9 is the
  oldest supported version.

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

- `dev` and `dev-trend-arrow` are behind official `dev` (not synced since 2026-12-01). Sync when
  needed.
- After the 4.0.2 install: check that the tablet and both iOS AAPSClients are paired with the master
  for client control. An iOS client built in `b-hubit/AndroidAPS` from older code may not be able to
  send changes to a 4.0.2 master.
- Feature request in the official repo, opened by the user on 2026-12-30:
  [#5918](https://github.com/nightscout/AndroidAPS/issues/5918) – automation condition "Workday"
  (public holidays per country + own days off), modelled on the Home Assistant Workday helper.
  Idea only, no code (no AI pull requests to nightscout). If the maintainers hesitate about holiday
  data per country, the smaller first step is a list of own days off (dates and date ranges).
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
