# Device Setup

FunSync supports multiple device types simultaneously. Open the connection panel via the **Devices** button in the nav bar.

## The Handy

1. Open the **Handy** tab in the connection panel
2. Enter your **Connection Key** (found on handyfeeling.com or the Handy app)
3. Click **Connect**
4. The LED turns green when connected

**Settings:**
- **Offset** slider: -1000ms to +1000ms (compensate for network latency — negative fires commands earlier)
- **Stroke Range**: min/max sliders control the physical movement range
- Stroke zone and offset are applied immediately on connect and saved across sessions

**Auto-connect:** If a connection key is saved, FunSync auto-connects on startup.

**Cloud-reachability health check:** FunSync polls the handyfeeling cloud every 10 seconds to verify the device is still reachable. If the physical Handy switches to Bluetooth mode (or the WiFi drops / power cuts), the status clears within ~10s — you won't see a stale "WiFi connected" indicator alongside a new Intiface BT enumeration.

**How sync works:** FunSync uploads the funscript to Handy's cloud servers, then uses HSSP (Handy Streaming Sync Protocol) to synchronize playback with video timestamps. Drift is auto-detected and corrected.

## Buttplug.io (Intiface Central)

FunSync connects to [Intiface Central](https://intiface.com/central/) which manages Bluetooth/USB device connections.

### Setup
1. Install and run **Intiface Central** on your PC
2. In FunSync, open the **Buttplug.io** tab
3. Enter the Intiface port (default: 12345)
4. Click **Connect** → click **Scan** to discover devices

### Supported Devices (700+)
- **Linear** (strokers): Kiiroo KEON, Vorze Piston, etc.
- **Vibrate**: Lovense, Satisfyer, We-Vibe, Lelo, OhMiBod, etc.
- **Rotate**: Vorze A10 Cyclone
- **E-Stim** (experimental): DG-LAB Coyote, MK-312BT, ET-312

### Per-Device Controls

Each connected device shows a card with:
- **Capability badges**: Linear (blue), Vibrate (purple), Rotate (cyan), E-Stim (orange), Machine (flywheel devices, v0.9.0)
- **Test button**: sends a brief test movement to verify the connection. **It tells you when it fails (v0.9.1)** — previously it reported success even when the command was rejected, so a device that could not be driven looked identical to one that worked
- **Source**: Main Script / Follow Custom Routing / specific axis
- **Mode** (vibrate/rotate/e-stim): Speed, Position, or Hybrid mapping. **Speed and Intensity modes were wrong before v0.9.1** — intensity followed how densely the script was written rather than how fast it actually moved, so identical motion could read as 7% or 21% depending on the scripter's style, and sparse sections could drop low enough to stop a machine mid-script. Position mode was never affected
- **Invert**: flip the output direction
- **Heater and spray (v0.9.2)**: devices reporting a heater or a spray/dispenser get a manual toggle and button on the card. **Never driven from a script** — a heater is a comfort setting, and a binary dispenser fired per action would empty itself in about a minute. The spray always switches itself off after a short burst, including if the command fails.

Per-device settings (axis assignment, inversion, vibe/scalar/rotate mode, intensity cap, ramp-up) are keyed by `deviceIndex:deviceName`, so they survive reconnects. State for a removed device is cleared so a new device taking a recycled Intiface index doesn't inherit the old one's flags.

### E-Stim Safety
- **Safety Cap** (called "Max" before v0.9.2): default 70%, warning at 80%, confirmation at 90%. **Before v0.9.2 it only reached e-stim and machines** — vibrate and rotate were uncapped, so a device driving several outputs at once could feel far stronger than the slider claimed
- **Ramp-up**: 2-second gradual increase on play/seek (enabled by default)
- **Emergency stop**: pause immediately zeros all e-stim
- Per-device settings saved by device index (supports identical devices)

### Fuck machines (flywheel), v0.9.0

Machines like the **Hismith** and **Auxfun** report a Buttplug output type called `Oscillate`. FunSync drives them; most players do not.

**You do not need a special script.** A normal single axis funscript works, with no setup.

The reason there is a setting at all: a machine cannot change its stroke length, only its speed. So a script position of 90 does not mean "go deep", it would mean "90% power". Feeding raw positions to a machine is what makes them lurch unpredictably.

- **Speed mode (default)** reads the stroke *rate* out of your script and drives the machine with that. This is the one you want
- **Position mode** passes the script value straight through as power. Only correct for scripts that have already been converted to power levels

Machines share the **E-Stim Safety** model above rather than the vibrate one, because a flywheel at full power carries real inertia:

- **Max speed cap**, same default as e-stim
- **Ramp-up** on play and seek, so it eases in rather than slamming to speed
- **Excluded from the Orgasm Switch** finisher on purpose. The finisher is a sustained hold at high speed, which would bypass the cap and the ramp

A **Machine** badge appears on the device card when one is detected. The test button ramps the machine to a level that will actually turn a flywheel and then stops it, staying within your speed cap (v0.9.1). It previously sent a flat low nudge that was below the stiction point of most machines, so testing a working Hismith produced silence.

If a machine connects but does nothing, check the log for a line naming its actual output types. Anything that reports `Oscillate` should work.

### Auto-Connect
If previously connected, FunSync auto-connects to Intiface on startup and scans for devices.

### Auto-Reconnect
If the connection drops unexpectedly, FunSync attempts a single reconnect after 2 seconds. If that fails, you'll need to reconnect manually via the UI. (Planned: chained backoff up to 3 attempts.)

### Reload Script
The Buttplug tab has a **Reload Script** button (v0.8.0) — re-arms the current funscript on all Buttplug devices after a dropout without reloading the video. Use it if a device reconnected mid-video and sits idle.

## TCode Serial (OSR2 / SR6) — Experimental

Direct USB serial connection for TCode-compatible devices.

### Setup
1. Connect your OSR2/SR6 via USB
2. Open the **TCode** tab
3. Select the serial port from the dropdown (click refresh if not listed)
4. Set baud rate (default: 115200)
5. Click **Connect**

### Features
- TCode v0.3 protocol: multi-axis commands with timed moves
- **Per-axis UI for all 10 axes** (L0/L1/L2/R0/R1/R2/V0/V1/V2/A0) with:
  - Enable / disable toggle
  - Min / max sliders (clamped so max > min)
  - Live readout of the current range
- **Keyframe-driven output** (v0.8.0+): FunSync sends one timed move per script action — the same model XTPlayer uses — so fast "vibration" sections play at full amplitude instead of flattening out. Pausing halts the stroker in place (no jump to center), and resume continues from where it stopped.
- **Update rate** dropdown (25/33/50/60 Hz, default 60) — how finely FunSync tracks the script between keyframes. If movement feels janky on an OSR2+, try 50–60 Hz.
- **Generated motion for axes with no script (v0.9.2)** — for stroke-only scripts, any axis except L0 can be driven without a track of its own. Per axis, a **Motion** dropdown:
  - **Script only** — the default; nothing is generated
  - **Follow stroke** — the axis traces the main script
  - **Random** — smooth wandering motion (gradient noise, not jitter)
  - **Pattern** — sine, triangle, double bounce, sharp bounce, saw or square

  **Depth** scales the movement around the axis's centre (0% parks it), and a **travel half** option restricts it to the top or bottom of the axis — useful on a mount that can only usefully move one way. Random and Pattern add **speed**. Each mode draws its curve under the controls so you can see the shape before committing.

  A real script for an axis always wins — this only fills in where nothing was written. Generated values pass through your invert, range, floor/ceiling and Safety Cap like scripted ones, and the axis holds position rather than wandering when there is nothing to follow (a long gap, past the end, or no script at all).

  > **Untested on hardware.** Dave does not own a T-Code device. The behaviour follows MultiFunPlayer and XTPlayer and is covered by tests, but nobody has felt it yet — feedback welcome on the thread.
- **T-Code axis mapping realigned to MultiFunPlayer (v0.9.2)** — suction was mapped to a channel that exists nowhere, `.suck.funscript` files were never detected, and lube and pump both wrote the same channel. Old spellings still resolve, and `video.R0.funscript` works too. **A0/A1 stay ambiguous**: Valve/Suck on Tempest firmware, Suck/Suck-level on TCodeESP32, and nothing on a serial link says which you have flashed — we follow Tempest and MFP.
- **Stop now stops every driven channel (v0.9.2)** — it used to reset channels nothing drove, skip ones that were, and park vibration at half power. Position axes centre, intensity axes go to zero.
- Auto-reconnect on port loss

## Autoblow Ultra / VacuGlide 2 — Experimental

Cloud API connection via device token.

### Setup
1. Get your device token from the Autoblow app/website
2. Open the **Autoblow** tab
3. Enter the token
4. Click **Connect**

### Features
- Device type auto-detected (Ultra vs VacuGlide)
- Ultra: position-based script sync (like Handy)
- VacuGlide: speed-based mapping
- Latency measurement, and the measured value can be **applied** to the offset in one click (v0.9.1). It takes the median of five probes, and treats a reading of zero as "no reading" rather than a real measurement
- Offset slider

## Output Limits (per-device floor/ceiling)

Every device type has an **Output Limit** — a hard clamp on the position range FunSync will ever send (v0.8.0):

- Set the floor and ceiling sliders on the device's tab (e.g. 20–80%).
- Script positions are remapped into that window before they reach the device, on every playback path — normal sync, the [[Orgasm Switch]], everything.
- Different from the Handy's **Stroke Range**: Stroke Range is the device's own physical zone setting; the Output Limit is applied by FunSync and works for all device types.
- Defaults to full range (0–100), i.e. off.

## Multiple Devices

All device types work simultaneously:
- Connect Handy + Buttplug + TCode + Autoblow all at once
- Each receives commands from the same funscript by default
- Use custom routing (see [[Script Association]]) to assign different scripts to different devices

## Offset / Sync Panel

The **Sync tab** in the connection panel shows per-device offset controls in one place. Each row has:
- Current offset (live slider + number)
- "Suggested" value computed from measured Handy RTD, VR network jitter, and player-type preset — with a one-click Apply
- **Total effective offset** when VR is driving playback — the per-device offset and VR pipeline offset stack additively, and the row spells out the sum (e.g. `VR mode: -50 (device) -300 (VR) = -350 ms effective`)

The Handy offset appears on both the Handy tab and the Sync tab — they're two views of the same setting, and they update each other live.

The **VR offset** (in the VR tab's "Now Playing" section) applies only when VR is driving playback and stacks on top of each device's own offset. See [[VR Support]].

## Command Activity Indicator

The nav bar LED briefly pulses (green glow) whenever commands are dispatched to devices — visual confirmation that sync is working.
