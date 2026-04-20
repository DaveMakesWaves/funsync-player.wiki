# Library

The library is your central hub for browsing, organizing, and playing videos.

## Source Folders

FunSync scans one or more source folders to build your library.

**Adding sources:**
- First time: click "+ Add Source Folder" on the empty library screen
- After: Settings (gear icon) → Sources tab → "+ Add Source Folder"
- Or: Library dropdown (▾ arrow) → "+ Add Source Folder..."

**Managing sources:**
- Settings → Sources tab shows all sources with rename and delete buttons
- External drives: if a source is on a disconnected drive, it's automatically detected and skipped
- Reconnecting a drive: the library refreshes within 30 seconds (polling)

**Subfolder scanning:**
- All subfolders are scanned recursively with no depth limit
- Works with any folder structure: flat, per-video folders, separate scripts subfolders, etc.

## Views

### Grid View (default)
Thumbnail cards with video name, duration badge, funscript/subtitle indicators. Hover for live video preview.

### List View
Compact rows with thumbnail, title, badges, and kebab menu. Toggle via the grid/list buttons in the header.

## Tabs

- **Matched** — videos with a paired funscript (default)
- **Unmatched** — videos without a funscript

## Search & Sort

- **Search** — fuzzy matching (type partial names, handles special characters)
- **Sort** — Name A-Z/Z-A, Duration, Average Speed, Max Speed

Filters, search, sort, and view mode are preserved when navigating to the player and back.

## Collections

Collections are curated groups of videos (like playlists but for organizing your library view).

**Creating:**
- Library dropdown → "+ New Collection..."
- Select a source, name the collection, pick videos (Select All available)

**Switching:**
- Library dropdown shows all collections
- Click one to filter the library to just those videos
- "All Videos" shows everything

**External drive awareness:**
- Collections with videos from disconnected drives show an unplug icon
- They can't be selected until the drive reconnects

## Playlists

Separate from collections — playlists are for sequential playback.
- Create via Library → Playlists view
- Add videos via kebab menu → "Add to Playlist"
- "Play All" auto-advances through the playlist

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

## Loading States

- Spinner shown during library scan
- Smooth fade transitions when applying filters
- Interactions blocked during scan to prevent stale results
