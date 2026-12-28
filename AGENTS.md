# Stremio Origin for Android phones: instructions for any assistant

`Tazakoc/android-phone` is the owner's fork of `stremio-origin/android-phone`, a native Stremio client for Android phones and tablets, written in C with SDL2 and GLES2. The [README](README.md) says what the app does.

## Layout

| Path | Holds |
|---|---|
| `src/core/` | Everything that draws nothing: addons, streams, library, profiles, Trakt, subtitles, updates |
| `src/ui/` | Drawing: text, images, icons, widgets |
| `src/screens/` | The screens: Home (`board.c`), library, player, settings |
| `src/phone/` | The phone's own screens, touch, downloads and casting, with its Android side in `android/` |
| `android-phone/` | The Android project. Its [README](android-phone/README.md) covers building and video |
| `tools/phone/` | Scripts for the APK and its libraries |
| `assets/i18n/` | Translations |
| `tests/<name>/run.sh` | One small test program per folder |
| `third_party/` | Other projects' code. Don't edit it |

## Branches

- Work on `feat/library-filters`. `main` only follows upstream.
- Unlike the two TV apps, this branch isn't merged with upstream every week.
- `upstream` is read-only: never push there, and open no issue or pull request there unless the owner asks.
- Keep the difference from upstream small, so that merging stays easy. Don't reformat, rename or move upstream's code, and put new logic in a file of its own when it fits.

## The sister apps

`Tazakoc/webos` (LG TVs) and `Tazakoc/androidtv` (the projector) share most of `src/` and `assets/i18n/` with this repository. Features usually start in a TV app and are brought here when the owner asks. Change only this repository unless your job names the others, and say in your report which of them need the same change.

## Text on screen

The English text is the key: `T("Auto-sync")` looks it up in `assets/i18n/<language>.<group>.json`. A text with no translation shows in English and nothing warns you. When you add or change an English text, do the same in all 27 languages, in the group its neighbours are in.

## Build and check

Windows can't compile this. Use Linux (WSL on the owner's PC). A Windows checkout has CRLF line endings, which break every script in `tools/` and `tests/`, so don't run them on `/mnt/d` directly. A copy made with `git archive HEAD` has the right ones, but only what is committed.

**Compile:** `tools/phone/build-deps.sh <abi>`, then `tools/phone/build.sh <abi>`, then `tools/phone/apk.sh debug`, where `<abi>` is `arm64-v8a` or `armeabi-v7a`. The scripts expect the Android NDK under `~/origin-build` with a Mac's folder names. This app had not been built on the owner's PC by 28-12-2026, so expect setup work, and don't claim a build you didn't make.

**Tests:** `bash tests/<name>/run.sh`. They were written for a Mac, where `cc` is clang. On Linux, put a script named `cc` first in `PATH` that runs `<zig> cc -fno-sanitize=undefined "$@"`. With that, these passed on 28-12-2026: addonq, audorig, forced, lanfile, metarescue, resample, scrobble, ssreq, supcard (without its text fitting), traktrows, traktwatch, waitlines. The others need a Mac build, a file to work on, or libraries that aren't installed there. Report those as not run, never as passed.

A change on screen or in playback isn't proven until someone sees it on the device. Say so in your report. Installing on the owner's devices needs their yes.

## Release

This fork has no release workflow and publishes no builds. The owner doesn't have the app installed.

## Rules

- This repository is public. No addresses, tokens, account names or details of the owner's home in code, commits or logs you paste.
- The Trakt, TMDB and crash report settings are in `keys.env`, outside the repository. Never print or copy it. `tools/build.sh` prints the crash report address: leave that line out of reports.
- [NOTICE-keys.md](NOTICE-keys.md) holds for you too: never dig the profile key out of an official build.
- The licence is GPL-3.0. Keep `LICENSE`, the credits and the licences in `third_party/`.
- Commits: `type(target): summary`, in English, one line, no body and no trailers, such as `fix(player): keep notices off the subtitles`. Commit when the owner or your job asks for it, push only when the owner does.
