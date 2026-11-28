---
title: "Staff Comms"
headline: "The staff channel that still works when everything else is down."
tagline: "Private, invite-only, end-to-end-encrypted staff announcements that keep working when your usual tools don't."
description: "Staff Comms is an experimental, invite-only announcement app. Admins post to everyone or to groups, staff read, react, comment and acknowledge on their phones, and the server only ever sees metadata, never the text."
platforms: ["Android", "iOS", "Desktop"]
tech: ["Rust", "Flutter", "Tauri 2", "Postgres", "ML-KEM-768", "ML-DSA-65", "UnifiedPush", "APNs"]
weight: 8
year: "2026"
timeline: "Experimental (in development)"
client: "Rinse Repeat Labs (in-house experiment)"
image: "/images/staff-comms.png"
---

## Overview

Staff Comms is a private, invite-only announcement channel for a team. It is built to keep working when the usual workplace tools are down. Admins post announcements to everyone or to specific groups, and staff get them on their own Android or iOS phones, where they can react, comment and acknowledge. Every announcement is end-to-end encrypted, so the server handles delivery and metadata but never sees the text.

This is a **development / experimental project**. It runs in a dev environment, and it isn't offered as a product yet.

## Why We Built It

When a major cloud outage takes email and chat down, the people who most need an update can't get one. Staff Comms is hosted outside that failure domain on purpose. It is a small, separate channel with one job: getting announcements to staff and confirming they arrived.

## Features

**Announcements to everyone or to groups**
Admins post to the whole organisation or to departments. A post can be marked urgent, and it can ask staff to acknowledge it.

**Read, react, comment, acknowledge**
Staff respond from the app. Admins see engagement for each post: delivered, read and acknowledged counts, a breakdown of reactions, and comments.

**Invite-only enrolment**
New members join through an invite link or a QR code, and each device gets its own keys. Admins can see users, their devices and platforms, and can revoke a device.

**Locked by default**
The member app sits behind a biometric or device-credential lock, and notifications stay hidden on a secure lock screen.

**Content-free push**
Push notifications are only wake-up signals. On iOS, the phone itself decrypts the announcement, so the push service only ever carries "New announcement".

## How It's Built

- **Server:** Rust (axum) with Postgres, posts and replies over a WebSocket sync stream, and a hash-chained audit log
- **Crypto:** post-quantum hybrid. Signatures use Ed25519 + ML-DSA-65 and key exchange uses X25519 + ML-KEM-768. Each post is sealed once and then wrapped for each recipient device
- **Member app:** Flutter for Android and iOS, built on a shared Rust client core through flutter_rust_bridge
- **Admin console:** a Tauri 2 desktop app. Admins hold their own keys so they can decrypt engagement, which is why there is no web admin
- **Push:** UnifiedPush and APNs, with FCM built and ready behind go-live credentials

## Status

Experimental. The server, the admin console and the Android and iOS member apps work end to end in a dev environment. The next step is go-live hardening: production push credentials, off-platform backups, and testing on real iPhones. The source code is private for now.
