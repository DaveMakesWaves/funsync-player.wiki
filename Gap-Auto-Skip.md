# Gap Auto-Skip

FunSync detects idle sections in funscripts and can automatically skip them.

## How It Works

A "gap" is a section where no funscript actions occur for longer than the configured threshold (default: 10 seconds). FunSync detects these when a funscript loads and monitors playback position.

## Modes

Configure in Settings (gear icon) → Playback tab:

### Off (default)
No gap detection or skipping. The G key still works for manual skip.

### Auto (Countdown)
When entering a gap zone, a countdown overlay appears: "Skipping in 5... 4... 3..."
- Cancel button stops the countdown
- If countdown reaches zero, video seeks to the next action (1.5s before it starts)
- 3-second cooldown between auto-skips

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

After skipping, a toast appears with an **Undo** button that seeks back to the original position.

## Threshold

Configure the minimum gap duration (5-60 seconds) in Settings → Playback. Gaps shorter than the threshold are ignored.

## Gap Filler

[[Gap Filler]] is the opposite treatment of the same blank stretches: instead of jumping past them, it plays gentle strokes through them.

**Auto (Countdown) mode disables Gap Filler completely.** Skipping wins, since there is no point filling a gap you are about to skip. Set this to **Off** or **Show Skip Button** if you want filler to work.

## Custom Routing

Gap skip is **disabled** when Custom Routing is active. Different scripts have different gap patterns — skipping based on the main script's gaps would desync other devices.

## Progress Bar Indicators

Gap zones are shown as translucent overlays on the progress bar heatmap so you can see idle sections at a glance.
