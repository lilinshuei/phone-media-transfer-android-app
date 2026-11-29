<div align="center">

<img src="assets/banner.svg" alt="phone-media-transfer-android-app · Android media transfer" width="100%">

<h1>phone-media-transfer-android-app · Android Media Transfer</h1>

<p><b>App says it can't find the folder? Push the files in from your PC.</b></p>

<p>ADB + UI automation, built for Android apps with hidden folders, deep nesting, <code>.nomedia</code> shields — or no external folder at all.</p>

[![validate](https://github.com/lilinshuei/phone-media-transfer-android-app/actions/workflows/validate.yml/badge.svg)](https://github.com/lilinshuei/phone-media-transfer-android-app/actions/workflows/validate.yml)
[![License](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square)](LICENSE)
[![npm](https://img.shields.io/npm/v/phone-media-transfer-android-app?style=flat-square)](https://www.npmjs.com/package/phone-media-transfer-android-app)
[![dsh-plugin](https://img.shields.io/badge/topic-dsh--plugin-1f6feb?style=flat-square)](https://github.com/topics/dsh-plugin)
[![Runtime deps](https://img.shields.io/badge/runtime%20deps-0-lightgrey?style=flat-square)](#requirements)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

---

## The problem

Android apps keep media in wildly different places: five levels deep under `Android/data`, hidden behind a `.nomedia` marker, or with no external folder at all — the app only trusts its own import button.

This skill first maps the storage layout and database indexes over ADB, then picks one of four routes: directory scan, database index, media-library rescan, or UI automation. Copy directly when possible; only touch the UI when the filesystem is unreachable.

## What you get

- **Identify the app type first** — stop at the first route that matches, so you never end up with "files are there but the app never sees them".
- **Depth-5 probing** — uncovers hidden directories, `.nomedia` markers and the real paths recorded in databases.
- **Export copies, never moves** — the app's database index stays intact; duplicate names get numbered automatically.
- **UI automation as a fallback** — when the filesystem is unreachable, `ui_auto.ps1` finds buttons by text, scrolls to search, and waits for elements.
- **Hard boundaries stated up front** — no root means no `/data/data` and no encrypted vaults; this skill does not pretend to "crack" them.

## Install

### One-line npm install (recommended)

```powershell
dsh plugin --profile web add phone-media-transfer-android-app
```

In the DSH desktop "Add plugin" dialog, enter only the package name `phone-media-transfer-android-app` — do not paste the whole command.

The package is published to the npm registry: shortest command, no GitHub access required. Use `--profile desktop` for the desktop app; restart DSH after installing.

### Install from GitHub

```powershell
dsh plugin --profile web add github:lilinshuei/phone-media-transfer-android-app
```

Use this to track the latest commit, or when npm is slow.

### Manual install

```bash
git clone https://github.com/lilinshuei/phone-media-transfer-android-app.git
mkdir -p ~/.dsh/skills
cp -r phone-media-transfer-android-app ~/.dsh/skills/
```

The final path is `~/.dsh/skills/phone-media-transfer-android-app/SKILL.md`. The repo root is the skill itself.

## Quick start

### 1. Confirm the device and target app

```bash
adb devices
adb push scripts/app_identify.sh /data/local/tmp/
adb shell "sh /data/local/tmp/app_identify.sh"
```

The `com.xxx.yyy` package name appears in `mCurrentFocus`.

### 2. Probe thoroughly

```bash
adb push scripts/app_probe.sh /data/local/tmp/
adb shell "sh /data/local/tmp/app_probe.sh com.xxx.yyy keyword"
```

Inspect the directory tree, `.nomedia` markers, media samples, database paths and total size.

### 3. Export or import

```bash
adb push scripts/app_export.sh /data/local/tmp/
adb shell "sh /data/local/tmp/app_export.sh com.xxx.yyy '/sdcard/export' keyword all"
```

For import, choose a directory based on the probe results; for media-library apps, run `media_rescan.sh` afterwards.

## Limits

- Without root, `/data/data/<package>` and system-level encrypted vaults are inaccessible.
- Export copies; it never moves. Deleting the originals breaks the app's database entries.
- UI automation depends on current on-screen text and controls; major app redesigns may require re-finding labels.
- Use it only on content you own or are authorized to handle; do not bypass paid or copyright restrictions.

## Requirements

| Item | Requirement |
|---|---|
| Computer | ADB installed and on `PATH` |
| Phone | Developer options and USB debugging enabled |
| Permission | Only operate on devices and apps you are authorized to use |
| Root | Not required — but no root also means hard limits |

## What's in the repo

```
phone-media-transfer-android-app/
├── scripts/app_identify.sh
├── scripts/app_probe.sh
├── scripts/app_export.sh
├── scripts/media_rescan.sh
├── scripts/ui_auto.ps1
├── references/android-app-storage.md
├── lib/index.js          # DSH plugin adapter (zero dependencies)
├── cordis.patch.yml      # DSH mount declaration
├── tools/                # repo self-checks + adapter smoke test
└── README.md
```

- scripts/app_identify.sh — read the foreground package name
- scripts/app_probe.sh — deep probe of directories, media and database paths
- scripts/app_export.sh — copy out without breaking indexes
- scripts/media_rescan.sh — refresh the system media library
- scripts/ui_auto.ps1 — UI automation: dump / tap / scrollfind / wait
- references/android-app-storage.md — Android storage layouts and app-type details

## Security & privacy

- **Zero telemetry** — no usage reporting, no analytics, no external calls.
- **Local execution** — everything runs on your machine; network access only happens inside commands you run yourself.
- **No file deletion** — scripts follow a "add only, never delete" rule; cleanup is explained first and leaves a rollback path.
- **No credentials** — the repo contains no accounts, tokens, cookies or absolute local paths. Report issues privately via [SECURITY.md](SECURITY.md).

## More skills in this series

| Skill | One line |
|---|---|
| **[novel-atlas](https://github.com/lilinshuei/novel-atlas)** | Turn a novel into a world you can walk into. |
| **[pc-privacy-shield](https://github.com/lilinshuei/pc-privacy-shield)** | You can see your screen. Their screenshots can't. |
| **[blank-workbench](https://github.com/lilinshuei/blank-workbench)** | One sentence, one workbench you can actually use. |
| **[task-complete-chime](https://github.com/lilinshuei/task-complete-chime)** | Task finished? Stop staring at the screen. |
| **[source-to-app](https://github.com/lilinshuei/source-to-app)** | From source code to double-click ready — one command away. |

## License

MIT © 2026 lilinshuei. Original design; third-party dependencies and assets are attributed in their own directories.

---

If this saved you time, drop a **Star** so more people can find it.
