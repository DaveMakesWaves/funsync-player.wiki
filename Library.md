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
Thumbnail cards with video name, duration badge, funscript/subtitle indicators. Hover for live video preview.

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
- Open File Location

The menu auto-closes if you scroll away, change tab, or filter — no more ghost menus on detached cards.

## Loading States

- Spinner shown during library scan
- Smooth fade transitions when applying filters
- Interactions blocked during scan to prevent stale results
