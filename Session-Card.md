# Session Status Card

When VR or the web remote is driving playback, a compact status card docks bottom-right of the FunSync desktop window. It tells you at a glance what source is in charge, what's playing, and which devices are being driven. Hidden the rest of the time.

## Anatomy

- **Status dot** — colour indicates state:
  - 🔵 Idle (connected, no video)
  - 🟠 Preparing (script loading, Handy cloud upload)
  - 🟢 Playing (soft pulsing)
  - 🟡 Paused
  - 🟠 No-script (video playing but nothing to sync)
  - 🔴 Error
- **Source + identifier** — e.g. `Web Remote · 192.168.1.5` or `VR Companion · heresphere @ 127.0.0.1`
- **Current video name**
- **Progress bar** — time + duration
- **Active-device pills** — green when the device is receiving commands, neutral when connected but not driven
- **History icon** (clock) — opens the session history modal
- **Minimise button** — collapses to a thin edge-tab with the status dot; click the tab to re-expand

## Auto-minimise

The card auto-collapses when the script editor opens (the editor needs the space). Expanding is a single click. When the editor closes, the card restores its previous expanded/collapsed state.

## VR ↔ Web Remote mutex

FunSync allows one external source at a time to drive devices. When the other source connects, the currently-active one is torn down cleanly:

- VR was driving, phone connects → VR bridge disconnects, phone takes over, toast surfaces the handover.
- Phone was driving, VR companion connects → phone proxy resets, sync engines rebind to VR.
- Either way, a toast like `Web Remote took over from VR Companion` tells you what just happened.

This prevents the two sources from both feeding commands to the same device.

## History

The clock icon opens a modal listing the last 50 sessions, each with:
- Source (web remote / VR)
- Identifier
- Start time (shown relative: "today", "yesterday", or absolute)
- Duration
- Every video played during that session

Use **Clear history** to wipe the store.

Sessions only record if a video was played OR the session lasted over 5 seconds — prevents log spam from brief reconnects.

## What gets tracked

- Session start / end timestamps.
- Source and identifier.
- Every video transition during the session.
- Per-device "currently driving" state transitions.

All stored in `settings.sessions.history` locally — nothing leaves the machine.
