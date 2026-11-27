# Library

The library is your central hub for browsing, organizing, and playing videos.

## Source Folders

FunSync scans one or more source folders to build your library.

**Adding sources:**
- First time: click "+ Add Source Folder" on the empty library screen
- After: Settings (gear icon) → **Sources** → "+ Add Source Folder"
- Or: Library dropdown (▾ arrow) → "+ Add Source Folder..."

**Managing sources (Settings → Sources):**
- **Rename** — pencil icon next to the source name
- **Remove** — trash icon; your files are not deleted, and collections tracking that source are switched to follow the folder directly (no data loss)
- **Enable / disable toggle** — keep offline or archive sources in the list without scanning them
- **Drag to reorder** — grip handle on the left; order affects how sources appear in the folder-browse root
- **Overlap detection** — adding a folder that nests inside an existing source (or contains one) is flagged at add-time
- **Recheck** — check again which sources are reachable
- **Stash** — at the bottom of Sources, the optional read-only link to your own Stash server. See [[Stash]]

**Hot-plug detection:**
- External drive disconnects / reconnects are detected within ~30s
- A toast surfaces the status change
- Videos on disconnected drives are marked unavailable rather than removed
- Manual associations (funscript, subtitle, variations) auto-migrate across drive-letter changes by filename

**Offline and unreachable sources (v0.9.1):**
- A source with its toggle **off** is skipped by scans entirely, so an offline NAS or an archive drive costs you nothing and cannot stall a scan
- A source that is on but not answering is given **800ms** to respond rather than blocking on the network, then greys out. **Recheck** brings it back once the drive or NAS is awake
- Your enable/disable choice is remembered separately from whether a source happens to be reachable, so a NAS dropping off does not silently change what you asked for
- **A locked subfolder** (one FunSync is not allowed to read) is skipped, and the rest of the source still shows (v0.10.0). Before, one such folder could make the whole source look empty

**A missing file never removes your data:**

This is worth stating plainly because it used to be untrue. Before v0.9.1, an unreachable source looked identical to one whose files had genuinely been deleted, so the library would tidy up the "missing" script pairings. A sleeping NAS or a drive that was slow to mount could therefore wipe manual funscript associations.

Now nothing is removed unless the location is actually reachable *and* confirms the file is gone, and if the check itself errors it leaves everything alone. The worst case is a stale pairing pointing at a file that really did move, which costs one unmatched video and is trivially fixed. Playlists and categories behave the same way: videos on an offline source stay in them, greyed out and skipped, rather than vanishing. (v0.10.0 fixed the same problem for categories: opening a category while its drive was unplugged used to remove every video on that drive from it.)

A pairing whose script cannot be found stays too: the video's options say **Script not found** and offer **Locate** (see [[Video Options#missing-scripts]]).

If you lost associations on an earlier version, they are very likely recoverable from an automatic snapshot — see [[Troubleshooting]].

**Subfolder scanning:**
- All subfolders are scanned recursively with no depth limit
- Works with any folder structure: flat, per-video folders, separate scripts subfolders, etc.

## Views

### Grid View (default)
Thumbnail cards with video name, duration badge, funscript / subtitle indicators, and **playback-mode badges**. Hover for live video preview. Audio files show the app logo with their title instead of a black tile.

**Playback-mode badges** (info bar, right after the speed badge):
- **Layers2 icon (teal)** — Multi-axis playback is configured. Tooltip shows the script count, e.g. "Multi-axis (3 scripts)." A script with extra axes embedded in it gets the badge too ("Multi-axis — 2 axes embedded in the script", v0.10.0)
- **Cable icon (indigo)** — Custom routing is configured. Tooltip shows the route count.
- **No badge** — Single-axis (the default). Absence is the signal — keeps the grid uncluttered.

Optional extras on cards, in **Settings → Appearance → Library**: a heatmap strip (see below) and a few of each video's [[Tags]] under its name (**Tags on library cards**).

