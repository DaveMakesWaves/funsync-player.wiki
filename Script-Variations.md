# Script Variations

FunSync supports multiple funscript versions per video — switch mid-playback with a single key press.

## Auto-Detection

Variations are detected automatically from filenames:
- **Parenthesized**: `video (Soft).funscript`, `video (Intense).funscript`
- **Dot-separated**: `video.soft.funscript`, `video.intense.funscript`
- **Default**: `video.funscript` (detected as "Default" variant)

Known TCode axis suffixes (twist, surge, vib, etc.) are NOT treated as variations.

### One-video folders

**Settings → Appearance → Library → One-video folders: offer every script in the folder as a variant** (v0.10.0, off by default). Made for journeys and FapLand rounds: when a folder holds just one video, every other script in that folder is offered in the video's script menu, on the phone too. The video's own script stays the default, axis files stay axis files, and nothing on disk changes, so turning it off simply stops offering them.

## Adding Variations

### From the player
1. Click the variant dropdown button (next to the funscript badge)
2. Click **"+ Add variation..."**
3. Fuzzy-ranked search modal appears — pick a script, or **Browse...** for files
4. **Name This Variation** modal: choose from filename suggestions or type a custom name
5. Variant saved and auto-switches to it

Since v0.10.0, adding a variation no longer loses the script that was playing.

### From the library
1. Open the video's options (the **⋮** on its card) → **Script**
2. Click **Add variation…**
3. Same search → naming flow

### Several at once

In the file browser you can pick several scripts in one go (v0.10.0). A **Name N variations** window then gives each one a name, with suggestions under each; scripts already in the list are skipped, and the window says which.

## Switching Variations

- **V key**: Cycle forward through variants
- **Shift+V**: Cycle backward
- **Dropdown**: Click the variant button in the player controls → select from list

In the dropdown each variation is named after its script, the main one is marked *main*, and the one playing is highlighted.

When switching:
- Heatmap updates instantly
- Handy re-uploads and re-syncs; the Autoblow gets the new script too (v0.10.0)
- Buttplug/TCode reload actions
- Editor updates if open
- Toast notification: "Now playing: Soft"

## Pin a Default Variation

By default the auto-detected main script loads first. To make a different variation the default for a video (v0.8.0):

1. Open the variant dropdown in the player.
2. Click the **☆** next to the variation you want — it fills to **★** and a toast confirms.
3. That variation now auto-loads every time you play this video, surviving restarts.

Click the **★** again to clear the pin and return to the automatic default. If the pinned script file goes missing, FunSync quietly falls back to the auto default.

The video's options do the same: **Script** → **Play first** next to a variation. The pinned variation reaches the phone too (v0.10.0).

## Random variation

**Settings → Playback → Up Next → Random script variation**: when a video has several variations, pick one at random each time it plays. While it is on it overrides pinned defaults, and the video's options say so.

## Managing Variations

In the player variant dropdown → **"Manage variations..."**:
- Rename any manual variation
- Delete variations you no longer want
- Changes saved on "Done"

A variation you added can also be removed from the video's options → **Script**. Variations you added by hand show on the phone too (v0.10.0).

## How Variations Work with Custom Routing

In Custom Routing mode, only the **main route** (★) supports variations. Additional routes play their fixed script regardless of which variation is selected for the main route.

## Deduplication

If a manual variation has the same file path as an auto-detected variation, it only appears once in the dropdown (no duplicates).
