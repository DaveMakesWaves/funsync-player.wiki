# Web Remote

Control FunSync from your phone on the same WiFi. The web remote lets you browse your desktop's library, pick a video, and drive every device connected to your desktop — all from the phone, no native app install required.

## Quick Start

1. Start FunSync on your PC as normal (the backend starts with it).
2. Click **Web Remote** in the nav bar. The window shows the address and a **QR code**.
3. On your phone (same WiFi), scan the QR code with the camera, or open a browser and type the address:
   `http://<PC-LAN-IP>:5123/remote/`
   where `<PC-LAN-IP>` is your PC's local IP address (e.g. `192.168.1.119`).
4. Your library loads instantly — browse, search, play.
5. When you pick a video, the PC-connected devices (Handy / Buttplug / TCode / Autoblow) sync to it automatically.

## Install as a PWA (home-screen launcher)

After the first visit, add the page to your phone's home screen:
- **iOS (Safari)**: Share → Add to Home Screen.
- **Android (Chrome)**: Menu ⋮ → Install app / Add to Home Screen.

You get a native-feeling launcher icon. No store install, no account.

## What works from the phone

- **Library**: thumbnails, search, **Sort** (name, date added, duration, speed) and **Filters** (match status, VR, and since v0.10.0 **Tags**: the same Tags filter as the desktop, see [[Tags]]). **Play all** and **Shuffle** play what is shown.
- **Refresh**: the browse view's refresh button asks the desktop to rescan its sources (v0.8.1) — files you just dropped into a source folder appear on the phone within a few seconds, without touching the desktop.
- **Groupings**: collections, playlists, categories (view-only — create and edit on the desktop).
- **Folder browse**: flip into hierarchy mode, navigate your source tree.
- **Speed stats**: average / max stroke speed as coloured badges.
- **Play / pause / seek**: tap the timeline.
- **Device sync**: every device connected to the PC drives from the phone's playback.

## New in v0.11.0

- **Flat view for VR videos:** watch a VR video on the phone without a headset. Drag with one finger to look around and pinch to zoom; a tap still shows the controls.
- **Subtitles inside MKV and MP4 files** play on the phone too (the **CC** button, before Fullscreen).
- **The Orgasm and Edge buttons** say **Starting on the Handy…** until the Handy really plays the finisher, and keep holding if your thumb slides off the button.
- The Modern look to match the desktop, and one clear cross in the search field.

## New in v0.9.0 (Web Remote 2.0)

The phone side was rebuilt:

- **Custom player** rather than the browser default
- **Queue control** from the phone: see what is coming, reorder it, add and remove
- **Orgasm Switch** can be triggered remotely
- **Per device offset** sliders, so you can nudge sync without walking back to the desktop
- **Light theme**, and it follows your desktop theme choice
- **Search and sort match the desktop exactly**, same algorithm and same options, so a search that works on one works on the other

## New in v0.10.0

- **The Tags filter** in the filter sheet, returning the same videos as the desktop's.
- **An Edge button** next to the Orgasm button, for [[Edge Hold]].
- Variations you added by hand, and the variation you pinned as the default, show on the phone.
- Playlists play in their own order, and numbered names sort naturally ("Clip 2" before "Clip 10").
- A short search no longer matches almost the whole library, and the search box has one clear button.
- Category, playlist and Mark as VR / Flat changes on the desktop reach the phone straight away.
- When a phone session ends, the PC's own video goes back to its own script and axes.

## New in v0.9.2

- **Devices no longer play on through a seek stall.** During a network seek the phone's video goes quiet while still reporting itself as playing, so the desktop kept driving your toys along the old timeline and then snapped. The desktop now treats a stalling phone as paused and stops on silence.
- **Seeking is quicker.** Dragging the seek bar is UI-only until you let go — it used to fire a fresh seek on every finger movement, each one cancelling the last one's downloads.
- **Controls respond immediately** instead of after a dead quarter-second.
- **Fall back to your browser's own player.** Under the video there is a **Use browser controls** button. It hands the video back to the browser — stock chrome, the browser's own seeking, nothing of ours in between — for when the custom controls misbehave on your phone. The setting is per device, and switching keeps your position. You lose what lives in the overlay: chapter markers, the gap-skip chip and the double-tap ±10s gestures. Device sync is unaffected either way.

## Device sync under the hood

- The phone streams the video via HTTP Range from the same backend that serves the VR content server.
- Timestamp events flow from the phone's `<video>` back to the desktop over the WebSocket at `/api/remote/sync`.
- The desktop's sync engines (Handy / Buttplug / TCode / Autoblow) bind to the remote timestamp stream exactly like they bind to a local video.
- Per-device offsets still apply — tune them on the desktop's Sync tab.

## Language mirrors your desktop

The web remote auto-fetches the desktop's current language when it loads. Whatever you have set in **Settings → Appearance → Language** on the desktop is what your phone sees — no separate picker on the phone.

How it works:

1. Phone opens the remote URL.
2. Renderer fetches `/api/remote/locale` (the backend reads `config.json` for `settings.player.language`).
3. Renderer fetches `/locales/<lang>.json` and activates that bundle.
4. Static markup is translated via `data-i18n*` attributes; dynamic strings use the same `t()` mechanism as the desktop.

If you change the desktop's language while the phone is connected, **reload the phone** to pick up the new language. Live-sync from desktop → phone over the existing WebSocket isn't wired up yet (intentionally out of scope for the v1 i18n rollout).

The phone falls back to English if the backend can't read `config.json` (very first launch before any language was saved, or permissions issue).

See [[Multi-Language]] for the full list of supported languages.

## Mutex with VR

FunSync enforces a "last wins" handover between VR and the web remote. When the phone connects while VR is active (or vice versa), the losing side's bridge is torn down cleanly and a toast on the desktop shows the handover. Devices stay bound to exactly one source at a time.

The [[Session Card]] on the desktop visualises which source is currently in charge.

## Search quality

The phone uses the same search module as the desktop library: token-based fuzzy matching, diacritic folding, separator normalisation, position-aware scoring. Exact-title matches always float to the top.

Phone keyboard quirks handled:
- No auto-capitalisation
- No autocorrect
- Enter dismisses the keyboard
- 120 ms debounce so swipe-typing doesn't rebuild the grid on every intermediate keystroke

## Troubleshooting

**Phone can't reach the URL**
- Check the PC and phone are on the same WiFi (not a guest network).
- On Windows, allow the PC's firewall to let port 5123 accept inbound connections.
- Use the exact address shown in FunSync's Web Remote window (or scan its QR code): it picks the LAN interface for you.

**Library shows but video doesn't play**
- Make sure the video file is playable on the desktop first — if the desktop can't open it, the phone can't either.
- H.265/HEVC support varies by phone; H.264/AVC is most compatible.

**Devices don't react**
- Confirm the device is connected and working on the desktop.
- Check the desktop session card — the green device pills indicate which devices are currently being driven.
- Check the desktop's offset tab — the total effective value is shown per-device when VR or the remote is active.

**"Another source is active" toast on the desktop**
- Mutex did a handover. The earlier source has been disconnected cleanly. To reverse, reconnect the losing side manually.

## Limitations

- Read-only for groupings (collections / playlists / categories) — create and edit them on the desktop.
- No file uploads.
- No funscript editing from the phone.
- Only one phone or VR headset at a time drives devices. (Two phones can view; only one can "take over" device sync.)
- [[Stash]] Groups are not on the phone yet.
