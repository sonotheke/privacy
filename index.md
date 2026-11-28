---
title: Privacy policy
---

# Privacy policy

Last updated: November 28, 2026

This policy covers Sonotheke, an iPhone music app published by asdirk89. It is a client for music servers you run or use yourself: Navidrome, Plex and Jellyfin. It is not made by or affiliated with Navidrome, Plex or Jellyfin.

## The short version

The app talks only to the music server you sign in to (Navidrome, Plex or Jellyfin), plus plex.tv if you sign in with Plex (see below). The developer does not run any server for this app and receives none of your data. There are no accounts, ads, analytics, tracking or third-party SDKs that collect data.

## What the app stores, and where

| Data | Where it is kept | Why |
| --- | --- | --- |
| Your server address, user name and sign-in secret | The iPhone Keychain (a Navidrome password, a Jellyfin or Plex sign-in token) and the app's private storage (address, user name). Jellyfin and Plex passwords are never stored; Plex's is typed only on plex.tv | To sign in to your server |
| A copy of your library (artists, albums, songs, playlists) and artwork | The app's private storage on your phone | So you can browse and play while your server is out of reach |
| Downloaded songs | The app's private storage on your phone | Offline listening |
| Play history and settings | The app's private storage on your phone | Stats, Home sections, and sending plays to your server later when you were offline |
| A diagnostics log | Phone memory only; cleared when the app restarts | Troubleshooting. Passwords, tokens and header values are removed before anything is logged |

Signing out clears the cached library and deletes the saved Keychain secrets (for Plex, both the server token and the plex.tv account token). Deleting the app removes everything it stored.

## What the app sends, and to whom

- **Your Navidrome server (only if you use Navidrome).** The app signs in with Navidrome's token method: each request carries a one-time token made from your password and a fresh random salt, so the password itself is never sent. The app also sends library requests, playlist and favorite changes, and plays you made. Your Navidrome server may forward plays to ListenBrainz or Last.fm, but only if you turned that on in your server.
- **plex.tv (Plex, only if you use Plex).** To sign in, the app creates a sign-in PIN with plex.tv, you approve it on plex.tv in Safari, and the app receives your Plex account token. It then reads your Plex user name and the list of servers on your account. It sends plex.tv a random identifier for this install and the app's name. Your Plex server receives your play counts and star ratings. Plex's own privacy policy applies to plex.tv.
- **Your Jellyfin server (only if you use Jellyfin).** Your password goes to your server once at sign-in. Afterwards the app uses only the token the server gives it.
- **Apple, only through TestFlight while testing.** If you send feedback, screenshots or crash reports through TestFlight, Apple shares them with the developer under [Apple's TestFlight terms](https://www.apple.com/legal/internet-services/itunes/testflight/).
- **Nobody else.** The diagnostics log never leaves the phone unless you copy it yourself.

## Children

The app does not knowingly collect any data from anyone, including children.

## Changes and contact

If this policy changes, the new version will be posted at this same address with a new date. Questions: open an issue in [this page's GitHub repository](https://github.com/asdirk89/navidrome-app-privacy/issues), or use Send Beta Feedback in TestFlight.
