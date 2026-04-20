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

- **Numpad 0-9**: Place action at current video time with position 0-100 (0=bottom, 9=top)
- **Regular 0-9 keys**: Same as numpad
- If one action is selected, numpad changes its position instead of inserting

## Navigation

- **Left/Right arrows**: Select adjacent action
- **Ctrl+Left/Right**: Step one video frame
- **Double-click**: Seek video to that time
- **Scroll wheel**: Zoom in/out
- **Shift+Scroll**: Pan left/right
- **Middle-click drag**: Pan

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
