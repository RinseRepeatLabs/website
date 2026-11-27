---
title: "Freenet Explorer"
headline: "See everything your Freenet node is hosting."
tagline: "A live, local-only browser for everything your Freenet node hosts, published on Freenet itself."
description: "Freenet Explorer is a live, local-only browser for everything your Freenet node is hosting: chat rooms, websites, blogs, feeds, images, git repos and file chunks, plus a forensic read of whatever it can't decode. It runs on your own machine and is published on Freenet."
platforms: ["Freenet", "Linux"]
tech: ["Python", "SQLite", "JavaScript", "BLAKE3", "CBOR", "Freenet"]
featured: true
weight: 7
year: "2026"
timeline: "Live"
client: "Rinse Repeat Labs (in-house product)"
image: "/images/freenet-explorer.png"
freenetUrl: "https://freenet.org/open#AzsnFRuJEz6ZkuMvxYRioxnsYPu5iciQ33yYa7Dvuc1a/"
freenetKey: "AzsnFRuJEz6ZkuMvxYRioxnsYPu5iciQ33yYa7Dvuc1a"
---

## Overview

Freenet Explorer is a live browser for everything your Freenet node is hosting. Freenet is a peer-to-peer network with no central servers, and your node quietly stores and relays pieces of it. Freenet Explorer shows you what those pieces are: chat rooms, websites, blogs, feeds, images, git repos and file chunks, plus a forensic read of whatever it can't decode. It runs entirely on your own machine, and it's published on Freenet itself. It's Rinse Repeat Labs' own product.

## Features

**Live grid**
Everything your node hosts, sorted into readable content (websites, chat, blogs, feeds, media, git, structured data) and a sealed & empty group (encrypted data, file chunks, placeholders).

**Mine**
Marks what you published or changed, using only local evidence: your website signing keys and your node's own logs.

**Links map**
Every URL and freenet: link found in decoded content, grouped by host. Nothing is ever fetched from your IP; links are shown as text.

**Reassemble**
Joins multi-part files and split videos back together, checking every piece's hash, so you can watch or download them.

**Keep and Remove**
Keep saves anything as a real file that outlives the node's cache, and nothing is re-shared to the network. Remove deletes the explorer's copy of a contract, site or reassembled file, and it's never fetched again.

**Private by design**
It binds to 127.0.0.1 only, with no server, account or telemetry. Content from strangers is sandboxed, images stay blurred until you reveal them, and a child-safety quarantine deletes anything that matches known indicators.

## How It Works

1. Install Freenet and start your node
2. Open the Freenet Explorer page on Freenet and download the source
3. Run `./run.sh` and open `http://127.0.0.1:8787/` to browse what your node hosts

## Where to Find It

- **On Freenet:** [Freenet Explorer on Freenet](https://freenet.org/open#AzsnFRuJEz6ZkuMvxYRioxnsYPu5iciQ33yYa7Dvuc1a/) (opens in your own Freenet node, or in your browser through try.freenet.org if you don't run one; contract key `AzsnFRuJEz6ZkuMvxYRioxnsYPu5iciQ33yYa7Dvuc1a`)
- **Get Freenet:** [freenet.org](https://freenet.org)
