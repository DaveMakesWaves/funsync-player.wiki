# Pop-out & Mini Player

Two ways to keep watching while you do something else in FunSync — both added in v0.8.0.

## Pop-out player (detached window)

Put the video in its own window — fullscreen it on a second monitor, or keep browsing the library in the main window while it plays.

**Open**: player overflow menu (`⋮`) → **Pop out player**.

The pop-out is a real player, not a mirror:

- Full control bar with **heatmap seek bar, chapters, hover thumbnails, variant selector, playback speed, A-B loop, prev/next**, keyboard shortcuts, and the `?` help overlay.
- **Devices follow the pop-out** — the sync engines re-anchor to the detached window's playback, same as they do for VR or the web remote.
- The **main window is free**: browse the library, manage playlists, whatever. Clicking a new video in the library loads it into the pop-out.
- **Queue keeps working**: Play All advances inside the pop-out when a video ends, and the **Up Next** countdown card appears there too.
- **Close the window** to fold playback back into the main player, devices re-attach automatically.

Limitations: videos loaded by drag-and-drop (blob URLs) can't pop out — they fall back to the inline player. The pop-out is also unavailable while VR or the Web Remote is driving playback (one thing drives the devices at a time).

## Mini player

Leave the player view while a video is playing and it docks into a small corner overlay instead of stopping — like YouTube's miniplayer.

- Keeps playing (and keeps devices syncing) while you browse the library, playlists, or categories.
- Click the mini player to expand back to the full player view; use its close button to stop playback.
- Auto-advance still works — a queue keeps playing in the corner, with a compact Up Next strip.
- Toggle the behavior in **Settings → Playback → Mini player** (on by default).

## Queue panel

The queue panel (up-next list, history, and drag-to-reorder for your queued items) opens from the player top bar — and since v0.8.0 also from the **library header's queue button**, so you can inspect and reorder the queue while browsing with the mini player or pop-out running.
