# Device Setup

FunSync supports multiple device types simultaneously. Open the connection panel with the **Devices** button in the nav bar, or press **H**.

The panel has a tab per device type: **Handy**, **Buttplug.io**, **TCode**, **Autoblow**, **Audience** (see [[Audience Broadcast]]) and **Sync** (offsets for every device, see [below](#offset--sync-panel)). VR and the phone remote have their own buttons in the nav bar: see [[VR Support]] and [[Web Remote]].

## Things every device does

- **Any video change stops every device at once**, including a change to a video that has no script.
- **Autoplay, Play All, Open (O) and drag-and-drop wait for the script upload** to the Handy or Autoblow, so the first strokes line up with the video.
- **Every device stops while the video is buffering**, and picks up in step afterwards. A short grace stops a tiny hiccup from stuttering.
- **A failed connect tells you why**, for example "Port not found. Check the cable, then pick the port again."
- **Feel the limits:** with nothing playing, dragging a range slider in the connection panel moves a position device (Handy, stroker, T-Code) to that limit, so you can see where it sits, which is useful after changing a sleeve. It stays silent during playback. Switch it off with **Settings → Playback → Preview range on the device** (on by default).

## The Handy

1. Open the **Handy** tab in the connection panel
2. Enter your **Connection Key** (found on handyfeeling.com or in the Handy app)
3. Click **Connect**
4. The LED turns green when connected. Firmware, model and RTD (round-trip delay) show under it, with a notice when a firmware update is available

The **Handy 2** and firmware 4 work through the same connection key.

**Settings on the Handy tab:**
- **Connection Key**: shown as dots once saved, with an eye button to show it.
- **Sync Offset**: -1000 to +1000 ms. On the Handy a **positive** value fires commands **earlier**, the way the Handy's own API works. (Buttplug and T-Code devices count the other way; the Sync tab explains it.)
- **Stroke Range**: min/max sliders for the device's own stroke zone, applied immediately on connect and saved across sessions.
- **Output Limits** (**Floor** / **Ceiling**): see [Output Limits](#output-limits-per-device-floorceiling).
- **Invert direction** (v0.10.0): flips every stroke, so 0 becomes 100. Use it if the Handy moves opposite to the video.
- Buttons: **Re-sync Time**, **Reset Stroke**, and **Reconnect** (drops the connection and sets it up again with your saved key).

**Auto-connect:** if a connection key is saved, FunSync auto-connects on startup.

**Connection health:** FunSync checks the handyfeeling cloud regularly. The Devices tab and the nav bar show **Connected, responding slowly** or **Connected, not responding** when the cloud link is struggling, and a stop that fails tells you. If the Handy switches to Bluetooth mode (or the WiFi or power drops), the WiFi status clears within about 10 seconds.

**How sync works:** FunSync uploads the funscript to the Handy's cloud servers, then uses HSSP (Handy Streaming Sync Protocol) to keep playback in step with the video. At playback speeds other than 1× it switches to HDSP, sending positions as the video plays.

Fixed in v0.10.0:
- **A pause on a slow cloud link reaches the Handy straight away** and is the last command it gets. Before, it could queue behind other requests and keep stroking for up to 13 seconds. It also stops at once while a script is still loading onto the Handy (an editor save, a variation switch, a re-upload).
- **The Handy stopped at any playback speed other than 1×**, from v0.8.0 on.
- On firmware 4, direct moves (range sliders, Test) pushed the slider to the top against its end stop.
- One play per start, the firmware shows after a manual reconnect, Disconnect sticks, and Connect works again after a manual connect.

> **If you pressed Apply on Devices → Sync in v0.9.2, press it again.** The Handy's offset runs the other way round from what v0.9.2 assumed (positive is earlier), so the old suggestion made the Handy later instead of earlier. Offsets you typed in yourself are sent exactly as before.

## Buttplug.io (Intiface Central)

FunSync connects to [Intiface Central](https://intiface.com/central/), which manages Bluetooth/USB device connections.

### Setup
1. Install and run **Intiface Central** on your PC
2. In FunSync, open the **Buttplug.io** tab
3. Enter the **Intiface Port** (default: 12345)
4. Click **Connect**, then **Scan for Devices**

### Supported Devices (700+)
- **Linear** (strokers): Kiiroo KEON, Vorze Piston, etc.
- **Position-driven**: the Lovense Solace Pro and the OSSM play by position since v0.10.0, so their strokes are no longer jerky
- **Vibrate**: Lovense, Satisfyer, We-Vibe, Lelo, OhMiBod, etc.
- **Rotate**: Vorze A10 Cyclone
- **Machines** (flywheel): Hismith, Auxfun and others; see [Fuck machines](#fuck-machines-flywheel-v090) below
- **E-Stim** (experimental): DG-LAB Coyote, MK-312BT, ET-312

### Per-Device Controls

Each connected device shows a card with:
- **Capability badges**: Linear, Vibrate, Rotate, E-Stim, Machine (flywheel devices), Heater and Spray
- **Test**: sends a brief test movement to verify the connection. It tells you when it fails (v0.9.1); before that it reported success even when the command was rejected
- **Source**: Main / Stroke (L0), Follow Custom Routing, or a specific axis
- **Mode** (vibrate/rotate/e-stim/machine): Speed, Position or Hybrid mapping. Click **What do these modes do?** on the card for the details. Speed and intensity modes were fixed in v0.9.1: before that, intensity followed how densely the script was written rather than how fast it moved
- **Invert**: flip the output direction
- **Min / Max**: the power range the device uses
- **Floor / Ceiling**: see [Output Limits](#output-limits-per-device-floorceiling)
- **Safety Cap** and **Ramp-up (2s)**: see [E-Stim and machine safety](#e-stim-and-machine-safety)
- **Heater and spray** (v0.9.2): devices reporting a heater or a spray/dispenser get a manual toggle and a **Spray once** button. **Never driven from a script**: a heater is a comfort setting, and a dispenser fired per action would empty itself in about a minute. The spray always switches itself off after a short burst, including if the command fails.

Per-device settings (axis assignment, inversion, mode, Safety Cap, ramp-up) are kept per device, so they survive reconnects. A removed device's settings are cleared, so a new device that takes over its Intiface slot doesn't inherit the old one's settings.

### E-Stim and machine safety
- **Safety Cap** (called "Max" before v0.9.2): default 70%. The value turns to a warning colour from 70%, and **raising** it above 90% asks you to confirm once (lowering it never asks). It applies to every output of the device: vibrate, rotate, oscillate and e-stim.
- **Ramp-up (2s)**: a gradual increase on play and seek (on by default).
- **Pause** immediately zeros all e-stim.
- The e-stim warning shows only for e-stim devices, not for vibrators and machines (v0.10.0).

> **Known limit:** the Safety Cap slider shows only for devices with a scalar or oscillate output. A plain vibrator that reports neither (a Lovense Edge, for example) has no cap slider and runs at the script's own level. A cap for those is planned.

### Fuck machines (flywheel), v0.9.0

Machines like the **Hismith** and **Auxfun** report a Buttplug output type called `Oscillate`. FunSync drives them; most players do not.

**You do not need a special script.** A normal single-axis funscript works, with no setup.

The reason there is a setting at all: a machine cannot change its stroke length, only its speed. So a script position of 90 does not mean "go deep", it would mean "90% power". Feeding raw positions to a machine is what makes them lurch unpredictably.

- **Speed mode (default)** reads the stroke *rate* out of your script and drives the machine with that. This is the one you want
- **Position mode** passes the script value straight through as power. Only correct for scripts that have already been converted to power levels

Machines share the e-stim safety model above rather than the vibrate one, because a flywheel at full power carries real inertia:

- **Safety Cap**, same default as e-stim
- **Ramp-up** on play and seek, so it eases in rather than slamming to speed
- The [[Orgasm Switch]] and [[Edge Hold]] patterns drive machines since v0.10.0, ramping up from the press and never past your cap

A **Machine** badge appears on the device card when one is detected. The Test button ramps the machine to a level that actually turns a flywheel and then stops it, within your Safety Cap (v0.9.1).

If a machine connects but does nothing, check the log for a line naming its actual output types. Anything that reports `Oscillate` should work.

### Sync test for Bluetooth toys (v0.11.0)

Bluetooth toys answer a little late, and how late depends on the toy and the connection. **Devices → Buttplug → Sync test…**: **1. Measure** times your toy's answers through Intiface; **2. Feel it** plays it against a flash so you can feel whether it is early or late. Keep the offset that feels right. Stop all (Shift+Space) ends the test.

### Vibrators during script holds (v0.11.0)

When the script stands still, a vibrator now stops instead of humming at its last level. For a device on Hybrid, **Hybrid fades to off during holds** (Devices → Buttplug) fades it out over about half a second instead.

### Auto-Connect
If previously connected, FunSync auto-connects to Intiface on startup and scans for devices.

### Auto-Reconnect
If the connection drops unexpectedly, FunSync tries to reconnect up to three times, waiting 2, 4 and then 8 seconds. If all three fail, reconnect from the Buttplug.io tab.

### Reload Script
The Buttplug.io tab has a **Reload Script** button (v0.8.0): it re-arms the current funscript on all Buttplug devices at the current position, without reloading the video. Use it if a device reconnected mid-video and sits idle.

### Output tuning (linear devices)
Under the device list, **Output tuning** shapes how linear (stroker) devices are driven: **Strategy** (*Per-stroke*, the default, or *Per-tick*), **Lookahead** and **Min stroke** (0-200 ms each, default 60). They used to sit in Settings → Playback and moved here in v0.9.0. What each one does: [[Motion Smoothing#buttplug-linear-output]].

## TCode (OSR2 / SR6), Experimental

Direct connection for TCode-compatible devices.

### Setup
1. Connect your OSR2/SR6
2. Open the **TCode** tab
3. Pick the **Transport**:
   - **Serial (USB)**: pick the **Serial Port** (click ↻ to refresh the list) and the **Baud Rate** (default 115200)
   - **UDP (2.4 GHz wireless)**: enter the **Host** and **Port**
   - **WebSocket**: enter the **WebSocket URL** (`ws://` or `wss://`). Compatible with programs that speak MultiFunPlayer's protocol, such as restim and Howl: point it at their listen URL
4. Click **Connect**. If it fails, the panel says why (port busy, not found, address unreachable)

Bluetooth is not supported for T-Code yet.

### Features
- TCode multi-axis commands with timed moves. **TCode precision**: *3-digit (TCode-0.2)*, the default, or *4-digit (TCode-0.3)*.
- **Per-axis settings for all 10 axes** (L0/L1/L2/R0/R1/R2/V0/V1/V2/A0), under **Axis Ranges**:
  - Enable / disable toggle
  - **Min** / **Max** range sliders (clamped so max > min) with a live readout
  - **Floor** / **Ceiling** output limits and **Invert**
- **Keyframe-driven output** (v0.8.0+): FunSync sends one timed move per script action (the same model XTPlayer uses), so fast "vibration" sections play at full amplitude instead of flattening out. Pausing halts the stroker in place (no jump to centre), and resume continues from where it stopped.
- **Update rate** (25/33/50/60 Hz, default 60): how finely FunSync tracks the script between keyframes. If movement feels janky on an OSR2+, try 50-60 Hz. A 25 Hz rate left over from a v0.8.0 install is moved to 60 Hz once, on the update to v0.10.0.
- **Go home** (v0.10.0, while connected): pauses the video, then slowly eases every axis back to the middle of your range over 2 seconds and turns vibration and suction off. Pressing play carries on from there at the script's own pace, with no jump. Not yet tried on a real OSR2 / SR6, so feedback is welcome.
- **Axes a multi-axis video moved ease back to centre on the next video** (v0.10.0).
- **Generated motion for axes with no script (v0.9.2)**: for stroke-only scripts, any axis except L0 can be driven without a track of its own. Per axis, a **Motion** dropdown:
  - **Script only**: the default; nothing is generated
  - **Follow stroke**: the axis traces the main script
  - **Random**: smooth wandering motion (gradient noise, not jitter)
  - **Pattern**: Sine, Triangle, Double bounce, Sharp bounce, Saw or Square

  **Depth** scales the movement around the axis's centre (0% parks it), and **Range half** (Full travel / Top half / Bottom half) restricts it to one side of the axis, useful on a mount that can only usefully move one way. Random and Pattern add **Speed** and, since v0.10.0, **Blend**: 0% is the generated motion alone, 100% follows the stroke. Each mode draws its curve under the controls so you can see the shape before committing.

  A real script for an axis always wins: this only fills in where nothing was written. Generated values pass through your invert, range, floor/ceiling and Safety Cap like scripted ones, and the axis holds position rather than wandering when there is nothing to follow (a long gap, past the end, or no script at all).

  > **Untested on hardware.** The behaviour follows MultiFunPlayer and XTPlayer and is covered by tests, but it has not been tried on a real device yet. Feedback welcome on the thread.
- **T-Code axis mapping matches MultiFunPlayer (v0.9.2)**: `.suck.funscript` files are detected and reach the device, and lube has its own channel, separate from pump (fixed again in v0.10.0). Old spellings still resolve, and `video.R0.funscript` works too. **A0/A1 stay ambiguous**: Valve/Suck on Tempest firmware, Suck/Suck-level on TCodeESP32, and nothing on a serial link says which you have flashed. FunSync follows Tempest and MFP.
- **Stop stops every driven channel (v0.9.2)**: position axes centre, intensity axes go to zero.
- **Disconnect** shows as disconnected and stops the engine (v0.10.0).
- Auto-reconnect on port loss

## Autoblow Ultra / VacuGlide 2, Experimental

Cloud API connection via device token.

### Setup
1. Get your device token from the Autoblow app/website
2. Open the **Autoblow** tab
3. Enter the **Device Token** (shown as dots once saved, with an eye button to show it)
4. Click **Connect**

### Features
- Device type auto-detected (Ultra vs VacuGlide 2)
- Ultra: position-based script sync (like the Handy)
- VacuGlide: speed-based mapping
- **Latency**: **Measure** takes the median of five probes, and **Apply** sets the offset from it in one click (v0.9.1). A reading of zero is treated as "no reading"
- **Offset** slider (-1000 to +1000 ms; positive fires earlier, as on the Handy) and **Output Limits**
- Fixed in v0.10.0: it gets your saved offset on connect, a script variation switch reaches it, it comes back after Edge Hold, and a custom route starts it

## Output Limits (per-device floor/ceiling)

Every device type has an **Output Limit**, a hard clamp on the position range FunSync will ever send (v0.8.0):

- Set the **Floor** and **Ceiling** sliders on the device's tab (e.g. 20-80%).
- Positions below the floor or above the ceiling are pinned to it; the rest play unchanged. This applies on every playback path: normal sync, the [[Orgasm Switch]], [[Edge Hold]] patterns, the [[Gap Filler]].
- Different from the Handy's **Stroke Range**: Stroke Range is the device's own physical zone setting; the Output Limit is applied by FunSync and works for all device types.
- Defaults to full range (0-100), i.e. off. A change applies on the next video load.

**Settings → Playback → Stretch limited-range scripts** (off by default) does the opposite job: when a script's strokes stay in a narrow range (say 30-70), it stretches them to use the device's full range. It applies to every device, on the next video load.

## Multiple Devices

All device types work simultaneously:
- Connect Handy + Buttplug + TCode + Autoblow all at once
- Each receives commands from the same funscript by default
- Use custom routing (see [[Script Association]]) to assign different scripts to different devices

## Offset / Sync Panel

The **Sync** tab shows the offsets for every device in one place.

**Per-Device Offsets (all videos)**: each connected device has its own offset to make up for its command latency. On Buttplug and T-Code devices a **negative** value fires commands earlier; on the **Handy and Autoblow** a **positive** value does, as their own APIs work. Each row has:
- The offset slider and number. It mirrors the slider on the device's own tab: change either and both update
- A **Suggested** value (marked EXPERIMENTAL), worked out from the measured Handy RTD, VR network jitter and a preset per VR player, with a one-click **Apply**
- With VR driving playback, the **total effective offset** spelled out, for example `VR mode: -50 (device) -300 (VR) = -350 ms effective`. The VR total line counts negative = earlier for every device

**This video** (v0.10.0): an extra offset for the video that is playing, added on top of every device's own offset while it plays, in VR too. Negative fires earlier. It is saved for that video only, and also shows in the VR window and in the video's options (Playback → Sync Offset). **Reset** clears it.

The **VR offset** (in the VR window) applies only when VR is driving playback, and stacks on top of each device's own offset. See [[VR Support]].

## The Devices pill and the start-up toast (v0.11.0)

The top bar's **Devices** pill says what is connected (a dot and the names); click it for the device panel. At start-up, one toast names the devices that connected by themselves.

## Command Activity Indicator

The nav bar LED briefly pulses (green glow) whenever commands are dispatched to devices: visual confirmation that sync is working.

## Hardware this was checked on

The developer owns a Handy and a Lovense vibrator, so that is the hardware v0.10.0 was checked on. If you use anything else (an OSR2 or SR6, a stroker or machine through Intiface, an Autoblow or VacuGlide, a Solace Pro, e-stim), please test after updating and report anything that feels off on the [EroScripts thread](https://discuss.eroscripts.com/t/309393) or Discord.
