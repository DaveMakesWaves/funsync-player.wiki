# Script Variations

FunSync supports multiple funscript versions per video — switch mid-playback with a single key press.

## Auto-Detection

Variations are detected automatically from filenames:
- **Parenthesized**: `video (Soft).funscript`, `video (Intense).funscript`
- **Dot-separated**: `video.soft.funscript`, `video.intense.funscript`
- **Default**: `video.funscript` (detected as "Default" variant)

Known TCode axis suffixes (twist, surge, vib, etc.) are NOT treated as variations.

## Adding Variations

### From the player
1. Click the variant dropdown button (next to the funscript badge)
2. Click **"+ Add variation..."**
3. Fuzzy-ranked search modal appears — pick a script
4. **Name This Variation** modal: choose from filename suggestions or type a custom name
5. Variant saved and auto-switches to it

### From the library
1. Kebab menu → Associate Funscript
2. Scroll to the **Variations** section at the bottom
3. Click **"+ Add Variation..."**
4. Same search → naming flow

## Switching Variations

- **V key**: Cycle forward through variants
- **Shift+V**: Cycle backward
- **Dropdown**: Click the variant button in the player controls → select from list

When switching:
- Heatmap updates instantly
- Handy re-uploads and re-syncs
- Buttplug/TCode reload actions
- Editor updates if open
- Toast notification: "Now playing: Soft"

## Managing Variations

In the player variant dropdown → **"Manage variations..."**:
- Rename any manual variation
- Delete variations you no longer want
- Changes saved on "Done"

## How Variations Work with Custom Routing

In Custom Routing mode, only the **main route** (★) supports variations. Additional routes play their fixed script regardless of which variation is selected for the main route.

## Deduplication

If a manual variation has the same file path as an auto-detected variation, it only appears once in the dropdown (no duplicates).
