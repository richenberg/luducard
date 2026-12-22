<div align="center">

<img src="assets/icon.png" alt="" width="128">

# Luducard

### A save from any point in a game, and the graphics preset from someone with your exact GPU

A lightweight game save manager for PC with something no other save manager has:
a **community hub**. Back up and restore locally as usual, then share checkpoints
and performance configs with everyone else. One click to upload, one click to install.

[![License: MIT](https://img.shields.io/badge/License-MIT-00C4C0?style=flat-square)](LICENSE)
[![Windows, macOS, Linux](https://img.shields.io/badge/Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-00A5A1?style=flat-square)](#install)
[![Built in Rust](https://img.shields.io/badge/Built%20in-Rust%20%2B%20Tauri-b7410e?style=flat-square)](https://tauri.app/)
[![Latest release](https://img.shields.io/github/v/release/richenberg/luducard?style=flat-square&color=00C4C0&label=Latest)](https://github.com/richenberg/luducard/releases/latest)

**[Download on itch.io](https://richenbergdev.itch.io/luducard)**&nbsp; ·&nbsp;
**[GitHub releases](https://github.com/richenberg/luducard/releases/latest)**&nbsp; ·&nbsp;
**[What changed](CHANGELOG.md)**&nbsp; ·&nbsp;
**[Discord](https://discord.gg/8K3TEBMyvK)**

</div>

<!-- Screenshots go here. Four PNGs in docs/shots/ (the library, the share hub,
     a preset with its hardware specs, the backup history), then uncomment:

## How it looks

| Your library | The share hub |
|---|---|
| <img src="docs/shots/library.png" width="420"> | <img src="docs/shots/hub.png" width="420"> |
| **A preset and the machine it came from** | **Backup history** |
| <img src="docs/shots/presets.png" width="420"> | <img src="docs/shots/history.png" width="420"> |

-->

## What it does

- **Community saves.** Grab a checkpoint from right before the final boss, a
  100% completion file, or a "skip the tutorial" save.
- **Community graphics presets.** Apply an FPS config from someone running your
  hardware. Your own settings are backed up first, so a bad preset is one click
  from undone.
- **Emulators included.** Yuzu, Ryujinx, Dolphin, PCSX2 and RetroArch saves are
  found automatically and named like real games instead of folder IDs.
- **Set it and forget it.** Backs up the moment you close a game, quietly, from
  the system tray.
- **Panic quick save.** `Ctrl + Alt + S` backs up the game you are playing right
  now, with a confirmation sound, without leaving it. The shortcut is
  configurable.
- **Five languages.** English, Portuguese, Spanish, Russian and Simplified
  Chinese.

## Install

From **[itch.io](https://richenbergdev.itch.io/luducard)** (all platforms, name
your own price) or from the **[latest release](https://github.com/richenberg/luducard/releases/latest)**:

| You are on | Download |
|---|---|
| **Windows** | `Luducard_x64-setup.exe`, the recommended one |
| Windows, no install | `Luducard_x64_portable.zip`, runs from a USB drive |
| macOS | `Luducard_universal.dmg` |
| Linux | `Luducard_amd64.AppImage`, `.deb` or `.rpm` |

### Is it safe?

Fair question: this app touches your save files, and the Windows build is not
code-signed yet, because certificates are expensive for a free project. So here
is everything you need to check for yourself.

- **[VirusTotal scan of `Luducard.exe`](https://www.virustotal.com/gui/file/56696da402c3aace496d4a6870ff621c35f4d1c3fcfb9d9c8e0a801f8a6cfeed).**
  One of 66 engines flags it, and that one is `Suspicious.low.ml.score` from
  Trapmine: a machine-learning guess, not a matched signature. Unsigned Rust
  binaries that read process names and write to `AppData` set this off
  routinely. The other 65, Microsoft, BitDefender, ESET, Kaspersky and
  CrowdStrike among them, report it clean.
- **Windows Defender may delete the portable `.zip`**, reporting
  `Trojan:Script/Wacatac.B!ml`. It is a false positive, and it is why the
  installer is the recommended download. The `!ml` suffix means a
  machine-learning verdict rather than a matched signature, and `Wacatac.B!ml`
  is Microsoft's most false-positive-prone generic detection. The `.msi` and
  `.exe` installers, holding the same application, are not flagged. Reported to
  Microsoft.
- **SmartScreen may warn you** on first launch, for the same lack of a
  signature. Choose *More info*, then *Run anyway*, if you are comfortable.
- **Nothing is deleted without a copy kept.** Restoring writes over your current
  save, and the app backs up what it is replacing first.
- **The source is here.** Every release is built from its tagged commit, so you
  can read exactly what you are running.

## The community hub

### Sharing saves

No hunting through forums or emailing files to a friend.

- **One click to share.** Packs and uploads the current save slot of any game to
  the public hub.
- **Hard compression.** Written in Rust, using `zstd` and `lzma` to shrink a
  large save folder before it goes up.
- **No keys in the client.** The app asks a Supabase Edge Function for a
  short-lived presigned URL and uploads straight to Cloudflare R2. There is no
  cloud master key inside the binary to steal.
- **Kept clean.** Files nobody downloads for 90 days are removed, every account
  has a storage cap, and abuse is rate limited.

### Sharing graphics presets

- **Crash-safe.** Applying a preset backs up your original `.ini` and `.cfg`
  files first. If the game misbehaves, one click puts them back.
- **The hardware comes with it.** Sharing a preset attaches the CPU, GPU and RAM
  it was made on, so others can find one that matches their machine.
- **Potato mode.** Ultra-low configs that kill shadows and chase frames on old
  hardware.
- **Voted and moderated.** Upvotes and downvotes measure the gain, and three reports
  hide a preset automatically.

<details>
<summary><b>Every feature, in full</b></summary>

### Interface and game library

- **A modern dashboard** that puts every game in one place.
- **Fast backups and restores**, one click, without bogging the machine down.
- **Smart game finder.** Checks what is actually installed (Steam, Epic, GOG and
  others) so the list holds only games you have.
- **Sorting** by recently played, by size, or alphabetically.
- **Local or cloud**, chosen per backup.

### Automation and background work

- **Automatic backup on close.** The app sits in the tray and saves the moment
  you quit the game.
- **Minimise to tray.** Closing the window leaves it running near the clock on
  almost no memory.
- **Start with Windows**, so you never forget.

### Keeping saves safe

- **Pin a save** from just before a major choice and it is never cleaned up
  automatically.
- **Portable mode.** App and backups live on a USB drive, so you can play on any
  machine.
- **Settings too**, not only saves: graphics, volume and key bindings.
- **Several profiles per game**, for mods, a clean run, or another person in the
  house, swapped instantly.
- **Save comparison.** When local and cloud disagree, a screen shows which is
  newer and lets you pick.

### Emulators

- **Found automatically**, from Switch, PlayStation, Wii, GBA and the rest.
- **Readable names.** `[Yuzu] The Legend of Zelda` instead of a title ID.
- **Badges** in the library showing which console a game belongs to.

### Extras

- **Game notes** on each card, for goals, builds, or where you left off.
- **Cover art** downloaded automatically, so the library looks like a library.
- **Support the creator**, a page for the cloud bill.
- **Admin dashboard**, password-protected, for managing shared files and
  watching storage.

</details>

<details>
<summary><b>Building from source</b></summary>

Luducard is [Tauri v2](https://tauri.app/), [React](https://react.dev/),
[Tailwind CSS v4](https://tailwindcss.com/) and [Rust](https://www.rust-lang.org/).

You need Node.js with pnpm, and the Rust toolchain.

```bash
cd ui && pnpm install     # frontend dependencies
npm run tauri dev         # from the root, with hot reload
npm run tauri build       # a standalone Luducard.exe
```

See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

</details>

## Credits

Luducard began as a fork of [Ludusavi](https://github.com/mtkennerly/ludusavi)
by [mtkennerly](https://github.com/mtkennerly), whose save-detection engine and
game manifest are the foundation everything here is built on. Thanks for
releasing it as open source.

## A note from the developer

This project was started by a non-programmer who wanted a better-looking save
manager with more modern features. The Rust backend, the Tauri integration and
the React frontend were built, refactored and optimised with heavy use of AI
assistants. Every release is tested by hand before it ships, and the whole
source is here to read.

## License

[MIT](LICENSE).
