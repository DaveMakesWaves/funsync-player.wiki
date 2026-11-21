# Gap Auto-Skip

FunSync detects idle sections in funscripts and can automatically skip them.

## How It Works

A "gap" is a section where no funscript actions occur for longer than the configured threshold (default: 10 seconds). FunSync detects these when a funscript loads and monitors playback position.

## Modes

Configure in **Settings (gear icon) → Playback → Gap Skip** (the Gap Skip group in the Playback area's list on the left):

### Off (default)
No gap detection or skipping. The G key still works for manual skip.

### Auto (countdown)
When entering a gap zone, a 5-second countdown appears on the skip button ("Skip to next action in 5...", then 4, 3...)
- Cancel stops the countdown for that gap
- If countdown reaches zero, video seeks to the next action (1.5s before it starts)
- 3-second cooldown between auto-skips
- Nothing happens while the video is paused

### Show Skip Button
A "Skip to next action" button appears when entering a gap zone (Netflix-style).
- Click to skip manually
- Button disappears when leaving the gap zone

## Manual Skip (Always Available)

- **G key**: Skip to next action group
- **Shift+G**: Skip back to previous action group
- Works regardless of mode setting

## Gap Types

- **Leading gap**: No actions at the start of the script → "Skip to action"
- **Trailing gap**: Gap runs to the end → "Skip to end"  
- **Mid-video gap**: Gap between action groups → "Skip to next action"

## Skip Target

Skips land **1.5 seconds before** the next action so devices have time to ramp up.

## Undo

After skipping, a toast appears for a few seconds ("Skipped 42s forward") with an **Undo** button that seeks back to the original position.

## Threshold

Configure the minimum gap duration (**Threshold**, 5-60 seconds, default 10) in Settings → Playback → Gap Skip. The slider shows once a mode other than Off is picked. Gaps shorter than the threshold are ignored.

The [[Gap Filler]] has its own threshold (**Fill gaps longer than**, in its own section), so the two can treat different gap lengths differently.

## Gap Filler

[[Gap Filler]] is the opposite treatment of the same blank stretches: instead of jumping past them, it plays gentle strokes through them.

**Auto (countdown) mode disables Gap Filler completely.** Skipping wins, since there is no point filling a gap you are about to skip. Set this to **Off** or **Show Skip Button** if you want filler to work.

## Custom Routing

Gap skip is **disabled** when Custom Routing is active. Different scripts have different gap patterns, so skipping based on the main script's gaps would desync other devices.

## Progress Bar Indicators

Gap zones are shown as translucent overlays on the progress bar heatmap so you can see idle sections at a glance.
