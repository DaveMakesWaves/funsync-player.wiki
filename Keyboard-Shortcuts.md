# Keyboard Shortcuts

Press **?** at any time for the in-app list. It is translated, and it names X and Z by the mode you have set. Player and editor keys follow the key's position on AZERTY, Russian and Korean layouts too (v0.10.0).

## Player Controls

| Key | Action |
|-----|--------|
| Space / K | Play / Pause |
| Left Arrow / Right Arrow | Seek back / forward 5s |
| J / L | Seek back / forward 10s |
| Shift+Left / Shift+Right | Seek back / forward one frame |
| Home / End | Jump to the start / end of the video |
| Up Arrow / Down Arrow | Volume up / down 5% |
| M | Mute / Unmute |
| N / P | Next / previous video in the queue (videos you added with Add to queue come first) |
| F / F11 | Toggle fullscreen |
| O | Open file (native dialog) |
| H | Toggle the Devices panel |
| S | Screenshot |
| I | Info overlay |
| R | Cycle aspect ratio |
| Shift+R | Cycle VR-flatten (Off → Left eye → Right eye → Off) |
| Shift+Arrow keys | Pan a spherical VR projection (±10° per press, when equirect/fisheye is active) |
| Ctrl+Scroll | Zoom a VR video (trackpad pinch does the same) |
| Ctrl+= / Ctrl+- | Zoom a VR video in / out while one is open; otherwise change the interface size |
| Ctrl+0 | Reset the VR zoom while a VR video is open; otherwise interface size back to 100% |
| Shift+, (&lt;) | Decrease playback speed |
| Shift+. (&gt;) | Increase playback speed |
| D | Toggle device simulator |
| E | Toggle script editor |
| V | Cycle to next variation |
| Shift+V | Cycle to previous variation |
| G | Skip to next action (gap skip) |
| Shift+G | Skip to previous action |
| , / . | Previous / next chapter |
| Shift+B / Ctrl+B | Previous / next bookmark |
| X (hold) | [[Orgasm Switch]] — loop the finisher while held (or tap to toggle in press-to-finish mode) |
| Z (hold) | [[Edge Hold]] — stop every device (or play your edge pattern) while the video keeps playing; release and the script resumes in sync. Can be set to press-to-toggle |
| A | Set loop point A |
| B | Set loop point B |
| Shift+L | Toggle video loop |
| Shift+Q | Toggle the queue panel |
| Escape | Clear the A-B loop / close the top panel or menu (one layer per press) |
| ? | Open keyboard-help overlay (lists every shortcut) |

The player keys act on the player, not on a hidden video behind the Library: in the Library, **Home** and **End** scroll the grid (v0.10.0). A focused slider or dropdown keeps its own keys.

## VR zoom (v0.11.0)

While a VR video plays in the player (editor closed):

| Key | Action |
|---|---|
| `=` (or `+`) / `-` | Zoom in / out, no Ctrl |
| Numpad `+` / `-` | Zoom in / out |
| `Ctrl+0` | Back to normal |

Change the two keys in **Settings → Keyboard → VR zoom keys**. A key the player already uses is refused, with the reason.

## Top-level navigation (any time outside the editor / a text input)

| Key | Action |
|-----|--------|
| Alt+1 | Switch to Library |
| Alt+2 | Switch to Playlists |
| Alt+3 | Switch to Categories |

(Slack / Discord / Notion convention; gated on the editor not being open and no input/textarea focused.)

## Library

| Key | Action |
|-----|--------|
| Alt+Enter / Shift+F10 / Menu key | Open the focused card's [[Video Options]] (Tab to the card's ⋮ first) |
| Ctrl+A | Select every video currently shown |
| Shift+Click | Select every video between this one and the last one clicked |
| Home / End | Scroll to the top / bottom of the library |

Ctrl+A and Shift+Click enter select mode automatically if you were not already in it. Ctrl+A respects the active search and filters, so it selects what you can see rather than the whole library.

## Global hotkeys

*v0.10.0.* Keys that work even while FunSync is minimised or another app has focus. Set them in **Settings → Playback → Global hotkeys**, for three actions: **Play / pause**, **Orgasm Switch** and **Edge Hold**.

