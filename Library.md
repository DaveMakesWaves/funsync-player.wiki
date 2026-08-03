# Library

The library is your central hub for browsing, organizing, and playing videos.

## Source Folders

FunSync scans one or more source folders to build your library.

**Adding sources:**
- First time: click "+ Add Source Folder" on the empty library screen
- After: Settings (gear icon) → **Sources** tab → "+ Add Source Folder"
- Or: Library dropdown (▾ arrow) → "+ Add Source Folder..."

**Managing sources (Settings → Sources):**
- **Rename** — pencil icon next to the source name
- **Delete** — trash icon; collections tracking that source are migrated to folder-path mode (no data loss)
- **Enable / disable toggle** — keep offline or archive sources in the list without scanning them
- **Drag to reorder** — grip handle on the left; order affects how sources appear in the folder-browse root
- **Overlap detection** — adding a folder that nests inside an existing source is flagged at add-time

**Hot-plug detection:**
- External drive disconnects / reconnects are detected within ~30s
- A toast surfaces the status change
- Videos on disconnected drives are marked unavailable rather than removed
- Manual associations (funscript, subtitle, variations) auto-migrate across drive-letter changes by filename

**Subfolder scanning:**
- All subfolders are scanned recursively with no depth limit
- Works with any folder structure: flat, per-video folders, separate scripts subfolders, etc.

## Views

### Grid View (default)
Thumbnail cards with video name, duration badge, funscript / subtitle indicators, and **playback-mode badges**. Hover for live video preview.

**Playback-mode badges** (info bar, right after the speed badge):
- **Layers2 icon (teal)** — Multi-axis playback is configured. Tooltip shows the script count, e.g. "Multi-axis (3 scripts)."
- **Cable icon (indigo)** — Custom routing is configured. Tooltip shows the route count.
- **No badge** — Single-axis (the default). Absence is the signal — keeps the grid uncluttered.

### List View
Compact rows with thumbnail, title, badges, and kebab menu. Toggle via the grid/list buttons in the header.

### Folder Browse Mode
Third toggle on the right of the view switches. Displays your library as a folder hierarchy:
- Each source becomes a root folder
- Subfolders appear as folder cards with a thumbnail mosaic built from their contents
- Breadcrumb navigation at the top
- Click a folder to enter it; click "All sources" to return to the root

Filters (search, matched/unmatched, VR filter) apply within the current folder — the counts on folder cards reflect the filter. A **"Search everywhere"** pill appears when you're searching inside a folder, letting you escape to global results.

### Pin Folder as Collection
While in folder browse mode, a folder's kebab menu has "Pin as Collection" — saves the folder as a named collection that tracks its contents (add new videos to that folder and they auto-appear in the collection). No duplication of library entries.

### Select All in Folder
Bulk action: while in folder browse mode with select mode on, "Select all in folder" grabs every video in the current folder for add-to-playlist / category / collection.

## Tabs

- **Matched** — videos with a paired funscript (default)
- **Unmatched** — videos without a funscript

Speed sort options (Avg Speed / Max Speed) are disabled on the Unmatched tab because there's no script to compute from. Sort resets to Name A-Z on every tab switch.

## Search & Sort

- **Search** — fuzzy matching: token-based, order-independent, diacritic-folded (`café` matches `cafe`), separator-normalised (`My.Video.Title.mp4` matches `my video title`)
- **Exact-title precedence** — typing the exact filename puts that video first
- **Path + collection + category searchable** — hit on the folder/studio name, or on a collection like "Favorites"
- **"Sorted by relevance" pill** appears next to the sort dropdown while a search is active (ranking overrides the sort column)
- **Sort options** — Name A-Z/Z-A, Duration, Average Speed, Max Speed (matched tab only)

Filters, search, sort, and view mode are preserved when navigating to the player and back.

## Collections

Collections are curated groups of videos (like playlists but for organizing your library view).

**Creating:**
- Library dropdown → "+ New Collection..."
- Select a source, name the collection, pick videos (Select All available)
- Or: pin a folder as a collection from folder browse mode

**Sync with source:**
- Collections tied to a source folder auto-include new videos that appear in the folder later
- No manual "edit + select all + save" required

**Switching:**
- Library dropdown shows all collections
- Click one to filter the library to just those videos
- "All Videos" shows everything

**External drive awareness:**
- Collections with videos from disconnected drives show an unplug icon
- They can't be selected until the drive reconnects

## Playlists

