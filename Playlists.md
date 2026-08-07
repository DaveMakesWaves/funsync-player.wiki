# Playlists

Playlists are ordered lists for sequential playback. Collections (see [[Library]]) group videos for browsing; playlists are for watching one after another.

## Creating and filling

- Create one in the **Playlists** view
- Add videos from the library kebab menu, **Organize ▸ Add to Playlist**
- Multi-select in the library to add several at once
- Reorder in list view by dragging the handle, or with the Move up / Move down buttons (keyboard accessible)

## Playing

- **Play All** starts at the top and auto-advances
- **N** and **P** skip to the next and previous video (playlists only, see below)
- **Up Next** shows a countdown card before the next video starts
- The queue panel lets you reorder what is coming without touching the playlist itself

Auto-detected funscripts (a same-name `.funscript` next to the video) are found when playing from a playlist, not just manually associated ones.

## Resume: it remembers where you got to

Added in v0.9.0, and only for playlists, not the main library.

Stop part way through a video and FunSync remembers the position. Next time you open it you are offered **Resume** or **Start over**.

What you see on the tiles:

- **A tick** on videos you watched to the end
- **A progress bar** along the bottom of part-watched ones
- **A last watched marker** on the playlist, showing where you got to

Two things worth knowing about how it decides:

- A video only counts as watched if you reach near the end. The threshold never falls below the halfway point, so a short clip cannot be marked watched a few seconds in.
- Finishing a video clears its resume position. Watched and part-watched are mutually exclusive states, never both.

### Continue

The **Continue** button picks up where you left off. It is slightly smarter than "play the last video I touched":

- If the marked video is not finished, it plays that, resuming if there is a position to resume from
- If the marked video **was** finished, it skips to the first unwatched video after it, wrapping to the start
- If everything is watched, it advances rather than replaying the same video

### Reset

**Reset progress** clears the ticks, the progress bars and the marker for that playlist. It does not remove any videos.

## Shuffle

Shuffle plays **unwatched videos first**, then the watched ones, each half shuffled independently. Watched videos move to the back rather than being dropped, so a playlist you have seen all of still plays.

There is a no-repeats bag, so you will not get the same video twice before the list is exhausted.

## Videos on an external drive

If a video lives on a drive that is not currently connected, it **stays in the playlist**. It greys out with an unplug badge, keeps its place, its resume position and its watched tick, and comes back when you reconnect the drive.

While it is unavailable:

- Clicking it explains rather than failing. If you have just reconnected the drive, it notices and plays
- **Play All** skips it and tells you how many it skipped
- **Continue** never lands on it
- **N** and **P** step over it to the next thing that can actually play
- Shuffle leaves it out entirely

Before v0.9.0 these entries were deleted permanently the moment you opened a playlist with the drive unplugged. That is fixed. Absence of a drive is never treated as deletion of a file.

## Advanced playlist settings

Per playlist, from the playlist's Advanced button:

- **Loop** the playlist
- **Shuffle** on by default
- **Balance by script** so scripted and unscripted videos are spread through the order rather than clumped

## Related

- [[Library]] for collections, categories and folder browsing
- [[Player]] for playback controls
- [[Keyboard Shortcuts]] for the full key list
