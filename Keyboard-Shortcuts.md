# Keyboard Shortcuts

## Player Controls

| Key | Action |
|-----|--------|
| Space / K | Play / Pause |
| Left Arrow | Seek back 5s |
| Right Arrow | Seek forward 5s |
| J | Seek back 10s |
| L | Seek forward 10s |
| Up Arrow | Volume up |
| Down Arrow | Volume down |
| M | Mute / Unmute |
| F / F11 | Toggle fullscreen |
| O | Open file (native dialog) |
| H | Toggle connection panel |
| S | Screenshot |
| I | Info overlay |
| R | Cycle aspect ratio |
| Shift+R | Cycle VR-flatten (Off → Left eye → Right eye → Off) |
| D | Toggle device simulator |
| E | Toggle script editor |
| V | Cycle to next variation |
| Shift+V | Cycle to previous variation |
| G | Skip to next action (gap skip) |
| Shift+G | Skip to previous action |
| A | Set loop point A |
| B | Set loop point B |
| Escape | Clear A-B loop |
| ? | Open keyboard-help overlay (lists every shortcut) |

## Top-level navigation (any time outside the editor / a text input)

| Key | Action |
|-----|--------|
| Alt+1 | Switch to Library |
| Alt+2 | Switch to Playlists |
| Alt+3 | Switch to Categories |

(Slack / Discord / Notion convention; gated on the editor not being open and no input/textarea focused.)

## Script Editor (when canvas focused)

| Key | Action |
|-----|--------|
| 0-9 / Numpad 0-9 | Place action at position (0=bottom, 9=top) |
| Delete / Backspace | Delete selected actions |
| Left/Right | Step one video frame |
| Ctrl+Left/Right | Step N frames (fast — `editor.fastStepFrames`, default 6) |
| Shift+Left/Right | Move selected action(s) by ±1 frame in time |
| Ctrl+Shift+Left/Right | Move selected action(s) by ±N frames in time |
| Up/Down | Select previous / next action (with seek) |
| Ctrl+Up/Down | Select previous / next action across all loaded scripts |
| Shift+Up/Down | Nudge selected position ±5 (coarse) |
| Ctrl+Shift+Up/Down | Nudge selected position ±1 (fine) |
| Ctrl+Z | Undo |
| Ctrl+Y | Redo |
| Ctrl+C | Copy |
| Ctrl+X | Cut |
| Ctrl+V | Paste |
| Ctrl+A | Select all |
| Ctrl+I | Invert selection |
| Ctrl+S | Save |
| W | Toggle waveform |
| B | Add bookmark |
| +/- | Zoom in/out |
| Escape | Clear selection / close editor |

## Mouse Controls (Editor)

| Action | Effect |
|--------|--------|
| Click action dot | Select |
| Ctrl+Click | Add to selection |
| Alt+Click on empty area | Insert action at click position |
| Shift+Drag on dot | Move selected actions |
| Drag on empty area | Rubber-band selection |
| Double-click | Seek video to that time |
| Scroll wheel | Zoom in/out |
| Shift+Scroll | Pan left/right |
| Middle-click drag | Pan |

## Placing actions — quick reference

| To... | Do this |
|-------|---------|
| Place at current playhead, position N×11 | Numpad / number key 0-9 |
| Place at exact click point | Alt+Click on empty canvas |
| Tweak the just-placed action's height | Numpad / number key 0-9 (without moving playhead) |
| Place a new action after the just-placed one | Seek playhead first, then numpad / number key |
| Live-record during playback | Recording button in toolbar |