### List View
Compact rows with thumbnail, title, badges, and the ⋮ button. Toggle via the grid/list buttons in the header.

### Folder Browse Mode
Third toggle on the right of the view switches. Displays your library as a folder hierarchy:
- Each source becomes a root folder
- Subfolders appear as folder cards with a thumbnail mosaic built from their contents
- Breadcrumb navigation at the top
- Click a folder to enter it; click "All sources" to return to the root

Filters (search, match status, VR, tags) apply within the current folder — the counts on folder cards reflect the filter. A **"Search everywhere"** pill appears when you're searching inside a folder, letting you escape to global results.

### Pin Folder as Collection
While in folder browse mode, a folder's ⋮ menu has "Pin as Collection" — saves the folder as a named collection that tracks its contents (add new videos to that folder and they auto-appear in the collection). No duplication of library entries.

### Select All in Folder
Bulk action: while in folder browse mode with select mode on, "Select all in folder" grabs every video in the current folder.

### Selecting several videos
- Click **Select** in the library header to enter select mode, then click videos
- **Shift+click** a second video to select everything between it and the first (v0.9.1)
- **Ctrl+A** selects every video currently shown, respecting whatever search and filters are active

Shift+click and Ctrl+A put you into select mode if you were not already in it. The selection bar then offers **Add to Playlist**, **Assign Category**, **Add to Library** (a collection), **Assign Script** (one script for every selected video) and **VR Type** (Mark VR / Mark Flat / Reset).

## Filters

The **Filters** button in the library header opens one panel (a badge counts the active filters):

