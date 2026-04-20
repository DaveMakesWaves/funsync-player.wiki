# Device Setup

FunSync supports multiple device types simultaneously. Open the connection panel via the **Devices** button in the nav bar.

## The Handy

1. Open the **Handy** tab in the connection panel
2. Enter your **Connection Key** (found on handyfeeling.com or the Handy app)
3. Click **Connect**
4. The LED turns green when connected

**Settings:**
- **Offset** slider: -500ms to +500ms (compensate for network latency)
- **Stroke Range**: min/max sliders control the physical movement range
- Stroke zone and offset are applied immediately on connect and saved across sessions

**Auto-connect:** If a connection key is saved, FunSync auto-connects on startup.

**How sync works:** FunSync uploads the funscript to Handy's cloud servers, then uses HSSP (Handy Streaming Sync Protocol) to synchronize playback with video timestamps. Drift is auto-detected and corrected.

## Buttplug.io (Intiface Central)

FunSync connects to [Intiface Central](https://intiface.com/central/) which manages Bluetooth/USB device connections.

### Setup
1. Install and run **Intiface Central** on your PC
2. In FunSync, open **Buttplug.io** tab
3. Enter the Intiface port (default: 12345)
4. Click **Connect** → click **Scan** to discover devices

### Supported Devices (750+)
- **Linear** (strokers): Kiiroo KEON, Vorze Piston, etc.
- **Vibrate**: Lovense, Satisfyer, We-Vibe, Lelo, OhMiBod, etc.
- **Rotate**: Vorze A10 Cyclone
- **E-Stim** (experimental): DG-LAB Coyote, MK-312BT, ET-312

### Per-Device Controls

Each connected device shows a card with:
- **Capability badges**: Linear (blue), Vibrate (purple), Rotate (cyan), E-Stim (orange)
- **Test button**: sends a brief test movement to verify the connection
- **Source**: Main Script / Follow Custom Routing / specific axis
- **Mode** (vibrate/rotate/e-stim): Speed, Position, or Hybrid mapping
- **Invert**: flip the output direction

### E-Stim Safety
- **Max intensity cap**: default 70%, warning at 80%, confirmation at 90%
- **Ramp-up**: 2-second gradual increase on play/seek (enabled by default)
- **Emergency stop**: pause immediately zeros all e-stim
- Per-device settings saved by device index (supports identical devices)

### Auto-Connect
If previously connected, FunSync auto-connects to Intiface on startup and scans for devices.

### Auto-Reconnect
If the connection drops unexpectedly, FunSync retries 3 times with exponential backoff.

## TCode Serial (OSR2 / SR6) — Experimental

Direct USB serial connection for TCode-compatible devices.

### Setup
1. Connect your OSR2/SR6 via USB
2. Open the **TCode** tab
3. Select the serial port from the dropdown (click refresh if not listed)
4. Set baud rate (default: 115200)
5. Click **Connect**

### Features
- TCode v0.3 protocol: multi-axis commands
- Per-axis range sliders
- 50ms update rate (20Hz)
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
- Latency measurement
- Offset slider

## Multiple Devices

All device types work simultaneously:
- Connect Handy + Buttplug + TCode + Autoblow all at once
- Each receives commands from the same funscript by default
- Use [[Script Association|Custom Routing]] to assign different scripts to different devices

## Command Activity Indicator

The nav bar LED briefly pulses (green glow) whenever commands are dispatched to devices — visual confirmation that sync is working.
