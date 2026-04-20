# Motion Smoothing

FunSync applies interpolation algorithms to smooth device movements for Buttplug.io linear devices.

## Interpolation Modes

Configure in Settings (gear icon) → Playback tab:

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

## Speed Limit

A configurable maximum device speed (position-units per second). Prevents impossible movements that devices physically can't keep up with.

- **0** (default): No limit
- **100-500**: Progressively restricts maximum speed
- Useful for scripts with very fast spikes that cause mechanical stress

## What It Applies To

- **Buttplug.io linear devices**: KEON, Vorze Piston, NimbleStroker, etc.
- **Does NOT apply to**: The Handy (uses its own HSSP firmware interpolation), vibrators (intensity-based), rotators, e-stim

## Technical Details

The interpolation engine computes smooth positions between funscript action points at the sync engine's 25Hz tick rate. The `applySpeedLimit` function clamps movement distance per tick based on elapsed time and the configured max speed.

All algorithms pass through original data points exactly — they only affect the path BETWEEN points. No timestamp shifting occurs.