Click a box, then press the key you want. A global hotkey stops reaching every other app, so FunSync only accepts keys that are safe to take:

- A key with **two of Ctrl, Alt and Shift**, for example Ctrl+Shift+P. **Ctrl+Alt needs Shift too**, because on many keyboards Ctrl+Alt is AltGr, which types characters such as @ or €.
- Or **F13-F24**, or a **media key**, on its own.
- Refused: everyday shortcuts other apps rely on (copy, paste, undo, save, refresh…, and Alt+F4), F1-F12 with fewer than two modifiers, and the cursor, editing and screenshot keys.

Good to know:

- From a global hotkey, the Orgasm Switch and Edge Hold always **toggle**: press to start, press again to stop.
- Keys are stored by your keyboard layout, so on a German or French keyboard you get the key you pressed.
- If the system or another app already uses the key, the row says *Not active* and asks you to pick another.
- The ✕ next to a box removes that hotkey. Changes apply at once, with no restart.
- **Linux:** untested under Wayland, which may not let an app grab keys while it is in the background.

## Script Editor (when canvas focused)

| Key | Action |
|-----|--------|
| 0-9 / Numpad 0-9 | Place action at 0, 10, 20 … 90 |
| Shift+0 / - / Numpad - | Place action at 100 (top) |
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
| Ctrl+Y / Ctrl+Shift+Z | Redo |
| Ctrl+C | Copy |
| Ctrl+X | Cut |
| Ctrl+V | Paste at the playhead |
| Ctrl+Shift+V | Paste at the original times |
| Ctrl+A | Select all |
| Ctrl+1 / 2 / 3 | Select the top / middle / bottom third |
| N | Select only the points the last modifier, generator or fill created |
| Ctrl+I | Invert positions of the selection |
| Ctrl+S | Save |
| Ctrl+Alt+Left/Right | Select everything before / after the playhead |
| E | Equalize selected (redistribute middle actions evenly in time) |
| End | Move single-selected action to playhead |
| P | Fill the selection with a pattern ([[Pattern Library]]) |
| Q | Alternating insert (flips from the previous action's position) |
| Home | Repeat last stroke (duplicates the trailing up-down pattern) |
| R | Toggle recording mode |
| W | Toggle audio waveform |
| Shift+W | Toggle multi-band waveform (Low / Mid / High) |
| V | Toggle voice-activity track |
| B | Add bookmark at playhead |
| Shift+B / Ctrl+B | Jump to previous / next bookmark |
| [ / ] | Step playback speed down / up one preset |
| + / Ctrl+- | Zoom in / out (bare `-` places a point at 100) |
| Escape | Clear selection / close editor |

Custom position keys you add in **Settings → Editor → Position keys** are listed in the `?` overlay too, under **Custom position keys**.

### New in the editor in v0.11.0

| Key | Action |
|---|---|
| `Up` / `Down` | Next / previous point, as in OFS (`Ctrl`: across every axis) |
| `PageUp` / `PageDown` | Previous / next script in the list |
| `T` | Show or hide the stroke behind the axis you are editing |
| `Ctrl+Shift+S` | Save as a new file / Export |
| `Shift+Del` | Ripple delete (close the gap) |

## Mouse Controls (Editor)

| Action | Effect |
|--------|--------|
| Click action dot | Select |
| Ctrl+Click | Add to selection |
| Alt+Click on empty area | Insert action at click position |
| Shift+Drag on dot | Move selected actions |
| Drag on empty area | Rubber-band selection |
| Right-click the timeline | Timeline actions (Fill with pattern…) |
| Double-click | Seek video to that time |
| Scroll wheel | Zoom in/out |
| Shift+Scroll | Pan left/right |
| Middle-click drag | Pan |

## Placing actions — quick reference

| To... | Do this |
|-------|---------|
| Place at current playhead, position 0, 10 … 90 | Numpad / number key 0-9 |
| Place at 100 | Shift+0, `-` or Numpad `-` |
| Place at exact click point | Alt+Click on empty canvas |
| Tweak the just-placed action's height | Numpad / number key 0-9 (without moving playhead) |
| Place a new action after the just-placed one | Seek playhead first, then numpad / number key |
| Live-record during playback | Recording button in toolbar (or R) |
