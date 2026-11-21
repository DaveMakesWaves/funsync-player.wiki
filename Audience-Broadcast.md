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

1. **Devices → Audience** tab → **Create Room**. A separate pop-out window (**Audience Room**) opens — this is the control surface. Keep it on a second monitor or minimized so your main window stays screen-share-safe. **Bring to front** finds it again; **End Room** closes it.
2. Paste each viewer's connection key into the add form, with an optional label. As each connects, your currently loaded script is uploaded to their device and playback syncs at the current position.
3. Play normally. Pause pauses everyone; a seek sends one stop and one play; switching videos, by hand or in Play All, re-arms every viewer with the new script (fixed in v0.10.0: viewers used to keep the old script); an editor save reaches viewers too; removing a viewer stops their device.

**Per-viewer controls** (each viewer card):
- **Offset** slider — compensates for that viewer's stream latency (everyone's Discord delay differs).
- **Test buzz** — flashes the screen and pulses that one viewer's device; the viewer reports how far apart the flash and the buzz felt, and you dial their offset until they line up. **Test all** buzzes everyone.
- **Resend** (v0.10.0) — connects that viewer's Handy again if it dropped, then sends it the current script.
- **Mute / Unmute** — rest one viewer's device without removing them.
- **Remove viewer** — disconnects that viewer and stops their device.

Each card shows the viewer's status: Connecting…, Uploading script…, Synced, Playing (with their round-trip time), Paused, Muted, or an error such as "The device didn't accept the script".

**Privacy**: the **Hide keys** toggle masks all connection keys as `••••••••` (on by default). Keys render in the pop-out only, never the main window. Treat a viewer's key like a password: it gives you full control of their device.

**Ending the room**: close the pop-out window. All viewers disconnect and their devices stop. Your roster is remembered for next session so regulars are pre-listed (they still reconnect fresh each time).

## Indicators

While at least one viewer is connected, a **● Broadcasting to N** badge shows in the player top bar so you always know a room is live. Toasts announce viewer connects, disconnects, and errors (grouped when several join at once).

## Notes

- Your own Handy (on the Handy tab) keeps working as normal alongside the room. Pasting your own key into the room is refused.
- Viewers **hold through buffering**: while your video stalls, their devices stop, and they pick up when it plays again (v0.10.0).
- Viewers **don't follow a phone or headset**: while the [[Web Remote]] or VR drives playback, the room shows "Stopped · viewers don't follow a phone or headset".
- At a playback speed other than 1×, viewers are stopped ("Stopped · 1.5× speed").
- Viewers' devices use the script you're playing — per-viewer script variations aren't supported.
- The stream itself adds latency FunSync can't see; the per-viewer offset + buzz test are how you compensate.
