# Script Editor

FunSync includes a built-in OFS-style funscript editor. Toggle with the **E** key or the editor button in the player controls.

## Overview

The editor shows an action graph below the video with a centered playhead. Actions are displayed as dots connected by Fritsch-Carlson monotone cubic splines (same interpolation visual as the actual device output).

## Toolbar

| Button | Function |
|--------|----------|
| Script selector | Switch between scripts (multi-axis/custom routing) |
| Undo / Redo | Ctrl+Z / Ctrl+Y (100 steps) |
| Delete | Remove selected actions |
| Cut | Cut selected to clipboard |
| Invert | Flip selected actions (100-pos) |
| Simplify | RDP simplification (reduce point count) |
| Modify dropdown | Half/Double Speed, Reverse, Remap Range, Offset Time, Remove Pauses, Generate Pattern |
| Metadata | Edit script metadata (creator, description, etc.) |
| Bookmark | Add bookmark at current position (B key) |
| Fill Gaps | Fill empty sections with generated patterns |
| Waveform | Toggle audio waveform overlay (W key) |
| Beats | Generate actions from beat detection |
| Zoom In/Out/Fit | +/- keys or buttons |
| Speed | Playback speed (0.25x - 2x) |
| Save | Ctrl+S (manual save) |
| Autosave | Checkbox + status indicator |
| Snap | Snap action timestamps to 30fps frame grid |

## Placing Actions

The editor canvas needs focus before keyboard shortcuts work — it auto-focuses when the editor opens, but if you click off it (e.g. into the player controls) you can click back onto the canvas to restore focus. The active editor canvas has a subtle outline.

**Numpad 0-9** (or the regular 0-9 keys) places an action at the current video playhead:

| Key | Position |
|-----|----------|
| 0 | 0 (fully retracted) |
| 1 | 11 |
| 2 | 22 |
| 3 | 33 |
| 4 | 44 |
| 5 | 55 |
| 6 | 66 |
| 7 | 77 |
| 8 | 88 |
| 9 | 100 (fully extended) |

**Workflow — building a script from scratch:**
1. Open editor (E) and let it auto-focus the canvas.
2. Press a numpad key → action placed at the current frame.
3. Move the playhead (J/L for ±10s, **Left/Right for one frame**, **Ctrl+Left/Right for fast frame step** ~6 frames by default).
4. Press a numpad key → next action placed at the new frame.
5. Repeat.

**Tweak vs new placement** — the editor disambiguates intent automatically:

- If you press numpad **without moving the playhead** since your last placement, it tweaks the just-placed action's height (so you can quickly try positions: place at 5, see it's wrong, hit 7).
- If you press numpad **after seeking the playhead** to a different frame, it places a new action at the new frame.

So you never have to manually deselect — just move the playhead between placements.

**Alt+click** on an empty area of the canvas inserts an action at the click position (OFS-style). Useful for placing precisely without seeking the video first.

**Recording mode** — toggle with the recording button in the toolbar to insert actions live during playback at the actual playhead time, without pausing.

## Navigation (OFS-style arrow keys)

The arrow keys follow OFS conventions: **horizontal = playhead time**, **vertical = action selection**, **Shift = "edit selected" instead of move playhead**.

- **Left/Right**: Step one video frame
- **Ctrl+Left/Right**: Fast frame step (default 6 frames — set `editor.fastStepFrames`)
- **Up/Down**: Select previous / next action and seek video to it
- **Ctrl+Up/Down**: Same, but considers action timestamps from every loaded multi-axis script (so you can hop to a Roll/Pitch action even while editing L0)
- **Shift+Left/Right** (with selection): Move selected action(s) by ±1 frame in time
- **Ctrl+Shift+Left/Right** (with selection): Move selected action(s) by ±N frames in time
- **Shift+Up/Down** (with selection): Nudge selected position ±5 (coarse)
- **Ctrl+Shift+Up/Down** (with selection): Nudge selected position ±1 (fine)
- **Double-click**: Seek video to that time
- **Scroll wheel**: Zoom in/out
- **Shift+Scroll**: Pan left/right
- **Middle-click drag**: Pan

> **Shift on its own with no selection** falls through to plain frame-step, so it's not a dead key.

## Selection

- **Click action**: Select it
- **Ctrl+Click**: Add to selection
- **Shift+Drag on dot**: Move selected actions
- **Rubber-band**: Drag on empty area to select range
- **Ctrl+A**: Select all
- **Escape**: Clear selection

## Modifiers

Access via the Modify dropdown:
- **Half Speed**: Double timestamps (slow everything down)
- **Double Speed**: Halve timestamps (speed everything up)
- **Reverse**: Reverse action order
- **Remap Range**: Scale positions to new min/max
- **Offset Time**: Shift all timestamps by N ms
- **Remove Pauses**: Collapse gaps between action groups
- **Generate Pattern**: Sine, sawtooth, square, triangle, escalating, random

## Multi-Script Editing

When a video has multi-axis or custom routing configured, a **script selector dropdown** appears in the toolbar. Switch between scripts without leaving the editor.

- Undo history is cached per script (switch away and back — history preserved)
- Save writes to the correct file for whichever script is selected

## Snap-to-Frame

When the "Snap" checkbox is enabled (default), inserted actions snap to the nearest 30fps frame boundary. This prevents sub-frame timing jitter.

## Live Device Preview

When placing or moving actions via numpad, FunSync sends an HDSP position command to The Handy so you can feel the position in real-time while editing. Only works when the sync engine is NOT actively playing (avoids conflicts).

## Waveform & Beats

- **W key**: Toggle audio waveform display behind the action graph
- **Beats button**: Analyze audio using spectral flux onset detection, then generate actions at detected beats with configurable mapping styles

## Saving

- **Ctrl+S**: Manual save to disk
- **Autosave**: When enabled (checkbox), saves 1 second after each change
- After save: actions reload into the engine, heatmap updates, Handy re-uploads the script
- If no file path exists, a Save As dialog appears
