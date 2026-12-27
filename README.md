# ps5-payloads-atlas

Aggregated PS5 payload catalogue in [ps5-payload-manager](https://github.com/itsPLK/ps5-payload-manager) custom-repository format.

Data is sourced directly from real upstream release repositories (not mirrors).

The aggregator composes three layers:

- **Discovery** — the upstream repo list is the union of [itsPLK/ps5-payloads-mirror](https://github.com/itsPLK/ps5-payloads-mirror) `payloads.json` and [phantomptr/ps5upload](https://github.com/phantomptr/ps5upload) `CATALOGUE`. Both are first-class sources; new payloads in either appear here automatically. Additional plugin information compiled by `tekqart` forum user `@a83848400` has been merged into `sources.json` by hand.
- **Curation** — `sources.json` overrides display name / description / asset selection per repo, and can `"exclude": true` to suppress a repo entirely.
- **Enrichment** — `phantomptr/ps5upload` `CATALOGUE` provides longer descriptions / display names where available.

**A GitHub Action refreshes `payloads.json` every 3 hours.**

## Files

- `payloads.json` — the catalogue consumed by ps5-payload-manager (`Settings → Manage Sources → Add Source`, paste the raw URL).
- `sources.json` — curation overlay (override / exclude). Acts as fallback seed if discovery fails.
- `update_payloads.py` — the aggregator.

## `sources.json` schema

Each entry is one upstream repo. Only `url` is required; every other field is an optional override with the fallback shown.

| Field | Required | Purpose | Fallback if omitted |
| --- | --- | --- | --- |
| `url` | yes | Repo HTML URL — the entry's identity and API lookup key | — |
| `display_name` | no | Overrides the output `name` | ps5upload `display_name` → repo name from URL |
| `description` | no | Overrides the output `description` | ps5upload / itsPLK description → empty |
| `asset_pattern` | no | Regex narrowing which release asset to pick (multiple `.elf` files) | ps5upload `asset_name_hint` → no filter |
| `exclude` | no | `true` skips this repo entirely | `false` (include) |

Same repo under multiple aliases (e.g. `LightningMods/etaHEN` and `etaHEN/etaHEN`) needs one entry per alias if you want to override or exclude both.

## Notes

- This repository aggregates **metadata only** (name, description, version, checksum, download URL) about third-party PS5 payload projects. The upstream payloads themselves remain the property of their respective authors under their own licenses. The MIT license above covers only the aggregation script, the curated `sources.json`, and the generated `payloads.json`.
- No binaries are hosted here. `url` points at the upstream release asset; download happens on the PS5 side.
- Checksums come from the GitHub Release API `digest` field. Non-GitHub repos (Forgejo instances such as `git.etawen.dev` and `git.earthonion.com`) and assets without a published digest have an empty `checksum`.
- `LightningMods/Itemzflow` is auto-skipped — its releases ship no `.elf`/`.bin` asset, so the aggregator finds no canonical asset to list. Repos that are curated in `sources.json` but produce no payload (no matching asset, or the repo is unreachable) are listed under a top-level `skipped` array in `payloads.json` so the gap is visible in the data itself. `skipped` entries intentionally carry only `url` + `reason` — adding `name`/`filename`/`url` would make the ps5-payload-manager parser ingest them as installable payloads.
- Pre-release-only repos fall back to the most recent pre-release.
- Repos are deduped by canonical `(owner, repo)` after redirect resolution (e.g. `LightningMods/etaHEN` folds into `etaHEN/etaHEN`).
- **Filename collisions**: `filename` is the client's install key and on-disk name. Two entries sharing a filename (e.g. two forks both shipping `kstuff.elf`) overwrite each other on install — the later one wins. This is inherent to the client, not something this catalogue can fix without renaming upstream assets. For the same reason, when this catalogue corrects which asset it points at (via `asset_pattern`), the `filename` may change — users who installed the old asset will see the corrected one as a new install rather than an in-place upgrade.
- Running `update_payloads.py` locally requires the [`gh` CLI](https://cli.github.com/) to be installed and authenticated (`gh auth login`) — the GitHub API is queried through it. Python 3.10+ is required (the script uses `dict | None` annotations).

<!-- PAYLOADS_START -->
| Name | Version | Category | Description | Last Updated | Source |
| --- | --- | --- | --- | --- | --- |
| **AnyPad PS5** | `v0.9.5-beta` | Kernel | A Bluetooth controller bridge for jailbroken PS5 consoles. Un puente de mandos Bluetooth para PS5 con jailbreak. | `2026-10-15 03:05:40 UTC+8` | [elmonomalva0/any-pad-ps5](https://codeberg.org/elmonomalva0/any-pad-ps5) |
| **APR Emu Updater** | `v2.0.6` | Installer | PS5 payload that keeps APR Emu up to date on installed titles, from a web interface on the console. | `2026-08-29 17:54:19 UTC+8` | [tsuramatsu1/apr-emu-updater](https://github.com/tsuramatsu1/apr-emu-updater) |
| **BackPork** | `0.1` | Installer | Lets you sideload system libraries into PS5 games. | `2026-05-01 00:34:19 UTC+8` | [bestpig/backpork](https://github.com/bestpig/backpork) |
| **BFpilot** | `v0.5.2` | Files | Web-based PS5 file manager serving a browser interface on port 5905 for browsing and managing console files. | `2026-12-27 00:33:54 UTC+8` | [itsblurf/bfpilot](https://github.com/itsblurf/bfpilot) |
| **BFplayer** | `v0.1.0-alpha.44` | Tools | A PS5 media and video player that also functions as a complete media library, with support for subtitles, multiple audio tracks, aspect-ratio adjustment, cropping, and many other playback settings. | `2026-07-31 08:54:17 UTC+8` | [itsblurf/bfplayer](https://github.com/itsblurf/bfplayer) |
| **CheatRunner** | `v0.18.2` | Tools | Loads and applies game cheats on the PS5. Send it like any other payload, then browse and toggle cheats for supported titles on the console. | `2026-12-27 10:07:54 UTC+8` | [notmaj0r/cheatrunner](https://github.com/notmaj0r/cheatrunner) |
| **CheatSpecter** | `v0.3.0` | Network | Browser-based cheat and memory tool. Start ps5debug-NG first. | `2026-10-11 03:15:01 UTC+8` | [tiagoval97/cheatspecter](https://github.com/tiagoval97/cheatspecter) |
| **elfldr** | `v0.28` | Kernel | An ELF loader for jailbroken PS5s that accepts payloads on port 9021. | `2026-11-20 06:44:29 UTC+8` | [ps5-payload-dev/elfldr](https://github.com/ps5-payload-dev/elfldr) |
| **etaHEN** | `v2.5B-14x-experimental.1` | Tools | Unofficial etaHEN 2.5B unified PS5 11.00-13.60 port: Toolbox, plugins and PS4/PS5 FPS. Original etaHEN by LightningMods and contributors. | `2026-12-21 05:09:20 UTC+8` | [gronedwaffel/etahen-11.00-13.60](https://github.com/gronedwaffel/etahen-11.00-13.60) |
| **etaHEN** | `2.5B` | Tools | AIO HEN payload | `2025-12-25 13:31:40 UTC+8` | [etahen/etahen](https://github.com/etahen/etahen) |
| **ezremote-DPI** | `1.05` | Installer | Long-lived loopback PKG install daemon (127.0.0.1:9040). Owns Sony's PlayGo/AppInstUtil install state machine so installs don't evaporate when the calling process exits. | `2026-09-22 00:38:15 UTC+8` | [cy33hc/ps5-ezremote-dpi](https://github.com/cy33hc/ps5-ezremote-dpi) |
| **ftpsrv** | `v0.23` | Files | Lightweight FTP server on :2121 with SELF/ELF auto-decryption and remount-RW SITE commands. Browse the PS5 filesystem from any FTP client. | `2026-12-17 04:57:02 UTC+8` | [ps5-payload-dev/ftpsrv](https://github.com/ps5-payload-dev/ftpsrv) |
| **ftpsrv (drakmor)** | `1.16.1-ng` | Files | drakmor's fork of ftpsrv. | `2026-12-23 00:47:50 UTC+8` | [drakmor/ftpsrv](https://github.com/drakmor/ftpsrv) |
| **Garlic SaveMgr for PS5** | `v2.0.2` | Backup | PS5 save decrypt/encrypt/browse with embedded web UI. | `2026-11-27 12:33:49 UTC+8` | [earthonion/garlic-savemgr](https://git.etawen.dev/earthonion/garlic-savemgr) |
| **Garlic Worker** | `v1.6.6` | Backup | Background worker that drains the community save-decryption queue from garlicsaves.com. Handles both PS4 and PS5 saves natively. Opt-in: connects to garlicsaves.com. | `2026-11-19 00:36:59 UTC+8` | [earthonion/garlic-worker](https://git.etawen.dev/earthonion/garlic-worker) |
| **garlic-savemgr** | `v2.0.8-sdk-src` | Backup | PS5 save decrypt/encrypt/browse with embedded web UI. | `2026-12-25 10:31:53 UTC+8` | [earthonion/garlic-savemgr](https://github.com/earthonion/garlic-savemgr) |
| **gdbsrv-ps5** | `v0.9` | Network | GDB remote debugging service payload for inspecting PS5 game processes. | `2026-08-03 00:50:41 UTC+8` | [ps5-payload-dev/gdbsrv](https://github.com/ps5-payload-dev/gdbsrv) |
| **Ghostcontrol** | `v2.2.5-beta` | Tools | USB HID controller patcher that injects third-party controller input into a virtual DualSense device. | `2026-11-06 06:22:39 UTC+8` | [stonedmodder/ghostcontrol-ps5-usb-controller-patcher](https://github.com/stonedmodder/ghostcontrol-ps5-usb-controller-patcher) |
| **HearBridge PS5** | `v1.5.3` | Tools | Bluetooth A2DP audio bridge for PS5 homebrew | `2026-12-25 17:28:31 UTC+8` | [x-f1reball-x/hearbridge-ps5](https://github.com/x-f1reball-x/hearbridge-ps5) |
| **KeepAwake** | `v1.5.0` | Tools | A PS5 and PS4 payload that stops the console from going into rest mode while it runs. | `2026-10-10 05:28:26 UTC+8` | [mortyzip/keepawake](https://github.com/mortyzip/keepawake) |
| **klogsrv** | `v0.9` | Network | Streams /dev/klog over TCP :3232 and tees it to /data/klog/klog.log (10-backup rotation). | `2026-08-03 00:37:37 UTC+8` | [ps5-payload-dev/klogsrv](https://github.com/ps5-payload-dev/klogsrv) |
| **kstuff-lite (EchoStretch)** | `v1.11` | Kernel | Kernel patcher for the full PS5 firmware range. Resolves kernel symbols at runtime via the SDK's NID table, so the same binary covers FW 1.00–12.x. Required by ShadowMountPlus and most other privileged payloads. Load this first. | `2026-09-21 03:08:36 UTC+8` | [echostretch/kstuff-lite](https://github.com/echostretch/kstuff-lite) |
| **kstuff-ng** | `v1.06` | Kernel | Next-generation kstuff with FPKG support (FW 1.00-13.60) | `2026-12-27 06:21:05 UTC+8` | [echostretch/kstuff-ng](https://github.com/echostretch/kstuff-ng) |
| **Lapy JB Daemon** | `v1.2` | Kernel | Standalone homebrew jailbreak daemon for PS5. Mimics etaHEN's jailbreak-on-demand API. Multi-firmware (3.00 to 12.00). No etaHEN required. Upstream voidwhisper/lapy-jb-daemon on git.etawen.dev is offline; this GitHub mirror is the live source. | `2026-06-02 02:26:02 UTC+8` | [itsplk/ps5-lapy-jb-daemon](https://github.com/itsplk/ps5-lapy-jb-daemon) |
| **LiveShell** | `v1.7.0` | Tools | Animated backgrounds for PS5 home screen. | `2026-11-11 02:03:09 UTC+8` | [zizc3/liveshell](https://github.com/zizc3/liveshell) |
| **LZ4 Game Compressor** | `beta.7` | Installer | On-console game compression with a web UI. Needs ShadowMountPlus. | `2026-10-12 05:03:33 UTC+8` | [gameboy829/ps5-lz4-game-compressor](https://github.com/gameboy829/ps5-lz4-game-compressor) |
| **nanoDNS** | `0.4a` | Network | Minimal DNS server running on the PS5 (UDP :53). Blocks PlayStation Network + update domains by default and can redirect any domain to a LAN IP. | `2026-12-25 03:27:05 UTC+8` | [drakmor/nanodns](https://github.com/drakmor/nanodns) |
| **NeoEnabler** | `v0.8.0` | Tools | Allows PS4 games with no PS4 Support to receive patches via illusionyy's ps-patch-system that can unlock higher resolutions | `2026-12-08 13:39:14 UTC+8` | [gasb07/neoenabler](https://github.com/gasb07/neoenabler) |
| **NP Fake Signin** | `v1.4` | Tools | ELF payload for PS4/PS5 that fakes PSN sign-in for the foreground user by writing NP files and patching registry/ShellCore state. | `2026-10-02 08:58:43 UTC+8` | [earthonion/np-fake-signin](https://git.etawen.dev/earthonion/np-fake-signin) |
| **onionHEN** | `v1.0.0-beta10` | Tools | OnionHEN is a homebrew enabler and Toolbox for jailbroken PS5 consoles, built on etaHEN. It prepares the system, injects a Toolbox into the home screen, and adds cheats, in-game overlays, payload management, and background services. | `2026-12-21 22:26:10 UTC+8` | [aydencharles/onionhen](https://github.com/aydencharles/onionhen) |
| **Orbit Store** | `v1.9.7` | Tools | A modern PS5 download manager with resumable downloads and phone controls | `2026-11-23 20:19:50 UTC+8` | [saawant12/orbit-store-ps5](https://github.com/saawant12/orbit-store-ps5) |
| **orbit-play-ps5** | `v0.8.1` | Tools | Remote Play helper for jailbroken PS5s (requires PC app) | `2026-11-15 04:27:59 UTC+8` | [saawant12/orbit-play-ps5](https://github.com/saawant12/orbit-play-ps5) |
| **PKG-Manager** | `v1.5.1` | Installer | Browse and install PKGs from USB, disc, or SMB shares directly on your PS5 | `2026-10-10 23:38:10 UTC+8` | [itsplk/ps5-pkg-manager](https://github.com/itsplk/ps5-pkg-manager) |
| **PoorDS4** | `v0.3.0` | Tools | Use a wireless DualShock 4 in native PS5 games on jailbroken consoles. | `2026-12-20 08:09:56 UTC+8` | [itsblurf/poords4](https://github.com/itsblurf/poords4) |
| **PrefBar** | `v0.4.2` | Tools | On-screen performance overlay: FPS, CPU/GPU, temperatures, fan, memory | `2026-12-26 19:17:06 UTC+8` | [x1nons/prefbar](https://github.com/x1nons/prefbar) |
| **ps-patch-system** | `48007192576` | Tools | App patching system | `2026-12-08 15:05:21 UTC+8` | [illusionyy/ps-patch-system](https://github.com/illusionyy/ps-patch-system) |
| **ps4mount** | `v0.8.0` | Installer | Play PS4 fake PKGs on a jailbroken PS5 straight from a USB drive, without installing them. | `2026-11-14 05:24:31 UTC+8` | [gasb07/ps4mount](https://github.com/gasb07/ps4mount) |
| **PS5 aria2** | `v1.37.0-3` | Tools | aria2 for PS5 | `2026-10-05 22:00:24 UTC+8` | [owendswang/ps5-aria2](https://github.com/owendswang/ps5-aria2) |
| **PS5 Console** | `6.5.1` | Files | Web-based PS5 control center combining game mounting, save management, USB controller support, FTP, fan control, and ELF management. | `2026-08-31 19:42:15 UTC+8` | [junleb/ps5console](https://github.com/junleb/ps5console) |
| **PS5 Cooling & System Center Pro** | `v2.17.6` | Tools | Fan control, temperature monitoring and system center with a web UI. | `2026-12-26 18:17:47 UTC+8` | [strongt1me/ps5-cooling-system-center-pro](https://github.com/strongt1me/ps5-cooling-system-center-pro) |
| **PS5 File Explorer** | `v0.2.1` | Files | BFpilot-derived web file manager for browsing and managing files on a jailbroken PS5. | `2026-06-19 20:34:09 UTC+8` | [juma-sayeh/ps5-file-explorer](https://github.com/juma-sayeh/ps5-file-explorer) |
| **PS5 Game Compressor** | `v1.1.1` | Installer | Standalone PS5 payload for compressing, unpacking, validating, and repairing ShadowMountPlus-mounted games | `2026-10-02 14:39:43 UTC+8` | [gcoding97/ps5-game-compressor](https://github.com/gcoding97/ps5-game-compressor) |
| **PS5 Tailscale** | `v0.7.6` | Tools | Tailscale for jailbroken PS5: reach the console over your tailnet and stream to it with Moonlight/Sunshine (unofficial) | `2026-12-03 04:53:23 UTC+8` | [holdmysocks/ps5-tailscale](https://github.com/holdmysocks/ps5-tailscale) |
| **PS5 Unified Autoloader** | `v0.1.8-eb06156` | Kernel | Standalone ELF autoloader that reads autoload.txt from USB or /data and sends listed payloads to elfldr. | `2026-12-08 00:48:48 UTC+8` | [itsplk/ps5-unified-autoloader](https://github.com/itsplk/ps5-unified-autoloader) |
| **PS5 Web File Manager** | `v1.18` | Files | Web-based file manager for jailbroken PS5. Serves a browser UI over HTTP so you can browse, transfer, and manage files on the console's internal storage from any device on the LAN. | `2026-12-23 01:27:12 UTC+8` | [owendswang/ps5-web-file-manager](https://github.com/owendswang/ps5-web-file-manager) |
| **ps5-app-dumper** | `v2.10` | Backup | Dumps installed PS5 apps to USB or internal storage in fakepkg/folder format. Reads config from /data/ps5-app-dumper/config.ini. | `2026-10-03 09:11:22 UTC+8` | [echostretch/ps5-app-dumper](https://github.com/echostretch/ps5-app-dumper) |
| **ps5-date-time-sync** | `v1.0.0` | Tools | Automatically restores the system date and time using public NTP servers | `2026-08-24 22:44:14 UTC+8` | [kerrdec97/ps5-date-time-sync](https://github.com/kerrdec97/ps5-date-time-sync) |
| **ps5-disk-space-analyzer** | `v1.6.2` | Tools | Storage usage by folder, game and file; delete, move, export report | `2026-12-04 09:44:33 UTC+8` | [igorwojda/ps5-disk-space-analyzer](https://github.com/igorwojda/ps5-disk-space-analyzer) |
| **ps5-dump-forge** | `v0.7.2` | Backup | A toolkit for working with PS5 game dumps | `2026-12-23 18:30:33 UTC+8` | [quer3q/ps5-dump-forge](https://github.com/quer3q/ps5-dump-forge) |
| **ps5-exporter** | `v0.3.2` | Tools | Prometheus exporter for a jailbroken PS5 | `2026-12-09 16:00:34 UTC+8` | [marice/ps5-exporter](https://github.com/marice/ps5-exporter) |
| **ps5-fan-control** | `v0.3` | Tools | Standalone PS5 fan controller with a configurable target temperature. | `2026-08-09 00:39:00 UTC+8` | [owendswang/ps5-fan-control](https://github.com/owendswang/ps5-fan-control) |
| **ps5-homeassistant** | `v0.3.0` | Tools | Makes your PS5 a Home Assistant device over MQTT: sensors, notifications, controls | `2026-10-23 18:00:14 UTC+8` | [marice/ps5-homeassistant](https://github.com/marice/ps5-homeassistant) |
| **ps5-linux-loader** | `v2.5` | Kernel | Linux payload implementing HV exploits to run a custom bootloader. | `2026-09-05 16:40:09 UTC+8` | [ps5-linux/ps5-linux-loader](https://github.com/ps5-linux/ps5-linux-loader) |
| **ps5-payload-manager** | `v0.6.6` | Tools | A modern, web-based dashboard to easily manage, import, and automatically load payloads on your PS5. | `2026-12-05 08:31:07 UTC+8` | [itsplk/ps5-payload-manager](https://github.com/itsplk/ps5-payload-manager) |
| **ps5-smbd** | `v0.3.0` | Tools | SMB (Windows file sharing) server for /data and /mnt; login ps5/ps5 | `2026-11-01 03:42:13 UTC+8` | [marice/ps5-smbd](https://github.com/marice/ps5-smbd) |
| **ps5-syslang** | `v0.3b` | Tools | ShellUI language-switching payload for changing the PS5 system language, including on region-locked consoles. | `2026-12-22 23:31:46 UTC+8` | [owendswang/ps5-syslang](https://github.com/owendswang/ps5-syslang) |
| **ps5-web-browser-fullscreen** | `v0.1b` | Tools | Make PS5 web browser opens in fullscreen mode | `2026-11-10 15:54:49 UTC+8` | [owendswang/ps5-web-browser-fullscreen](https://github.com/owendswang/ps5-web-browser-fullscreen) |
| **ps5debug-NG** | `1.3.4` | Network | PS5 debugger payload — userland TCP wire-protocol server hosted inside SceShellCore. | `2026-12-25 22:40:23 UTC+8` | [pharaoh2k/ps5debug-ng](https://github.com/pharaoh2k/ps5debug-ng) |
| **PS5Save** | `v4` | Backup | USB save backup utility for jailbroken PS5’s | `2026-11-29 22:59:46 UTC+8` | [heni0xyz/ps5save](https://github.com/heni0xyz/ps5save) |
| **PS5upload** | `v14.0.11` | Backup | Integrated PS5 file, mount, save-management, monitoring, and remote package-install payload with a companion desktop client. | `2026-12-27 20:55:43 UTC+8` | [phantomptr/ps5upload](https://github.com/phantomptr/ps5upload) |
| **PSWloader** | `v1.4.22` | Kernel | Boots a custom UEFI to run Windows 11 natively on PS5 | `2026-12-27 03:26:56 UTC+8` | [mr-native/pswloader](https://github.com/mr-native/pswloader) |
| **ShadowMount+** | `1.17beta13b` | Installer | Fully automated background 'Auto-Mounter' payload for jailbroken PS5. Watches scan folders for game folders and .ffpkg/.exfat/.ffpfs/.ffpfsc images, auto-mounts them, stages sce_sys + appmeta + trophy data, and registers them on the home screen. | `2026-12-24 01:28:46 UTC+8` | [drakmor/shadowmountplus](https://github.com/drakmor/shadowmountplus) |
| **shsrv** | `v0.20` | Network | Telnet server on :2323 with 42 POSIX-ish commands plus hbldr (launch unsigned ELF with full A/V) and hbdbg (gdb-style debugger). | `2026-08-03 00:41:01 UTC+8` | [ps5-payload-dev/shsrv](https://github.com/ps5-payload-dev/shsrv) |
| **singleDPI** | `0.2.2` | Installer | Standalone DPI payload accepting TCP 9090 JSON package-install requests and an experimental 12800 URL endpoint. | `2026-10-03 01:58:30 UTC+8` | [maxmilu/ps5-direct-package-installer](https://github.com/maxmilu/ps5-direct-package-installer) |
| **unrar_ps5** | `v1.4.0` | Installer | On-console archive extraction payload for 7z and RAR files, with configurable installation layouts. | `2026-06-18 22:24:15 UTC+8` | [bizkut/unrar-ps5](https://github.com/bizkut/unrar-ps5) |
| **WebKit-Autoloader-Installer** | `v0.9.0` | Kernel | Installs WebKit Autoloader on homescreen (FW 7.00-13.60) | `2026-12-08 01:53:09 UTC+8` | [itsplk/ps5-webkit-autoloader](https://github.com/itsplk/ps5-webkit-autoloader) |
| **websrv** | `v0.34` | Network | HTTP server on :8080 serving a homebrew launcher page. Pairs with the homebrew bundles distributed by ps5-payload-dev. | `2026-08-03 03:51:42 UTC+8` | [ps5-payload-dev/websrv](https://github.com/ps5-payload-dev/websrv) |
| **WelcomeHubActivator** | `v1.4.0` | Tools | A PS5 ELF payload that enables the Welcome Hub. | `2026-12-26 15:43:07 UTC+8` | [ghost1372/welcomehubactivator](https://github.com/ghost1372/welcomehubactivator) |
| **zftpd** | `v1.8.1` | Files | Zero-copy FTP/HTTP server. | `2026-12-26 19:22:28 UTC+8` | [seregonwar/zftpd](https://github.com/seregonwar/zftpd) |
<!-- PAYLOADS_END -->

## Support & Suggestions

If you have suggestions for a new payload or a payload is mis-categorised, please open an issue.
