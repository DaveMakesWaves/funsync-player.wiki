# Orgasm Switch

Hold one key to swap every connected device onto a short, looping "finisher" script mid-video — release to snap back to the main funscript. Modeled on MultiFunPlayer's feature of the same name.

## Setup

1. Pick a finisher script: **Settings → Playback → Orgasm script** → browse to any `.funscript`.
2. That one script is global — it's reused for every video (MFP-style). Clear it with the ✕ next to the picker.
3. Press and hold **X** during playback.

If you hold X with no script configured, a toast reminds you to set one.

## Two modes (v0.8.1)

**Settings → Playback → X key behaviour**:

- **Hold to ride** (default) — hold X to loop the finisher, release to return to the main script at the current video position. The video keeps playing underneath the whole time — nothing pauses. Built for edging.
- **Press to finish** — tap X once to start the finisher looping, tap again to **stop the devices entirely**. No snap-back to the main script; it's meant for actually finishing. Key release is ignored in this mode.

## Edge Hold — the opposite, on Z (v0.9.2)

Hold **Z** and every device stops while the video carries on playing. Release and your script picks back up, in sync, at the current position. It is deliberately next to X so edging and finishing sit together.

- Works with Handy, Buttplug and T-Code
- **Settings → Playback → Edge Hold** switches it to press-to-toggle, the same choice X has
- Pressing X while edging hands over to the finisher cleanly — the edge releases first so the Orgasm Switch's own restore works properly

## Device support

Works with **The Handy**, **Buttplug.io** devices, and **T-Code (OSR2/SR6)** simultaneously — whatever is connected gets the finisher. Main stroke axis only (multi-axis finisher bundles may come later).

- **The Handy** plays the finisher through the same cloud path as normal playback: the script is uploaded once (expect a brief pause on the very first press per session — it's cached after that) and the device loops it on its own.
- **Buttplug / T-Code** devices are driven live on a loop clock that's independent of the video position.
- **Over Bluetooth, movement is smooth as of v0.9.1.** The switch used to ask Bluetooth devices to complete a move in less time than a Bluetooth round trip takes, so they were retargeted before finishing and bumped in place instead of stroking. WiFi connections were never affected, which is why the same device could feel fine on one connection and broken on the other.

## Details worth knowing

- The finisher respects your per-device **Output Limit** sliders (v0.8.1) and the Handy's Stroke Range — it can't push a device past ranges you've configured.
- On release (hold mode), the main script re-anchors at the current video time. On the Handy there can be a sub-second gap while the cloud switches scripts back.
- **Releasing into a blank section of script now stops the device (v0.9.1).** Previously the main script had nothing to say at that point, so a vibrator, rotator, e-stim unit or machine simply held whatever the finisher had left it on — most noticeable straight after the finisher, which ends at a sustained high level. Strokers are deliberately left parked where they are rather than snapped to zero, since a stationary stroker is harmless and jerking it to the bottom on every release would be worse.
- A hold longer than ~10 minutes ends with the device stopping (the looped upload has a finite length).
- The X key is ignored while the script editor is focused, so editor work can't trigger it.
