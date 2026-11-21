# Pattern Library

*Added in v0.10.0.*

FunSync has a built-in library of stroke patterns: **78 patterns in 10 groups**, plus **6 simple shapes** (sine, triangle, sawtooth, square, escalating and random). Every pattern has a plain descriptive name, such as *Slow long strokes, linger at the top* or *Buzz on uneven tip strokes*, and a one-line description of how it feels.

The same library is used in four places:

| Where | What it does with a pattern |
|---|---|
| [[Script Editor]] | **Fill with pattern** (P): writes a pattern into a selected stretch of your script |
| [[Orgasm Switch]] (X) | Loops a pattern as the finisher, instead of a script file |
| [[Edge Hold]] (Z) | Plays a pattern while you edge, instead of stopping the devices |
| [[Gap Filler]] | Plays a pattern through the blank stretches of a script |

Nothing changes until you pick a pattern. X keeps playing your script file and Z keeps stopping the devices until you choose one.

## The groups

| Group | What is in it |
|---|---|
| **Full and half strokes** | Plain strokes the whole length or through the middle, alone, in pairs or in threes |
| **Tip work** | Strokes and flicks up at the tip that never go deep |
| **Base and grind** | Strokes and tight grinding down at the base that stay deep |
| **Buzz and vibration** | Fast vibration, on its own or laid over strokes |
| **Climbs and ladders** | Strokes that work their way up or down the length as they go |
| **Holds and dips** | Pauses at the top, at the bottom or halfway, and a dip before a hold |
| **Waves and swells** | Strokes that grow, fade, speed up or slow down as they go |
| **Stutters and judders** | Strokes that catch, stall or twitch back on the way |
| **Endings and finishes** | Ways to finish: a last stroke down, a slow-down, a sprint, a plunge or a buzz |
| **Flutters and aftershocks** | Strokes with very fast flutters where they turn, and an ending that keeps buzzing at the base |
| **Simple shapes** | The classic generated waves: sine, triangle, sawtooth, square, escalating and random |

Every picker has a **Group** list (or *All groups*) and a **Pattern** list, with the description of the selected pattern under it.

## Speed

Speeds are in **units a second** (the same unit as the speed badges in the library), not BPM.

- Each pattern has its own speed. The **Speed** slider changes it, and the ↻ button next to it goes back to the pattern's own.
- Library patterns are **held to 600 units a second**. If you ask for more, the moves that would go faster are held to that limit, and the picker says so.
- The preview shows the average and peak speed of what will actually play. *Instant jumps* means a shape (square, sawtooth) jumps as fast as the device can move.

## Endings

The patterns in **Endings and finishes** are not loops. They are marked *(plays once, then holds)* in the pattern list:

- On **X** or **Z**, an ending plays once from the moment you press the key, then holds its last position until you let go.
- In the **Gap Filler**, an ending plays once at the start of each gap, then holds its last position until the gap ends.

## Fill with pattern (in the editor)

Writes a pattern into your script, so you can build a section quickly and then edit it by hand.

**1. Choose where.** Either select two or more points (the fill goes between the first and the last), or drag across an empty stretch of the timeline to fill a time range.

**2. Open the drawer**, in any of three ways:
- Press **P** with the editor canvas focused
- Right-click the timeline and choose **Fill with pattern…**
- **Modify… → Fill with Pattern…**

**3. Pick a pattern.** The drawer has a search box, the groups, and a small preview of each pattern.

**4. Adjust it.** While you move a control, the fill shows on the timeline as a dashed line, and a line under the controls gives the number of new points and their mean and top speed.

| Control | What it does |
|---|---|
| **Speed** | How fast the pattern plays, in units a second. Starts at the pattern's own |
| **Ramp to** | Tick it to change speed across the fill, from Speed at the start to this value at the end |
| **Reverse** | Mirrors the pattern top for bottom, so tip work becomes base work |
| **Range** | *Pattern's own*, or set your own **Bottom** and **Top** |
| **Variation** | How much the pattern varies from stroke to stroke |
| **Seed** / **Re-roll** | Picks a different version of that variation. Re-roll tries another |
| **Join smoothness** | How gently the fill joins the points on either side |
| **End** | *Stretch onto the last point* (the default) or *Partial stroke* |
| **Fill** | *Replace the points* between the two ends, or *Only empty gaps* (keeps every point you have and fills only the empty stretches) |

**5. Apply.** The fill goes in as **one undo step**, and the new points are selected so you can move or nudge them straight away (N selects them again later).

Good to know:

- While the drawer is open, the editing keys pause ("Editing keys pause until you apply or cancel"). Playing, stepping, zooming and selecting still work, and the preview follows the selection. Esc closes the drawer.
- The joins at each end are held to the speed limit. If the two ends are too far apart for the time you gave, the drawer says so.
- If a range is too narrow for the pattern's strokes, it is widened to fit, and the drawer says so.
- *Only empty gaps* needs a gap of at least 1 second, with room for two strokes.
- The pattern, End, Fill, Join smoothness and Variation are remembered for next time. Speed, ramp and range start at the pattern's own each time you pick a pattern.
- It works the same way in the pop-out editor.

## Pattern settings for X, Z and the Gap Filler

**Gap Filler**, **Orgasm Switch** and **Edge Hold** share one set of pattern settings, laid out the same way. Each of their sections in **Settings → Playback** shows a one-line summary with a small graph of what it plays, and a **Set pattern…** button. That opens a drawer:

| Row | What it does |
|---|---|
| **Quick picks** | The six built-in presets (Slow tease, Gentle, Steady, Building, Drift, Pulse). It shows *Custom* once you change anything by hand |
| **Group** / **Pattern** | Any pattern from the library. Endings are marked |
| **Preview** | 8 seconds of what will play, with its average and peak speed |
| **Speed** | Units a second, with ↻ for the pattern's own speed |
| **Reverse** | Mirrors it top for bottom |
| **Range** | *Pattern's own*, *Exact* (your own **Lowest** and **Highest**), or *Follow the script* (a **Depth**: how much of the script's own range the pattern uses, and a **Centre**: where in that range it sits) |
| **Test** | Plays the preview on your connected devices |

Press **Apply** to keep the change, or **Cancel**.

**Test** runs only while the video is paused, and gives your devices the video's own script back when it ends. It plays on the Handy too (after the upload, which takes a second or two), and on Intiface and T-Code devices.

> **Known limit (v0.10.0):** with an Intiface toy connected, Test in this drawer only runs from the Library. With any video open, even paused, it says "Stop the video first". A fix is planned.

## Related

[[Script Editor]] · [[Orgasm Switch]] · [[Edge Hold]] · [[Gap Filler]]
