# Hermes Desktop for Linux (AppImage)

[![Build & Publish](https://github.com/ReqX/hermes-desktop-linux-appimage/actions/workflows/build-appimage.yml/badge.svg)](https://github.com/ReqX/hermes-desktop-linux-appimage/actions/workflows/build-appimage.yml)
[![Release](https://img.shields.io/github/v/release/ReqX/hermes-desktop-linux-appimage?label=latest%20appimage)](https://github.com/ReqX/hermes-desktop-linux-appimage/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)

Autonomous Linux x86_64 AppImage build pipeline for [Nous Research Hermes Agent](https://github.com/NousResearch/hermes-agent) desktop workspace.

---

## Overview

When this repository was created, official Hermes Agent desktop releases targeted macOS and Windows only; upstream has since added a Linux AppImage of its own (see below). This repository builds the Linux `x86_64` AppImage from upstream's own release tags using upstream's own build scripts, so it stays a faithful build of the source rather than a fork.

### Key Highlights
- **100% Upstream Source:** Builds directly from official `canary.*` tags of `NousResearch/hermes-agent` — the same commits upstream smoke-tests before a stable.
- **Reproducible & Ephemeral:** Compiled on stock GitHub-hosted runners from a clean checkout, with no pre-baked binaries.
- **Supply-Chain Integrity:** Verifies Git commit SHA against internal metadata stamps (`install-stamp.json`) and publishes SHA-256 checksums alongside every release.
- **Desktop Ready:** Single-file distribution ideal for immutable distributions (Bazzite, Fedora Atomic/Silverblue, SteamOS, openSUSE MicroOS) without host dependency pollution.

### Why this build is "light"

Upstream now ships a Linux AppImage too, about 1 GB — it did not when this repository started. Both are built from the same source and differ in one thing: theirs bundles a complete Hermes agent (Python runtime, virtualenv, TUI, web UI) so the app can run sessions locally. This build is the `light` variant — the GUI only (current file size on the [Releases](https://github.com/ReqX/hermes-desktop-linux-appimage/releases) page):

| | Official AppImage | This build |
|---|---|---|
| Size | ~1 GB | a fraction of that |
| Contains | Electron + full local agent | Electron + GUI |
| Autonomy | Sessions, tools and shell run on **your machine** | All of it runs on **your gateway server**; the app is a remote client |
| Best for | Users without a server | Users who already run Hermes on a server (homelab, VPS, Tailscale) |

If you want a self-contained local agent, use the official build. If you run Hermes on a server and only need the GUI, this one does the same job in a fraction of the download.

---

## Installation & Updates via Gear Lever

On immutable Linux distributions such as **Bazzite** or any modern desktop with [Gear Lever](https://github.com/mijorus/gearlever) installed:

1. Download the latest `Hermes-Desktop-x86_64.AppImage` from [Releases](https://github.com/ReqX/hermes-desktop-linux-appimage/releases).
2. Open **Gear Lever** and import the AppImage, then **Move to app menu**.
3. Open the entry's **Update** section. Gear Lever has already read the update source from the AppImage itself: the description reads *This application includes update information provided by the developer*, and the source is `ReqX/hermes-desktop-linux-appimage`.

Nothing to configure. Gear Lever checks for new releases from this repository, replaces the binary, and keeps the desktop integration.

AppImage built before this was embedded: set the update source by hand once — manager `GithubUpdater`, repository `ReqX/hermes-desktop-linux-appimage`, filename `Hermes-Desktop-x86_64.AppImage.zsync`, pre-releases off. After the first update the AppImage carries the source itself.

---

## Connecting to Hermes (Remote Gateway Mode)

Hermes Desktop operates natively as a remote client:

1. Launch **Hermes Desktop**.
2. On first run, select **Connect to existing Hermes**.
3. Provide your gateway or reverse proxy endpoint (e.g. `https://hermes.example.com` or local Tailscale FQDN).
4. Authenticate using your gateway credentials. 

All agent tools, shell executions, and models execute securely on your remote server; the AppImage serves purely as a lightweight, reactive GUI workspace.

---

## Manual Verification

Checksums are published with every release. To verify your downloaded package:

```bash
sha256sum -c Hermes-Desktop-x86_64.AppImage.sha256
```

---

## Build Automation Details

The workflow in `.github/workflows/build-appimage.yml` runs on a daily schedule and on manual dispatch:

1. Resolves the newest upstream `canary.*` tag and exits early if that tag already has a release here.
2. Checks out the exact tag and runs upstream's own two-phase build (`scripts/bundles/desktop.py --variant light`), using the toolchain versions pinned by upstream — nothing in this repo pins compilers or runtimes.
3. Verifies the commit embedded in the AppImage (`install-stamp.json`) matches the tag, publishes the AppImage with a `.sha256` checksum and a provenance file.

The authoritative description of any given build is the workflow file itself and the `Hermes-Desktop-build-provenance.json` attached to each release, not this page.

---

## License

This project is licensed under the [MIT License](LICENSE).  
Hermes Agent is developed and maintained by Nous Research. This repository is an independent community distribution created and maintained by [Mike Grossmann (ReqX)](https://github.com/ReqX).
