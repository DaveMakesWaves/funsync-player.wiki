# Gap Filler

*Added in v0.9.1. Pattern settings reworked in v0.10.0.*

Long blank stretches in a script leave your device completely still. Gap Filler plays gentle strokes through those stretches instead, so a script with a five minute talking section does not mean five minutes of nothing.

It is the opposite choice to [[Gap Auto-Skip]]: skip jumps past the blank section, fill gives you something during it. **Read the [Gap Skip takes priority](#gap-skip-takes-priority) section below before anything else**: it is the most common reason people think the feature is broken.

## Turning it on

**Settings (gear icon) → Playback → Gap Filler** (Gap Filler has its own entry in the list on the left, under Gap Skip).

| Control | What it does |
|---|---|
| **Fill gaps with strokes** | The on/off switch |
| **Fill gaps longer than** | How long a blank stretch has to be before it is filled: 5-60 seconds, default 10 |
| Pattern summary | One line naming the pattern, its speed and range, with a small graph of it |
| **Set pattern…** | Opens the pattern drawer (below) |
| **Reset gap filler** (↻) | Back to defaults |

## Choosing the pattern

**Set pattern…** opens a drawer with the same pattern settings the [[Orgasm Switch]] and [[Edge Hold]] use:

| Row | What it does |
|---|---|
| **Quick picks** | The six built-in presets (table below). Shows *Custom* once you change anything by hand |
| **Group** / **Pattern** | Any of the 78 patterns and 6 simple shapes in the [[Pattern Library]] |
| **Preview** | 8 seconds of what will play, with "Average N units/s, peak N units/s" |
| **Speed** | In units a second, with ↻ for the pattern's own speed |
| **Reverse** | Mirrors the pattern top for bottom |
| **Range** | *Pattern's own*; *Exact* (your own **Lowest** and **Highest**); or *Follow the script*: **Depth** is how much of the script's own range the pattern uses, **Centre** is where in that range it sits |
| **Test** | Plays the preview on your connected devices (see [Testing it](#testing-it-without-finding-a-gap)) |

Press **Apply** to keep it, or **Cancel**.

### Quick picks

Six presets, in rough order of intensity:

| Preset | Feel |
|---|---|
| **Slow tease** | Long, slow, shallow |
| **Gentle** | Easy and steady, the safe default |
| **Steady** | Consistent mid-pace strokes |
| **Building** | Starts slow and escalates through the gap |
| **Drift** | Slow and irregular, wandering |
| **Pulse** | Short, rhythmic bursts |

### Endings

A pattern from *Endings and finishes* is marked *(plays once, then holds)*: it plays once at the start of each gap, then holds its last position until the gap ends.

### Coming from v0.9.x

Your existing Gap Filler setup carries over and plays the same, point for point. It is now shown in units a second instead of BPM. Your old settings are never rewritten, so going back to an older version still works.

## What it will not do

These are deliberate limits, not bugs:

- **It never overlaps the real script.** Filler only ever occupies gaps. Authored actions are untouched.
- **It eases in and out.** The joins at each end of a gap are speed limited, so the device is not thrown from a standstill into a stroke or slammed back to meet the next authored action.
- **A gap too short to join safely is left empty.** If there is not enough room to ease in and out within the speed limit, filling it would be worse than leaving it, so it stays as it was.
- **It is not saved into your funscript.** Filler is generated at playback time. Your script files are never modified.

## Gap Skip takes priority

**If [[Gap Auto-Skip]] is set to Auto (countdown), Gap Filler does nothing at all**, no matter how it is configured. The two features are opposite responses to the same blank stretch, and skipping wins: there is no point filling a gap you are about to jump over.

Filler works normally when Gap Skip is set to **Off** or **Show Skip Button**, because in both of those cases you stay in the gap unless you choose otherwise.

The in-app hint says the same thing: *"Ignored when Gap Skip is set to automatic."*

## Devices

Filler reaches every device FunSync supports, including the Handy, Buttplug/Intiface devices, T-Code hardware, and the cloud script upload path the Handy uses.

It is generated before your per-device settings are applied, which means **invert, range limits and Safety Cap all apply to filler exactly as they do to the rest of the script**. A device capped to 40% will not suddenly get full-depth strokes during a gap.

## Testing it without finding a gap

**Test** in the pattern drawer plays the pattern through your connected devices in real time, with a playhead sweeping the preview so you can see where you are in the curve.

- It runs only while the video is **paused**, and gives your devices the video's own script back when it ends.
- It plays on the **Handy** too (after the upload, about a second or two), as well as on Intiface and T-Code devices.
- It goes through the same output path as playback, so your per-device invert, range and Safety Cap all apply. That makes Test the quickest way to notice a device setting doing something you did not expect.

> **Known limit (v0.10.0):** with an Intiface toy connected, Test only runs from the Library. With any video open, even paused, it says "Stop the video first". A fix is planned.

## Seeing it

Filled sections appear on the seek bar heatmap like any other activity, so you can see at a glance which blank stretches are now covered.

## Related

[[Gap Auto-Skip]] · [[Pattern Library]] · [[Device Setup]] · [[Player]]
