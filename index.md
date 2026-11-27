---
title: Privacy policy
---

# Privacy policy

Last updated: November 27, 2026

This policy covers the iPhone music app published by asdirk89 for self-hosted music servers (the final App Store name is not chosen yet). The app is a client for self-hosted music servers such as Navidrome. It is not made by or affiliated with the Navidrome project.

## The short version

The app talks only to the music server you sign in to. The developer does not run any server for this app and receives none of your data. There are no accounts, ads, analytics, tracking or third-party SDKs that collect data.

## What the app stores, and where

| Data | Where it is kept | Why |
| --- | --- | --- |
| Your server address, user name and password | The iPhone Keychain (password) and the app's private storage (address, user name) | To sign in to your server |
| A copy of your library (artists, albums, songs, playlists) and artwork | The app's private storage on your phone | So you can browse and play while your server is out of reach |
| Downloaded songs | The app's private storage on your phone | Offline listening |
| Play history and settings | The app's private storage on your phone | Stats, Home sections, and sending plays to your server later when you were offline |
| A diagnostics log | Phone memory only; cleared when the app restarts | Troubleshooting. Passwords, tokens and header values are removed before anything is logged |

Signing out clears the cached library. Deleting the app removes everything it stored.

## What the app sends, and to whom

- **Your music server only.** The app sends sign-in tokens, library requests, playlist and favorite changes, and plays you made. Your server may forward plays to ListenBrainz or Last.fm, but only if you turned that on in your server.
- **Apple, only through TestFlight while testing.** If you send feedback, screenshots or crash reports through TestFlight, Apple shares them with the developer under [Apple's TestFlight terms](https://www.apple.com/legal/internet-services/itunes/testflight/).
- **Nobody else.** The diagnostics log never leaves the phone unless you copy it yourself.

## Children

The app does not knowingly collect any data from anyone, including children.

## Changes and contact

If this policy changes, the new version will be posted at this same address with a new date. Questions: open an issue in [this page's GitHub repository](https://github.com/asdirk89/navidrome-app-privacy/issues), or use Send Beta Feedback in TestFlight.
