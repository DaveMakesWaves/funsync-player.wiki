# Orgasm Switch

Hold one key to swap every connected device onto a short, looping "finisher" mid-video, and release to snap back to the main funscript. Modeled on MultiFunPlayer's feature of the same name. The finisher can be a script file or, since v0.10.0, a pattern from the [[Pattern Library]].

Its opposite, stopping every device while the video plays on, is [[Edge Hold]] on **Z**.

## Setup

**Settings (gear icon) → Playback → Orgasm Switch.**

1. **Source**: **Script file** (the default) or **Pattern**.
2. With **Script file**: next to **Orgasm Switch script**, click **Configure…** and pick any `.funscript`. That one finisher is global: it is reused for every video (MFP-style). Clear it with the ✕ next to it.
3. With **Pattern**: click **Set pattern…** and choose one (see [Pattern finisher](#pattern-finisher) below).
4. Press and hold **X** during playback.

If you press X with nothing set up, a toast reminds you to set it up.

### Multi-axis and routed finishers

The **Orgasm Switch Setup** window that **Configure…** opens works like the Associate Funscript window (see [[Script Association]]):

- **Single Axis**: one finisher script for every device.
- **Multi Axis**: a main script plus axis scripts for T-Code devices. The axis scripts should match the main script's length; shorter axes hold their last position.
- **Custom Routing**: a different finisher per device. The routed setup plays when every routed device is connected. If any is missing, the main script plays on a single axis until they reconnect.

## X key behaviour

**Settings → Playback → Orgasm Switch → X key behaviour**:

- **Hold to ride (return on release)**, the default: hold X to loop the finisher, release to return to the main script at the current video position. The video keeps playing underneath the whole time; nothing pauses. Built for edging.
- **Press to finish (stop after)**: tap X once to start the finisher looping, tap again to **stop the devices**. It does not return to the main script; it is meant for actually finishing. Key release is ignored in this mode.

## Pattern finisher

*v0.10.0.* With **Source: Pattern**, X loops a pattern from the [[Pattern Library]] instead of a script file. Your script choice is kept for when you switch back.

- The section shows a one-line summary with a small graph of the pattern, and **Set pattern…** opens the pattern drawer: Quick picks, Group, Pattern, Preview, Speed, Reverse, Range and Test. See [[Pattern Library#pattern-settings-for-x-z-and-the-gap-filler]].
- There is no default pattern. Until you choose one, X plays your script file as before.
- **Range → Follow the script** sizes the pattern to the script's own range around the current position, measured each time you press X.
- An **ending** (from *Endings and finishes*) plays once from the moment you press X, then holds its last position until you let go.

## Device support

Works with **the Handy**, **Buttplug.io / Intiface** devices and **T-Code (OSR2/SR6)** at the same time: whatever is connected gets the finisher.

- **The Handy** plays the finisher through the same cloud path as normal playback: it is uploaded once (expect a brief pause on the very first press in a session; it is cached after that) and the device loops it on its own. A hold longer than about 10 minutes ends with the device stopping, because the looped upload has a finite length.
- **Buttplug / T-Code** devices are driven live, on a loop clock that is separate from the video position. Over Bluetooth, movement is smooth since v0.9.1.
- **Flywheel machines** (Hismith, Auxfun and other Oscillate devices) follow the loop since v0.10.0, ramping up from the press and never past your Max.
- **E-stim** is never driven by the finisher loop.

## Into the next video (v0.11.0)

By default a new video ends X, as a second press does, and the new video's script plays. **Settings → Device motion → Orgasm Switch → Keep X on into the next video** keeps the finisher playing instead (handy while a queue plays on). A faint note on the video says how to start its script: **Release X to start the script** (held) or **Press X to stop the device** (toggled). A video started from the phone or a headset always ends X.

Changing variation (**V**) while X is held waits too: the finisher plays on, and letting go puts the new variation on.

## Other ways to trigger it

- **Global hotkey**: Settings → Playback → **Global hotkeys** → **Orgasm Switch** works while another app has focus or FunSync is minimised. From a global hotkey it always toggles: press to start, press again to stop. See [[Keyboard Shortcuts#global-hotkeys]].
- **Phone**: the [[Web Remote]]'s player has an Orgasm button (and an Edge button next to it).
- **Pop-out player**: X and Z work in the detached player window. See [[Pop-out and Mini Player]].

## Details worth knowing

- The finisher respects your per-device **Output Limit** (floor and ceiling) and the Handy's **Stroke Range**: it cannot push a device past the ranges you set.
- On release (hold mode), the main script re-anchors at the current video time. On the Handy there can be a sub-second gap while the cloud switches scripts back.
- **Releasing into a blank section of script stops the device** (v0.9.1): vibration, rotation, oscillation and e-stim stop instead of holding the finisher's last level. Strokers are deliberately left parked where they are, since a still stroker is harmless and snapping it to the bottom on every release would be worse.
- **Opening another video ends the Orgasm Switch on every device**, whether you held X or toggled it on (v0.10.0).
- Pressing X while [[Edge Hold]] is on hands over to the finisher cleanly. Z does nothing while the Orgasm Switch is on.
- X does nothing while the script editor is open, so editor work cannot trigger it.

## Related

[[Edge Hold]] · [[Pattern Library]] · [[Device Setup]] · [[Keyboard Shortcuts]]
