# Playlists

Playlists are ordered lists for sequential playback. Collections (see [[Library]]) group videos for browsing; playlists are for watching one after another.

## Creating and filling

- Create one in the **Playlists** view (**New Playlist**)
- Add a video from its options: the **⋮** on its library card → **Organise** → tick the playlist (or **New playlist…**). See [[Video Options]]
- Select several videos in the library and use **Add to Playlist** in the selection bar
- Reorder in list view by dragging the handle, or with the Move up / Move down buttons (keyboard accessible)
- **Sort by name** (A-Z or Z-A, v0.10.0) reorders the playlist, with Undo
- **Select** mode in a playlist (v0.10.0) lets you move or remove several videos at once. Removing them from the playlist never touches the video files

## Playing

- **Play All** starts at the top and auto-advances
- **Loop** and **Shuffle** are toggles on the playlist. Since v0.10.0 they also apply when you start from a card click or **Continue**, not only from Play All
- **N** and **P** skip to the next and previous video in the list
- **Up Next** shows a countdown card before the next video starts
- The queue panel (Shift+Q) lets you reorder what is coming without touching the playlist itself

Auto-detected funscripts (a same-name `.funscript` next to the video) are found when playing from a playlist, not just manually associated ones.

## Resume: it remembers where you got to

Added in v0.9.0, and only for playlists, not the main library.

Stop part way through a video and FunSync remembers the position (it is saved every few seconds while a playlist plays, and when you pause, in the pop-out player too). Next time you open that video from the playlist, a **Continue watching?** dialog offers **Resume from 12:34** or **Start over**. Closing the dialog with Escape resumes, so you never lose the position by accident.

When a playlist moves on by itself (Up Next or Play All), the next video simply resumes from its saved position, with a short "Resumed from …" toast. The Up Next card shows **Resume** and **Start over** buttons for that video beforehand.

What you see on the tiles:

- **A tick** on videos you watched to the end
- **A progress bar** along the bottom of part-watched ones (switch these off with **Settings → Appearance → Library → Resume progress in playlists**)
- **A last watched marker** on the playlist, showing where you got to

A video's options also show its progress (**Playback → Progress**: "Watched to 12:30 of 40:00"), with **Reset progress**.

Two things worth knowing about how it decides:

- A video only counts as watched if you reach near the end. The threshold never falls below the halfway point, so a short clip cannot be marked watched a few seconds in.
- Finishing a video clears its resume position. Watched and part-watched are mutually exclusive states, never both.

### Continue

The **Continue** button picks up where you left off. It is slightly smarter than "play the last video I touched":

- If the marked video is not finished, it plays that, resuming if there is a position to resume from
- If the marked video **was** finished, it skips to the first unwatched video after it, wrapping to the start
- If everything is watched, it advances rather than replaying the same video

### Reset

**Reset progress** clears the ticks, the progress bars and the marker for that playlist. It does not remove any videos. A video that is in more than one playlist loses its saved position in the others too, since there is one position per video.

## Shuffle

Shuffle uses a no-repeats bag: you will not get the same video twice before the list is exhausted. When a shuffled playlist loops, the next round is shuffled again.

## Advanced playlist settings

Per playlist, from the playlist's **Advanced playlist settings** button. Both options only change a shuffle, so they are greyed out while Shuffle is off:

- **Give every script an equal turn**: some scripts are used by more than one video, which normally makes them come up more often when shuffling. With this on, each script gets the same chance however many videos share it
- **Prefer unwatched**: videos you haven't finished play before the ones you have. Watched videos still play, just last

## Videos on an external drive

If a video lives on a drive that is not currently connected, it **stays in the playlist**. It greys out with an unplug badge, keeps its place, its resume position and its watched tick, and comes back when you reconnect the drive.

While it is unavailable:

- Clicking it explains rather than failing. If you have just reconnected the drive, it notices and plays
- **Play All** skips it and tells you how many it skipped
- **Continue** never lands on it
- **N** and **P** step over it to the next thing that can actually play
- Shuffle leaves it out entirely

Before v0.9.0 these entries were deleted permanently the moment you opened a playlist with the drive unplugged. That is fixed. Absence of a drive is never treated as deletion of a file.

## Following a category or folder

*v0.11.0.* A playlist can fill itself. Press **Follow…** on it and choose **A category**, **A library folder** or **Another folder**: every video that matches is added, now and whenever new ones appear. Nothing you removed by hand comes back, and nothing is taken out because a drive is offline. You can still add, remove and reorder videos yourself.

## Covers, search and Favourites

*v0.11.0.*

- **Set a cover image** gives a playlist your own picture; **Remove the cover image** goes back to the automatic one.
- **Search playlists** at the top finds one by name.
- **Favourites** is a built-in playlist that the heart on a video fills.

## Scripts in a playlist

*v0.11.0.* A script with no video can go in a playlist like a video. It plays in its turn in the [[Script Player]], and the playlist carries on when it ends.

## Stash Groups

With [[Stash]] linked, your Stash Groups show in the Playlists view under **From Stash**, as read-only "Stash: *group name*" playlists that follow Stash. **Add to queue** queues a group's videos, and **Copy to my playlists** makes an ordinary playlist from it that you can edit.

## Related

- [[Library]] for collections, categories and folder browsing
- [[Player]] for playback controls
- [[Keyboard Shortcuts]] for the full key list
