# Gap Filler

*Added in v0.9.1.*

Long blank stretches in a script leave your device completely still. Gap Filler plays gentle strokes through those stretches instead, so a script with a five minute talking section does not mean five minutes of nothing.

It is the opposite choice to [[Gap Auto-Skip]]: skip jumps past the blank section, fill gives you something during it. **Read the [Gap Skip takes priority](#gap-skip-takes-priority) section below before anything else** — it is the single most common reason people think the feature is broken.

## Turning it on

Settings (gear icon) → **Playback** tab → **Gap Filler**.

| Control | What it does |
|---|---|
| **Fill gaps with strokes** | The on/off switch |
| **Pattern** | Choose a preset, or Custom |
| Preview | A waveform of the stroke shape you have selected |
| Speed readout | "Average N units/s, peak N units/s" for what you have configured |
| **Reset gap filler** | Back to defaults |

## Presets

Six, in rough order of intensity:

| Preset | Feel |
|---|---|
| **Slow tease** | Long, slow, shallow |
| **Gentle** | Easy and steady, the safe default |
| **Steady** | Consistent mid-pace strokes |
| **Building** | Starts slow and escalates through the gap |
| **Drift** | Slow and irregular, wandering |
| **Pulse** | Short, rhythmic bursts |

> **Fixed in v0.9.2:** `square` was playing as a triangle wave and `sawtooth` was very nearly a flat line — the generator was deleting the point that ends each flat hold. The **Pulse** preset has been affected since it shipped, as has a custom sawtooth, and so was the editor's Generate Pattern. Both are now the shapes they claim to be.

## Custom

Choosing **Custom** as the pattern exposes the controls directly:

- **Shape** — Sine, Triangle, Sawtooth, Square, Building, or Random
- **Speed (BPM)** — how fast the strokes repeat
- **Depth** — how far it travels, as a proportion of the range the script itself uses
- **Set exact range** — override depth with explicit **Lowest** and **Highest** positions

The preview and the speed readout update as you change these, so you can see what you are asking for before a device does it.

## What it will not do

These are deliberate limits, not bugs:

- **It never overlaps the real script.** Filler only ever occupies gaps. Authored actions are untouched.
- **It eases in and out.** The joins at each end of a gap are speed limited, so the device is not thrown from a standstill into a stroke or slammed back to meet the next authored action.
- **A gap too short to join safely is left empty.** If there is not enough room to ease in and out within the speed limit, filling it would be worse than leaving it, so it stays as it was.
- **It is not saved into your funscript.** Filler is generated at playback time. Your script files are never modified.

## Gap Skip takes priority

**If [[Gap Auto-Skip]] is set to Auto (Countdown), Gap Filler does nothing at all**, no matter how it is configured. The two features are opposite responses to the same blank stretch, and skipping wins — there is no point filling a gap you are about to jump over.

Filler works normally when Gap Skip is set to **Off** or **Show Skip Button**, because in both of those cases you stay in the gap unless you choose otherwise.

The in-app hint says the same thing: *"Ignored when Gap Skip is set to automatic."*

## Threshold

Filler uses the same "how long is a gap" threshold as Gap Skip unless you set it separately, so the two features agree on what counts as a blank stretch.

## Devices

Filler reaches every device FunSync supports, including Handy, Buttplug/Intiface devices, T-Code hardware, and the cloud script upload path used by Handy.

It is generated before your per-device settings are applied, which means **invert, range limits and safety caps all apply to filler exactly as they do to the rest of the script**. A device capped to 40% will not suddenly get full-depth strokes during a gap.

## Testing it without finding a gap

**v0.9.2.** Next to the waveform preview there is a **Test** button: it plays the pattern you have picked through your connected devices in real time, with a playhead sweeping the preview so you can see where you are in the curve.

It goes through the same output path as playback, so your per-device invert, range and Safety Cap all apply — which means the Test button is also the quickest way to notice a setting doing something you did not expect.

It refuses to run while a video is driving your devices (two things writing to one device leaves whichever loses holding a stale value), and it always sends a real stop when it finishes. Cloud-upload devices (Handy, Autoblow) are not included — they play an uploaded script from their own clock, so there is no live position to push.

## Seeing it

Filled sections appear on the seek bar heatmap like any other activity, so you can see at a glance which blank stretches are now covered.

## Related

[[Gap Auto-Skip]] · [[Device Setup]] · [[Player]]
