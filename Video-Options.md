# Video Options

*Added in v0.10.0. It replaces the old ⋮ menu on library cards.*

Every video in the library has one options dialog that holds everything you can set for it: playlists and categories, tags, its script and variations, subtitles, sync offset, thumbnail, VR settings and file details. It is laid out like Settings, with its sections in a list down the left.

## Opening it

- Click the **⋮** on a library card or list row.
- From the keyboard: Tab to a card's ⋮, then press **Alt+Enter**, **Shift+F10** or the **Menu** key.
- **Right-click** a card for a quick menu: **Add to queue (next)**, **Add to queue** and **All options…** (which opens this dialog).

## The top of the dialog

The header shows the thumbnail and name, and a line of facts: whether the video counts as VR (detected or set by you), how its script is paired, and its average and top speed. Under that are its categories and, if you watched part of it in a playlist, how far you got.

Three buttons: **Play**, **Add to queue (next)** and **Add to queue**.

Changes take effect straight away. Most of them show a toast with **Undo**.

## Organise

Tick boxes for every **playlist**, **category** and **library** (your collections from the Library dropdown) the video is in. **New playlist…** and **New category…** make one and add the video to it. A collection that follows a folder says *(synced with its source)*.

## Tags

The video's tags from every source, in one list. See [[Tags]].

## Script

- **Funscript**: the script that plays and how it was paired: *Paired by name*, *First script in its folder*, *Paired by name, with its axis files*, *Chosen by you*, *Multi Axis, chosen by you* or *Custom Routing, chosen by you*.
- **Change…** opens the Associate Funscript window (Single Axis, Multi Axis, Custom Routing; see [[Script Association]]). **Find on EroScripts…** searches EroScripts for this video (see [[EroScripts Integration]]).
- **Mode**: *Single script*, *Multi Axis (N axes)* or *Custom Routing (N routes)*.
- **Saved pairings**: if you set up more than one mode for the video, each is listed with *plays now* or *saved, not playing*.
- **Variations**: each one is marked *from the folder* or *added by you*. **Play first** makes one the video's default; a variation you added can be removed from the list; **Add variation…** adds more. If **Random script variation** is on in Settings, the dialog says that a random one plays instead. See [[Script Variations]].
- **Embedded axes**: for a script that carries extra axes inside it, **Extract embedded axes (N)…** saves them as companion `.funscript` files, without having to play the video first.
- **Unpair**: removes the pairing you made, with a confirm and Undo. The file stays on disk. The confirm says what the video plays afterwards (its own same-name script, or nothing) and whether a Multi Axis set or Custom Routing goes with it.

A script paired by its file name cannot be unpaired here, because nothing was saved to remove. The dialog says so: rename or move the `.funscript` to unpair it.

### Missing scripts

A pairing is **never removed just because its script is missing**, for example on an unplugged drive or after a folder was renamed. The dialog says **Script not found** and offers **Locate**, which opens the file picker in the folder where the script should be. Pick the file and it plays in place of the old one (with Undo).

If the script you chose cannot be read right now, the video plays its own script meanwhile, and the dialog says your pairing is kept.

## Subtitles

The subtitle file, if there is one, with **Associate Subtitle** and **Unpair subtitle**. A subtitle paired by file name is unpaired by renaming or moving the file.

## Playback

- **Sync Offset**: an offset for this video only, added on top of every device's own offset while it plays, in VR too. Negative fires earlier. The same value is in **Devices → Sync → This video**. See [[Device Setup#offset--sync-panel]].
- **Progress**: how far you watched it in a playlist ("Watched to 12:30 of 40:00 (31%)" or "Not started"), with **Reset progress**.

## Thumbnail

Says where the tile comes from (*Made from the video*, *A frame you picked* or *An image you uploaded*), with **Set thumbnail frame…**, **Upload thumbnail image…** and **Reset thumbnail**. See [[Library#custom-thumbnails]].

## VR

- **This video is**: *Automatic* (it says what it detects), *VR* or *Flat*. This replaces the old Mark as VR / Mark as Flat menu items.
- **VR Format**: a summary of the projection, with **VR Format…** to open the full panel (see [[Player#vr-format-panel-manual-override]]).

## File

Path, folder, size and source, with **Open File Location** and **Copy path**.

With [[Stash]] linked, this section also shows the video's Stash scene: title, date, studio, code, rating, performers and markers, plays, last played and O-count, with **Sync this video**, **Find in Stash…**, **Not this scene…**, **Unlink** and **Open in Stash**.

## Related

[[Library]] · [[Tags]] · [[Script Association]] · [[Script Variations]] · [[Stash]]
