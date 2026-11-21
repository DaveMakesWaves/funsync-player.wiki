# Motion Smoothing

FunSync applies interpolation algorithms to smooth device movements for Buttplug.io and T-Code devices. The Handy uses its own interpolation and ignores this setting.

## Interpolation Modes

Configure in **Settings (gear icon) → Playback → Playback → Interpolation**:

### Linear (default)
Straight-line movement between action points. Simple and predictable. No processing overhead.

### Smooth (PCHIP)
Piecewise Cubic Hermite Interpolating Polynomial — the same algorithm MultiFunPlayer uses.
- Shape-preserving: no overshoot
- Smooths out jerky direction changes
- Passes through original data points exactly (no timing drift)
- Best for most content

### Extra Smooth (Makima)
Modified Akima interpolation — slightly smoother than PCHIP for oscillatory patterns.
- Less aggressive flattening than PCHIP
- Output clamped to 0-100
- Good for rhythmic scripts

### Step (no smoothing)
Instant jumps from one action point to the next, with nothing in between.
- No interpolation at all: each point is sent as it is
- Best for scripts that use rapid, low-distance motion for vibration, where smoothing would flatten the buzz

## Speed Limit

**Settings → Playback → Playback → Speed Limit**: a maximum device speed, in position units per second. Prevents movements that devices physically can't keep up with.

- **Off** (default, the far left of the slider): no limit
- **10-500**, in steps of 10: progressively restricts the maximum speed
- Useful for scripts with very fast spikes that cause mechanical stress

## Buttplug Linear Output

**Devices ▸ Buttplug.io ▸ Output tuning** has three knobs that shape how FunSync drives Buttplug.io linear devices (KEON, Vorze Piston, NimbleStroker, etc.). They moved there from Settings → Playback in v0.9.0: they only mean anything with a Buttplug device connected, and every other per-device setting already lives in the Devices panel.

- **Strategy** — *Per-stroke (smoother on BLE)* (default) or *Per-tick (legacy)*. Per-stroke sends one `LinearCmd` per script action and lets the device's firmware interpolate (the way the Handy's own sync feels, and MultiFunPlayer's default). Per-tick computes positions at the sync engine's tick rate and streams smaller commands more often: more BLE traffic.
- **Lookahead** — *0-200 ms* in 10 ms steps (default 60). Per-stroke only. How far ahead each move is sent so it reaches the device in time over Bluetooth. Higher = more slack but slower response to seeks.
- **Min stroke** — *0-200 ms* in 10 ms steps (default 60). Per-stroke only. Strokes shorter than this are stretched up to it, so Bluetooth can keep up with a tight cluster of actions.

Lookahead and Min stroke dim and are disabled with Per-tick, since they don't apply. None of the three affects a Handy connected by connection key.

## What It Applies To

- **Buttplug.io devices** (KEON, Vorze Piston, NimbleStroker and the rest) and **T-Code devices** (OSR2, SR6)
- **Does NOT apply to**: the Handy, which uses its own firmware interpolation and ignores this setting

## Technical Details

All algorithms pass through the original action points exactly; they only change the path *between* points. No timestamps are shifted. The speed limit caps how far a device is asked to move in each step, based on the time since the last step.
