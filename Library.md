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

**Offline and unreachable sources (v0.9.1):**
- A source with its toggle **off** is skipped by scans entirely, so an offline NAS or an archive drive costs you nothing and cannot stall a scan
- A source that is on but not answering is given **800ms** to respond rather than blocking on the network, then greys out. A **Recheck** button brings it back once the drive or NAS is awake
- Your enable/disable choice is remembered separately from whether a source happens to be reachable, so a NAS dropping off does not silently change what you asked for

**Your manual pairings are safe when a drive is offline (v0.9.1):**

This is worth stating plainly because it used to be untrue. Before v0.9.1, an unreachable source looked identical to one whose files had genuinely been deleted, so the library would tidy up the "missing" script pairings. A sleeping NAS or a drive that was slow to mount could therefore wipe manual funscript associations.

Now nothing is removed unless the location is actually reachable *and* confirms the file is gone, and if the check itself errors it leaves everything alone. The worst case is a stale pairing pointing at a file that really did move, which costs one unmatched video and is trivially fixed. Playlists behave the same way: videos on an offline source stay in the playlist, greyed out and skipped, rather than vanishing.

If you lost associations on an earlier version, they are very likely recoverable from an automatic snapshot — see [[Troubleshooting]].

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

### Selecting a range (v0.9.1)
- **Shift+click** a second video to select everything between it and the first
- **Ctrl+A** selects every video currently shown, respecting whatever search, tab or filter is active

Both put you into select mode if you were not already in it, so there is no need to turn it on first. The selection tick no longer disappears when the grid redraws.

## Tabs

- **Matched** — videos with a paired funscript (default)
- **Unmatched** — videos without a funscript

Speed sort options (Avg Speed / Max Speed) are disabled on the Unmatched tab because there's no script to compute from. Sort resets to Name A-Z on every tab switch.

## Search & Sort

- **Search** — fuzzy matching: token-based, order-independent, diacritic-folded (`café` matches `cafe`), separator-normalised (`My.Video.Title.mp4` matches `my video title`)
- **Exact-title precedence** — typing the exact filename puts that video first
- **Path + collection + category searchable** — hit on the folder/studio name, or on a collection like "Favorites"
- **"Sorted by relevance" pill** appears next to the sort dropdown while a search is active (ranking overrides the sort column)
- **Sort options** (reworked in v0.9.0) — five fields, each with its own direction toggle: Name, Duration, Date added, Average Speed and Max Speed (speed on the matched tab only). Pick a field to sort by it; click the field again to flip between ascending and descending. The list stays open while you adjust, and each field remembers the direction you last used for it.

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

Separate from collections — playlists are for sequential playback. Full detail, including resume, watched state and progress, is on the [[Playlists]] page.
- Create via the Playlists view
- Add videos via kebab menu → "Add to Playlist"
- "Play All" auto-advances through the playlist
- Auto-detected funscripts (same-name `.funscript` next to the video) are found when playing from a playlist, not just manually-associated ones

## Categories

Tag videos with coloured categories for organization.
- Create categories with custom colours
- **Give a category an icon** (v0.9.1) — pick one of eight shapes, or any emoji from a searchable browser. Works on categories you create *and* ones you already had, via Edit on the category
- Assign via kebab menu → "Assign Category"
- Filter by category in the Categories view

Category markers sit in the **top-left** of a video tile (v0.9.1 — they previously sat bottom-left, underneath the duration badge) and are twice the size, so they are readable at a glance rather than a row of small dots. Editing a category updates tiles that are already on screen, without needing a rescan or a view change.

Emoji are bundled with FunSync rather than drawn from your system font, so a category icon looks the same on Windows and Linux, and matches what people see on the EroScripts forum.

## Kebab Menu

Right-click or click (⋮) on any video. Frequent actions sit at the top level; per-video configuration is grouped into expandable sections (v0.9.0):

- **Play next** / **Add to queue**
- **Organize ▸** — Add to Playlist, Assign Category, Add to Collection
- **Scripts & subtitles ▸** — Associate/Change/Remove Funscript, Extract embedded axes (when detected), Associate/Change/Remove Subtitle
- **Thumbnail ▸** — Set thumbnail frame, Upload thumbnail image, Reset (see Custom Thumbnails below)
- **VR ▸** — Mark as VR / Mark as Flat / Reset (state-aware wording) and VR Format…
- **Open File Location**

Click a group to expand it in place; opening another closes the first. The menu is never cut off — near screen edges it repositions and can overlay the filter bar. It auto-closes if you scroll away, change tab, or filter.

## Custom Thumbnails

Two ways to replace a video's auto-generated tile (the default is a frame from the 10% mark):

- **Set thumbnail frame…** (v0.8.0) — a WYSIWYG picker: scrub the slider to any frame and use it. The exact frame you pick is the exact frame you get (v0.9.0), everywhere the tile appears — library grid and list, playlist cards, category cards, and the Up Next card.
- **Upload thumbnail image…** (v0.9.0) — use your own image (jpg/png/webp), e.g. official cover art. The image is imported and downscaled into FunSync's own cache, so the original file can move or be deleted afterwards.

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

- Animated dots shown during library scan; cards **skeleton-load** their thumbnails (shimmering placeholders) while previews generate — the grid stays clickable the whole time (v0.9.0)
- Smooth fade transitions when applying filters

## Preview toggles

Two switches in **Settings → Appearance** for large or slow libraries (v0.8.0):

- **Moving previews** — turns off the live video preview on card hover (thumbnails stay). The main lever if a big multi-drive library feels sluggish.
- **Folder previews** — turns off the thumbnail mosaic on folder cards in folder-browse mode (plain folder icons instead).

## Heat strip on tiles (v0.9.0)

Opt in from **Settings → Appearance**. Each tile with a script gets a slim heat strip along the bottom, so you can tell how intense a script is before you open it. Same colour scale as the heatmap on the seek bar.

## Hide duplicate names (v0.9.0)

A toggle in **Settings → Library**. When on, videos with exactly the same filename are collapsed so only one appears. Useful if the same file lives in more than one source folder. Matching is on the name only, so different videos that happen to share a name are also collapsed.

## Multi-Axis Default

If you have multi-axis hardware (SR6, OSR2, multi-axis-capable Buttplug devices), open **Settings → Playback → Multi-Axis** and flip **Default playback** to *Multi-axis when available*.

When you confirm the switch, FunSync runs a one-shot promotion pass over the entire library. Every eligible video — one with a main funscript AND at least one companion axis file (`.twist`, `.surge`, etc.) AND no explicit per-video selection yet — is auto-assigned to multi-axis playback. The library card picks up the teal **Layers2** badge so you can scan the grid and confirm coverage.

**The promotion is one-way.** Toggling the setting back to Single does NOT revert the assignments — once a video has an active selection, it's sacred. A confirmation modal spells this out before the first switch. The path back to single is the existing per-video Change-Funscript modal.

Videos with an explicit `Single` / `Custom Routing` choice are skipped during promotion. Variant funscripts (Soft / Vibe1 / etc.) are also skipped — they don't carry axis suffixes and remain independently selectable via the V key.