Separate from collections — playlists are for sequential playback.
- Create via the Playlists view
- Add videos via kebab menu → "Add to Playlist"
- "Play All" auto-advances through the playlist
- Auto-detected funscripts (same-name `.funscript` next to the video) are found when playing from a playlist, not just manually-associated ones

## Categories

Tag videos with colored categories for organization.
- Create categories with custom colors
- Assign via kebab menu → "Assign Category"
- Filter by category in the Categories view

## Kebab Menu

Right-click or click (⋮) on any video for:
- Associate Funscript / Change Funscript
- Associate Subtitle / Change Subtitle
- Add to Playlist
- Assign Category
- Add to Library (collection)
- **Mark as VR / Mark as Flat / Reset VR** — manual override when filename detection gets it wrong. State-aware: the wording reflects what tapping does.
- **Set thumbnail frame… / Upload thumbnail image… / Reset thumbnail** — custom tiles, see below
- Open File Location

## Custom Thumbnails

Two ways to replace a video's auto-generated tile (the default is a frame from the 10% mark):

- **Set thumbnail frame…** (v0.8.0) — a WYSIWYG picker: scrub the slider to any frame and use it. The exact frame you pick is the exact frame you get (v0.8.1), everywhere the tile appears — library grid and list, playlist cards, category cards, and the Up Next card.
- **Upload thumbnail image…** (v0.8.1) — use your own image (jpg/png/webp), e.g. official cover art. The image is imported and downscaled into FunSync's own cache, so the original file can move or be deleted afterwards.

Whichever you set last wins. **Reset thumbnail** returns to the auto-generated frame. Custom choices survive restarts and are included in settings exports.

## Shuffle All

The library header has a **Shuffle All** button (v0.8.0) — plays every currently visible video (i.e. respecting your search/filter/collection) as a shuffled auto-advancing queue. Playlists have their own shuffle toggle, and the queue panel can shuffle the upcoming entries too. Shuffle uses a "bag" model: everything plays once before anything repeats.

The menu auto-closes if you scroll away, change tab, or filter — no more ghost menus on detached cards.

### Manual VR override

When auto-detection misclassifies a video (a community rename, a studio outside the catalog, a flat file dropped in a `/VR/` folder), use the kebab item to fix it:

- **Mark as VR** — forces the video to count as VR for the VR filter and for the VR content server. A purple `VR` pill appears on the thumbnail.
- **Mark as Flat** — forces the video to count as non-VR. A blue `FLAT` pill appears on the thumbnail.
- **Reset VR (currently: VR/Flat)** — clears the override; auto-detection takes over again.

Bulk variant lives in the multi-select toolbar as **VR Type** → modal picker (Mark VR / Mark Flat / Reset). The override is per-video, persisted across sessions, and respected by the Web Remote's VR filter and by HereSphere / DeoVR scene metadata.

For richer per-video control (projection, eye, zoom, FOV, pan), use the [[Player]] page's **VR Format panel** instead.

## Loading States

- Animated dots shown during library scan; cards **skeleton-load** their thumbnails (shimmering placeholders) while previews generate — the grid stays clickable the whole time (v0.8.1)
- Smooth fade transitions when applying filters

## Preview toggles

Two switches in **Settings → Appearance** for large or slow libraries (v0.8.0):

- **Moving previews** — turns off the live video preview on card hover (thumbnails stay). The main lever if a big multi-drive library feels sluggish.
- **Folder previews** — turns off the thumbnail mosaic on folder cards in folder-browse mode (plain folder icons instead).

## Multi-Axis Default

If you have multi-axis hardware (SR6, OSR2, multi-axis-capable Buttplug devices), open **Settings → Playback → Multi-Axis** and flip **Default playback** to *Multi-axis when available*.

When you confirm the switch, FunSync runs a one-shot promotion pass over the entire library. Every eligible video — one with a main funscript AND at least one companion axis file (`.twist`, `.surge`, etc.) AND no explicit per-video selection yet — is auto-assigned to multi-axis playback. The library card picks up the teal **Layers2** badge so you can scan the grid and confirm coverage.

**The promotion is one-way.** Toggling the setting back to Single does NOT revert the assignments — once a video has an active selection, it's sacred. A confirmation modal spells this out before the first switch. The path back to single is the existing per-video Change-Funscript modal.

Videos with an explicit `Single` / `Custom Routing` choice are skipped during promotion. Variant funscripts (Soft / Vibe1 / etc.) are also skipped — they don't carry axis suffixes and remain independently selectable via the V key.
