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
