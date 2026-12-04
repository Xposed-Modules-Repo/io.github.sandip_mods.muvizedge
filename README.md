<div align="center">

<img src="https://raw.githubusercontent.com/sandip-mods/Muviz-Edge-VIP/main/docs/icon.png" width="120" alt="Muviz Edge VIP">

# Muviz Edge VIP

**English** · [简体中文](https://github.com/sandip-mods/Muviz-Edge-VIP/blob/main/README.zh-CN.md) · [繁體中文](https://github.com/sandip-mods/Muviz-Edge-VIP/blob/main/README.zh-TW.md) · [Español](https://github.com/sandip-mods/Muviz-Edge-VIP/blob/main/README.es.md) · [Português](https://github.com/sandip-mods/Muviz-Edge-VIP/blob/main/README.pt.md) · [Русский](https://github.com/sandip-mods/Muviz-Edge-VIP/blob/main/README.ru.md) · [日本語](https://github.com/sandip-mods/Muviz-Edge-VIP/blob/main/README.ja.md) · [한국어](https://github.com/sandip-mods/Muviz-Edge-VIP/blob/main/README.ko.md) · [Bahasa Indonesia](https://github.com/sandip-mods/Muviz-Edge-VIP/blob/main/README.id.md) · [Bahasa Melayu](https://github.com/sandip-mods/Muviz-Edge-VIP/blob/main/README.ms.md)

**An Xposed module that unlocks every premium pack and removes all ads in Muviz Edge — applied at runtime by eleven method hooks, with the original APK left untouched.**

[![Xposed Module](https://img.shields.io/badge/Xposed%20Module-io.github.sandip__mods.muvizedge-5B3DF5?style=for-the-badge)](https://modules.lsposed.org/module/io.github.sandip_mods.muvizedge)
[![Android](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#requirements)
[![Framework](https://img.shields.io/badge/Vector%20%7C%20LSPosed-required-5B3DF5?style=for-the-badge)](#install)
[![Release](https://img.shields.io/badge/Release-1.5%20(build%206)-3DDC84?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/Xposed-Modules-Repo/io.github.sandip_mods.muvizedge/releases)
[![Source](https://img.shields.io/badge/Source-sandip--mods%2FMuviz--Edge--VIP-181717?logo=github&logoColor=fff&style=for-the-badge)](https://github.com/sandip-mods/Muviz-Edge-VIP)

<img src="https://raw.githubusercontent.com/sandip-mods/Muviz-Edge-VIP/main/docs/images/welcome-toast.png" width="200" alt="Welcome toast at the bottom of the screen">
<img src="https://raw.githubusercontent.com/sandip-mods/Muviz-Edge-VIP/main/docs/images/premium-credit.png" width="200" alt="Premium tab with Unlimited Access and credit">
<img src="https://raw.githubusercontent.com/sandip-mods/Muviz-Edge-VIP/main/docs/images/settings-credit.png" width="200" alt="Settings page with credit and hidden rows">
<img src="https://raw.githubusercontent.com/sandip-mods/Muviz-Edge-VIP/main/docs/images/aod-footer-gone.png" width="200" alt="AOD grid ending at the last design card, no footer">

</div>

## Overview

Muviz Edge VIP is a runtime hook module for **Muviz Edge 2.1.6.0** (`com.sparkine.muvizedge`). It unlocks the app's premium content and removes its advertising and licensing checks **without modifying, repacking, or resigning the original APK** — the installed app keeps its Play Store signature, its user data, and its normal update path.

Every change is installed at process start through method hooks. All hooks are independent: if a future Muviz Edge update renames one target, that single feature logs a failure and the remaining ones continue to work.

This repository is the **LSPosed module distribution** of the project. Development, documentation, and the full changelog live in the source repository: [sandip-mods/Muviz-Edge-VIP](https://github.com/sandip-mods/Muviz-Edge-VIP).

## Features

| | Feature | What it does |
|---|---|---|
| ✅ | **Premium unlock** | All visualizer packs (lines, waves, lights, particles), color freedom, AOD freedom, and the all-access pass behave as purchased — no purchase flow |
| 🚫 | **No rewarded ads** | The rewarded-ad loader is disabled at the source, so locked-pack flows never show an ad |
| 🚫 | **No interstitial ads** | The interstitial-ad loader is disabled at the source |
| 🔓 | **No license check** | The PairIP Play-licensing check is neutralised — no crash, no expiry prompt |
| 🧹 | **Clean AOD grid** | The "New AOD designs are in the works / Follow us" footer item is never created; the promo widgets banner is removed from the AOD grid and Settings |
| 🧹 | **Clean Settings** | "Check for Update" / "Contact Support" rows and their separators are hidden; the footer is widened to full width |
| ✨ | **Branding** | "Moded By Sandip Mod's" appears in the Premium tab and Settings footer; a white welcome pill shows as a real system toast at the standard bottom-center position shortly after launch |
| 🔄 | **Self-updating** | On every launch the module checks its public `Update.json`; when a newer build exists an **Update available** dialog appears instantly (animated pills) — *Update* opens the release page, *Later* dismisses it for that session only |
| 🛡️ | **Nothing repacked** | The target APK is never touched; hooks attach at process start and disappear when the module is disabled |

## Requirements

| Requirement | Detail |
|---|---|
| **Android** | 12 or newer (required by the target app itself) |
| **Root** | Magisk 24+ with **Zygisk enabled** |
| **Framework** | [Vector](https://github.com/JingMatrix/Vector) or LSPosed (Zygisk) |
| **Target app** | Muviz Edge **2.1.6.0 (versionCode 145)** from the Play Store |
| **Permissions** | None — the module requests no permissions |

## Install

1. Install the Vector or LSPosed module zip, and reboot.
2. Download `MuvizEdgeVIP_v1.5.apk` from [Releases](https://github.com/Xposed-Modules-Repo/io.github.sandip_mods.muvizedge/releases) and install it like a normal app.
   - Coming from the old package `com.sandipmods.muvizedge` (v1.3 or earlier)? Uninstall it first — the package name changed.
3. Open the Vector/LSPosed **Manager → Modules → Muviz Edge VIP**:
   - Toggle the module **on**;
   - In the scope, check **Muviz Edge** (`com.sparkine.muvizedge`).
4. Force-stop Muviz Edge (or reboot) and open it. Done.

## Compatibility

| Muviz Edge | Module | Status |
|---|---|---|
| 2.1.6.0 (145) | **1.5 (build 6)** | ✅ Working — libxposed API 102, hot reload |
| 2.1.6.0 (145) | 1.3 (build 4) | ✅ Working — AOD footer removal |
| 2.1.6.0 (145) | 1.2 (build 3) | ✅ Working — branding polish |
| 2.1.6.0 (145) | 1.1 (build 2) | ✅ Working |
| 2.1.6.0 (145) | 1.0 (build 1) | ❌ Superseded |

Verified on Android 13 (x86_64 emulator) with Vector 2.2 (3120) and the Play-Store build of Muviz Edge: all eleven hooks install with zero errors. Physical devices need the same root + framework setup described above.

## Release verification

| Item | Value |
|---|---|
| Version name | `1.5` |
| Android version code | `6` |
| Package | `io.github.sandip_mods.muvizedge` |
| APK | `MuvizEdgeVIP_v1.5.apk` |
| APK SHA-256 | `1F4612935B330529B07C7009259910835F6407A86785E4E5EC1F228EE9A1240F` |
| Signing certificate SHA-256 | `6bae3e36c7ca435c9220c32129ffa22162c5803fdeecd54e4282f63c011baf6b` |

To verify a download:

```bash
sha256sum MuvizEdgeVIP_v1.5.apk
```

## How it works

The module uses the modern **libxposed API 102** (`io.github.libxposed.api`, Vector 2.2+ / LSPosed API ≥ 102). It extends `XposedModule`; `onPackageReady` filters for the main process of `com.sparkine.muvizedge` and detaches everywhere else, then installs ten interceptors via reflection and `hook(member).intercept(...)`: four constant-return interceptors (premium, rewarded ads, interstitial ads, license), one remote-config flip, one adapter trim, three view interceptors (AOD banner sweep, Settings clean-up, Premium-tab credit) and one home-activity interceptor for the welcome toast + update check.

`module.prop` declares `minApiVersion=102`, `exceptionMode=protective` and `autoHotReload=true`; a manager-side module update replaces every old hook handle in place. The API classes are compile-only and never bundled into the dex.

Full hook table, architecture notes, and the build pipeline: **[MODULE.md](https://github.com/sandip-mods/Muviz-Edge-VIP/blob/main/MODULE.md)**.

## Troubleshooting

| Problem | Try |
|---|---|
| No `[MuvizEdgeVIP]` lines in the framework log | The module is not loaded: confirm it is enabled with Muviz Edge in scope, then force-stop the app |
| Module loads but a feature is missing | Check the log for that feature's `… hook ok` line; a failed hook logs its stack trace and the rest still apply |
| App looks unmodified | Hooks attach at process start — force-stop Muviz Edge (not just background it) or reboot |
| Update dialog never appears | It only shows when `Update.json` has a greater `versionCode`, and only while a newer build exists |

Framework log location (Vector): `/data/adb/lspd/log/modules_*.log`.

## Project links

- **Source code, issues, full documentation:** [sandip-mods/Muviz-Edge-VIP](https://github.com/sandip-mods/Muviz-Edge-VIP)
- **Module page (LSPosed repository):** [modules.lsposed.org/module/io.github.sandip_mods.muvizedge](https://modules.lsposed.org/module/io.github.sandip_mods.muvizedge)
- **Releases:** [Xposed-Modules-Repo releases](https://github.com/Xposed-Modules-Repo/io.github.sandip_mods.muvizedge/releases)

## Disclaimer

Muviz Edge is © its developer (Sparkine). This project is not affiliated with, endorsed by, or connected to the developer in any way. It redistributes no assets from the original app — only runtime hooks — and is provided **for personal and educational use only**. Use it on devices you own. Do not redistribute the APK commercially.
