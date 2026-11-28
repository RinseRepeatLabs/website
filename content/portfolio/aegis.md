---
title: "Aegis"
headline: "A password vault that lives in your browser."
tagline: "A password vault that runs in the browser, offline on this device, with no install and no account."
description: "Aegis is a password vault that runs in the browser. It works offline on this device with no install and no account, and keeps device linking, Freenet access and sync strictly opt-in."
platforms: ["Web", "Freenet"]
tech: ["Rust", "WebAssembly", "TypeScript", "IndexedDB", "Argon2id", "XChaCha20-Poly1305", "ML-DSA-65", "ML-KEM-768"]
featured: true
weight: 6
year: "2026"
timeline: "Live"
client: "Rinse Repeat Labs (in-house product)"
image: "/images/aegis.png"
webUrl: "https://imcmurray.github.io/Aegis/"
aboutUrl: "https://imcmurray.github.io/Aegis/welcome.html"
githubUrl: "https://github.com/imcmurray/Aegis"
freenetUrl: "https://freenet.org/open?via=local#CUzRTmveVzsTxBbpRbeTmrLr3q8HLpRSHQ8vSa2o3XDd/"
freenetKey: "CUzRTmveVzsTxBbpRbeTmrLr3q8HLpRSHQ8vSa2o3XDd"
---

## Overview

Aegis is a password vault that runs in the browser. Open the page, set a master passphrase and the vault works offline on this device, with no install and no account. It's Rinse Repeat Labs' own product. Linking another device, opening the vault through a Freenet peer and turning on sync are all optional, and none of them happen unless you choose them.

## Features

**Offline on this device**
The vault opens and works in the browser without a server or an account. Logins, labels, folders and one-time codes stay on the device.

**Encrypted backup and Recovery Kit**
Export an encrypted backup to move or restore a vault, and keep a Recovery Kit with its recovery secret stored separately.

**Opt-in device linking**
Connect another device only when you want to. Sync is opt-in; the vault does not sync by itself.

**Optional Freenet**
If you run a Freenet peer, you can open the vault through it. Freenet is never required.

**Quantum-ready sync and sharing**
Passwords stay sealed on the device. Sync and sharing add the second key. The vault, backups and the Recovery Kit are sealed with Argon2id and XChaCha20-Poly1305. Sync is signed with both Ed25519 and ML-DSA-65, and both signatures have to agree. Sharing uses both X25519 and ML-KEM-768, and both keys have to agree.

## How It Works

1. Open Aegis in your browser and create a vault, or open the one you already have
2. The vault stays on this device and works offline
3. Connect another device or a Freenet peer only when you choose

## Where to Find It

- **Open the vault in your browser:** [imcmurray.github.io/Aegis](https://imcmurray.github.io/Aegis/)
- **More information:** [imcmurray.github.io/Aegis/welcome.html](https://imcmurray.github.io/Aegis/welcome.html)
- **Source code:** [github.com/imcmurray/Aegis](https://github.com/imcmurray/Aegis)
