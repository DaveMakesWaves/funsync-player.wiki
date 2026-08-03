# Audience Broadcast (experimental)

Drive a whole room's Handys from one FunSync instance — built for streamers who share their screen to a group over Discord, Twitch, or similar, where everyone watching has a Handy.

> **Status: experimental.** This is the newest part of the app. Connections can be flaky and temperamental, and it needs more real-world testing — expect rough edges.

## How it works

FunSync is purely the haptic multiplexer — the **video and audio travel over your normal screen share** (Discord/Twitch/Telegram). Viewers watch your stream; FunSync drives their devices in sync with what you're playing.

- Viewers do **not** install FunSync. They send you their **Handy connection key** (e.g. over Discord DM).
- You paste those keys into your room; from then on every viewer's Handy follows whatever you play, pause, seek, or switch to.
- There is no public room list or lobby — a room exists only on the streamer's machine.

## Handy-only

Viewer devices must be Handys. The Handy is cloud-controlled, which is what lets someone else's app reach it over the internet — local devices (OSR/SR6, Buttplug/Intiface toys) have no cloud behind them and can't be driven remotely. That's a hardware limitation, not an app one.

## Running a room

1. **Devices → Audience** tab → **Create Room**. A separate pop-out window opens — this is the control surface. Keep it on a second monitor or minimized so your main window stays screen-share-safe.
2. Paste each viewer's connection key into the add form. As each connects, your currently loaded script is uploaded to their device and playback syncs at the current position.
3. Play normally. Pause pauses everyone; switching videos re-arms every viewer with the new script; removing a viewer stops their device.

**Per-viewer controls** (each viewer card):
- **Offset slider** — compensates for that viewer's stream latency (everyone's Discord delay differs).
- **Buzz test** — flashes the screen and pulses that one viewer's device; the viewer reports how far apart the flash and the buzz felt, and you dial their offset until they line up.
- **Remove** — disconnects that viewer and stops their device.

**Privacy**: the **Hide keys** toggle masks all connection keys as `••••••••` (on by default after your first session). Keys render in the pop-out only, never the main window.

**Ending the room**: close the pop-out window. All viewers disconnect and their devices stop. Your roster is remembered for next session so regulars are pre-listed (they still reconnect fresh each time).

## Indicators

While at least one viewer is connected, a **● Broadcasting to N** badge shows in the player top bar so you always know a room is live. Toasts announce viewer connects, disconnects, and errors (grouped when several join at once).

## Notes

- Your own Handy (on the Handy tab) keeps working as normal alongside the room.
- Viewers' devices use the script you're playing — per-viewer script variations aren't supported.
- The stream itself adds latency FunSync can't see; the per-viewer offset + buzz test are how you compensate.
