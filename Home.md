# FunSync Player Wiki

Welcome to the FunSync Player documentation. FunSync is a free local desktop video player built for funscript playback with device synchronization.

This wiki describes **v0.10.0**.

## New in v0.11.0

- **[[Script Player]]:** play a script with no video, and keep it playing while you watch something else
- **[[EroScripts Tab]]:** browse, search and save feeds, filter by tags, and download a post's script and its video into your library
- **Every axis at once** in the [[Script Editor]], with New axis, combined files and Export, and a 3D device simulator
- **[[Load from URL]]** plays in FunSync's own player
- **X and Z into the next video** ([[Orgasm Switch]], [[Edge Hold]]): a new video resets them, or keep them on
- **VR:** fisheye 180 the right way up, zoom without Ctrl, and Flat view on the phone ([[VR Support]])
- Favourites, Disable, playlists that follow a category or folder, playlist covers ([[Library]], [[Playlists]])

## Quick Links

- [[Getting Started]] — Installation (incl. portable build) and first-time setup
- [[Player]] — Video playback, controls, heatmap, chapters, subtitles
- [[Pop-out and Mini Player]] — Detached player window + corner mini player
- [[Library]] — Managing your video library, sources, filters, folder browse, collections, categories, custom thumbnails
- [[Video Options]] — The per-video dialog: organise, tags, script, subtitles, offset, thumbnail, VR, file
- [[Tags]] — Tags from you, EroScripts, the script file and Stash, and the library's Tags filter
- [[Playlists]] — Sequential playback, resume where you left off, watched state and progress
- [[Find Duplicates]] — Find copies of the same video and get the space back
- [[Device Setup]] — Connecting the Handy, Buttplug.io, TCode, Autoblow and fuck machines
- [[Orgasm Switch]] — Hold X for a looping finisher (a script or a pattern), or press-to-finish
- [[Edge Hold]] — Hold Z to stop every device while the video plays on, or play a pattern
- [[Pattern Library]] — 78 stroke patterns + 6 simple shapes for the editor, X, Z and the Gap Filler
- [[Audience Broadcast]] — Drive a whole room's Handys from one stream (experimental)
- [[Script Association]] — Single axis, multi-axis, custom routing
- [[Script Editor]] — Built-in OFS-style funscript editor
- [[Script Variations]] — Managing multiple script versions per video
- [[VR Support]] — Streaming to Quest via HereSphere + device sync
- [[Web Remote]] — Control FunSync from your phone on the same WiFi
- [[Session Card]] — Status card + VR ↔ Web Remote handover
- [[Gap Auto-Skip]] — Automatic gap detection and skipping
- [[Gap Filler]] — Play gentle strokes through blank stretches instead of skipping them
- [[Motion Smoothing]] — PCHIP/Makima interpolation for Buttplug and T-Code devices
- [[EroScripts Integration]] — Search and download scripts from EroScripts
- [[Stash]] — Read-only link to your own Stash server
- [[Multi-Language]] — Eight UI languages, auto-detect on first launch
- [[Keyboard Shortcuts]] — Full list of keyboard controls, and global hotkeys
- [[Troubleshooting]] — Common issues and fixes

## Features Overview

- Video player with heatmap seek bar, thumbnail preview, chapters, subtitles, A-B loop
- **Pop-out player window + mini player** — watch on a second screen or in a corner while browsing
- **Orgasm Switch** (X) — one-key looping finisher, a script or a pattern (hold-to-ride or press-to-finish)
- **Edge Hold** (Z) — stop every device while the video plays on, or play a pattern instead
- **Pattern library** (v0.10.0) — 78 stroke patterns in 10 groups plus 6 simple shapes, for the editor's Fill with pattern, X, Z and the Gap Filler
- **Video options** (v0.10.0) — one dialog per video with everything you can set for it, and Undo
- **Tags** (v0.10.0) — your own, the EroScripts post's, the script file's and Stash's, with a Tags filter in the library and on the phone
- **Stash** (v0.10.0) — read-only link to your own Stash server: titles, performers, studios, ratings, markers, groups
- **Find duplicates** — copies graded by how sure the evidence is; spares go to the Recycle Bin, never deleted outright
- **Global hotkeys** (v0.10.0) — play/pause, Orgasm Switch and Edge Hold from any app
- **Audience Broadcast** (experimental) — one streamer drives every viewer's Handy over Discord/Twitch
- **Shuffle everywhere** — library, categories, playlists and queue; custom thumbnails (pick a frame or upload an image)
- **Two interface styles** — Classic and Modern (same palette, added depth and polish), each in light and dark, at an **interface size** from 80 to 150%
- **Portable Windows build** — run from a USB stick, data travels with the exe
- Library with thumbnail grid/list, **folder-tree browse mode**, search, filters, playlists, categories, collections
- Drag-to-reorder sources, per-source enable/disable, hot-plug drive detection, overlap warnings
- Built-in script editor with beat detection, pattern fill, modifiers, selection tools, multi-script selector, snap-to-frame, and a pop-out window
- The Handy (native WiFi, incl. the Handy 2) + Buttplug.io (700+ devices, incl. fuck machines) + TCode (OSR2/SR6) + Autoblow
- Multi-device support with per-device script routing and per-video sync offsets
- VR content server for Quest standalone (HereSphere) + device sync through HereSphere's timestamp server
- **Web Remote** — phone-friendly library access with device sync over LAN, installable as a PWA; mirrors the desktop's language automatically
- **Session status card** with VR ↔ Web Remote last-wins handover and 50-entry history
- EroScripts integration for script discovery, download and post tags
- Gap auto-skip with countdown or manual button
- Script variations with one-key switching
- External drive hot-plug detection; a missing file never removes your pairings, playlists or categories
- **Multi-language UI** — English, 中文, 日本語, 한국어, Deutsch, Español, Français, Русский (auto-detected on first launch, change any time in Settings → Appearance)
- **In-app bug reporting** — Settings → Help → Report a problem opens a dialog that bundles diagnostics for a GitHub issue; nothing leaves your machine without your click
- **Settings: Sources / Playback / Editor / Appearance / Data / Security / Help** — a rail of areas down the left (long areas list their groups too) covering library sources and Stash, playback tuning, the editor's position keys, theme, size and language, backup/restore, import/export and duplicates, log privacy, and help/diagnostics/about. See [[Getting Started#settings]]
- Automatic rolling backups (Settings → Data → Backup & Recovery): snapshots as you make changes, before anything destructive, at startup and on quit
- **Cross-platform** — Windows (.exe NSIS installer and portable exe) and Linux (.AppImage); same backend, same locales, same web remote