- **Match status** — All, **Matched** (videos with a paired funscript) or **Unmatched**
- **VR** — All, VR Only or Non-VR
- **Stash** — only with [[Stash]] linked: *Stash rating* and *Organised in Stash*
- **Tags** — a find box, your categories, the tag groups with counts, and *Tags from* (EroScripts, Stash, the script file, you). See [[Tags#the-librarys-tags-filter]]

Each active filter shows as a chip above the grid; click its ✕ to drop it, or **Clear filters**.

Speed sort options (Avg Speed / Max Speed) are disabled on Unmatched because there's no script to compute from.

## Search & Sort

- **Search** — fuzzy matching: token-based, order-independent, diacritic-folded (`café` matches `cafe`), separator-normalised (`My.Video.Title.mp4` matches `my video title`)
- **Exact-title precedence** — typing the exact filename puts that video first
- **Path, collection, category and playlist names are searchable** — hit on the folder/studio name, or on a collection like "Favorites"; since v0.10.0 the desktop search also finds videos by the categories and playlists they are in
- **Short queries** no longer match almost the whole library (v0.10.0, on the phone too)
- Search does **not** match tags: use the Tags filter
- **"Sorted by relevance" pill** appears next to the sort dropdown while a search is active (ranking overrides the sort column)
- **Sort options** (reworked in v0.9.0) — Name, Duration, Date added, Average Speed and Max Speed (speed on matched videos only), each with its own direction. Pick a field to sort by it; click the field again to flip between ascending and descending. The list stays open while you adjust, and each field remembers the direction you last used for it. With [[Stash]] linked there are two more: **Stash Rating** and **Recently Played in Stash**

Sorting a large library with card heatmaps on used to take 6 to 12 seconds; v0.10.0 fixed it.

Filters, search, sort, and view mode are preserved when navigating to the player and back.

## Collections

Collections are curated groups of videos (like playlists but for organizing your library view). They are listed in the **Library** dropdown in the nav bar, and the video options call them **Libraries**.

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

**Adding a video:** its options → **Organise** → **Libraries**, or **Add to Library** in the selection bar.

**External drive awareness:**
- Collections with videos from disconnected drives show an unplug icon
- They can't be selected until the drive reconnects

## Playlists

Separate from collections — playlists are for sequential playback. Full detail, including resume, watched state and progress, is on the [[Playlists]] page.
- Create via the Playlists view
- Add videos from the video's options → **Organise**, or **Add to Playlist** in the selection bar
- "Play All" auto-advances through the playlist
- Auto-detected funscripts (same-name `.funscript` next to the video) are found when playing from a playlist, not just manually-associated ones

## Categories

Sort videos into coloured categories for organization. (For describing what is in a video, see [[Tags]]; any tag can be turned into a category.)
- Create categories with custom colours
- **Give a category an icon** (v0.9.1) — pick one of eight shapes, or any emoji from a searchable browser. Works on categories you create *and* ones you already had, via Edit on the category
- Assign from the video's options → **Organise**, or **Assign Category** in the selection bar
- Filter by category in the Categories view, or with **Filters → Tags → Category** in the library
- **Play All**, **Shuffle All** and **Play options** in a category (v0.10.0)
- Videos on an unplugged drive stay in the category, greyed out; only the remove button takes one out

Category markers sit in the **top-left** of a video tile (v0.9.1 — they previously sat bottom-left, underneath the duration badge) and are twice the size, so they are readable at a glance rather than a row of small dots. Editing a category updates tiles that are already on screen, without needing a rescan or a view change.

Emoji are bundled with FunSync rather than drawn from your system font, so a category icon looks the same on Windows and Linux, and matches what people see on the EroScripts forum.

## Video options and the right-click menu

Since v0.10.0 the **⋮** on a card (or **Alt+Enter**, **Shift+F10** or the **Menu** key on a focused card) opens the video's options: one dialog with Organise, Tags, Script, Subtitles, Playback, Thumbnail, VR and File sections. Everything the old ⋮ menu had is in there. See [[Video Options]].

**Right-click** a card for a quick menu: **Add to queue (next)**, **Add to queue** and **All options…**.

## Favourites

*v0.11.0.* Click the heart on a video, on its library card or while it plays. Your favourites are a playlist of their own, **Favourites**, at the top of [[Playlists]].

## Disable a video

*v0.11.0.* **Disabled** (in the video's options ⋮, or the player's menu while it plays) means FunSync never plays it by itself: not in Play all, Shuffle, Up Next or Next / Previous. You can still play it by hand. **Library ▾ → Disabled videos** lists them, with **Enable** and **Enable all**.

## Scripts without a video

*v0.11.0.* **Filters → Scripts** shows the scripts that have no video, as cards you can play, pair, delete or add to a playlist (**All** shows every script). They play in the [[Script Player]].

## Deleting a video and its files

*v0.11.0.* The video's options (⋮) → **File** → **Delete…** removes the video with its scripts and subtitles. They go to the Recycle Bin by default; **Delete permanently** is there too, behind a warning. A video you downloaded from the [[EroScripts Tab]] can forget its download as well, so the post shows as not downloaded again.

## Load from URL

**Library ▾ → Load from URL** plays a video page's link in FunSync. See [[Load from URL]].

## Custom Thumbnails

Two ways to replace a video's auto-generated tile (the default is a frame from the 10% mark), both in the video's options → **Thumbnail**:

- **Set thumbnail frame…** (v0.8.0) — a WYSIWYG picker: scrub the slider to any frame and use it. The exact frame you pick is the exact frame you get (v0.9.0), everywhere the tile appears — library grid and list, playlist cards, category cards, and the Up Next card.
- **Upload thumbnail image…** (v0.9.0) — use your own image (jpg/png/webp), e.g. official cover art. The image is imported and downscaled into FunSync's own cache, so the original file can move or be deleted afterwards.

Whichever you set last wins. **Reset thumbnail** returns to the auto-generated frame. Custom choices survive restarts and are included in backup exports.

## Shuffle All and Play options

The library header has a **Shuffle All** button (v0.8.0) — plays every currently visible video (i.e. respecting your search/filter/collection) as a shuffled auto-advancing queue. Shuffle uses a "bag" model: everything plays once before anything repeats. Playlists have their own shuffle toggle, and the queue panel can shuffle the upcoming entries too.

**Play options** (v0.10.0), the button next to Shuffle All, set how the Library's Shuffle All and a category's Play All / Shuffle All behave:
- **Loop** — start again from the first video after the last one
- **Give every script an equal turn** — when several videos share one script, that script does not come up more often just because more videos use it
- **Prefer unwatched** — videos you haven't finished play before the ones you have

Equal turns and Prefer unwatched only change a shuffle; Play All in a category keeps the list order. Playlists have their own settings (see [[Playlists]]).

### Manual VR override

When auto-detection misclassifies a video (a community rename, a studio outside the catalog, a flat file dropped in a `/VR/` folder), fix it in the video's options → **VR** → **This video is**:

- **VR** — forces the video to count as VR for the VR filter and for the VR content server. A purple `VR` pill appears on the thumbnail.
- **Flat** — forces the video to count as non-VR. A blue `FLAT` pill appears on the thumbnail.
- **Automatic** — clears the override; auto-detection takes over again (the option says what it detects).

The bulk version lives in the selection bar as **VR Type** (Mark VR / Mark Flat / Reset). The override is per-video, persisted across sessions, and respected by the Web Remote's VR filter and by HereSphere scene metadata. Changes reach the phone and the headset straight away (v0.10.0).

For richer per-video control (projection, eye, zoom, FOV, pan), use the [[Player]] page's **VR Format panel** instead.

## Loading States

- Animated dots shown during library scan; cards **skeleton-load** their thumbnails (shimmering placeholders) while previews generate — the grid stays clickable the whole time (v0.9.0)
- Smooth fade transitions when applying filters

## Library display settings

**Settings → Appearance → Library**:

- **Moving previews on hover** — turn off the live video preview on card hover (thumbnails stay). The main lever if a big multi-drive library feels sluggish.
- **Folder preview thumbnails** — turn off the thumbnail mosaic on folder cards in folder-browse mode (plain folder icons instead).
- **Heatmap on library cards** (v0.9.0, off by default) — each tile with a script gets a slim heat strip under the thumbnail, so you can tell how intense a script is before you open it. Same colour scale as the heatmap on the seek bar.
- **Tags on library cards** (v0.10.0, off by default) — a few of each video's tags under its name. See [[Tags]].
- **Resume progress in playlists** — a progress bar on playlist cards and rows. Playlist playback only; the main library is left unmarked. See [[Playlists]].
- **Hide duplicate names** (v0.9.0) — when several videos share an identical filename (such as the same file in two source folders), show only one; the copy with a script is kept. Matching is on the name only, so different videos that happen to share a name are also collapsed. To find real copies and free the space, use [[Find Duplicates]].
- **One-video folders: offer every script in the folder as a variant** (v0.10.0, off by default) — for journeys and FapLand rounds: when a folder holds just one video, every other script in it is offered in that video's script menu, on the phone too. See [[Script Variations]].

## Multi-Axis Default

**Settings → Playback → Multi-Axis → Default playback** decides what happens with videos that have companion axis files (`.twist`, `.surge`, etc.):

- **Multi-axis when available (default)** — FunSync auto-assigns multi-axis playback to every video with a main funscript AND at least one companion axis file AND no explicit per-video choice yet. The library card picks up the teal **Layers2** badge so you can scan the grid and confirm coverage.
- **Single axis** — videos with companion files play single-axis until you switch them yourself.

New installs start on Multi-axis (v0.10.0). An install updated from an earlier version may keep the value it had, so check this setting if your multi-axis files play single-axis. Picking Multi-axis no longer freezes the window on a big library (v0.10.0).

**The promotion is one-way.** Switching back to Single does NOT revert the assignments — once a video has an active selection, it is kept. A confirmation spells this out before the switch, with the number of videos affected. The path back to single is per video: its options → **Script** → **Change…**.

Videos with an explicit `Single` / `Custom Routing` choice are skipped during promotion. Variant funscripts (Soft / Vibe1 / etc.) are also skipped — they don't carry axis suffixes and remain independently selectable via the V key.
