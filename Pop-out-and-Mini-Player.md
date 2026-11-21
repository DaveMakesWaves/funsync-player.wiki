# Pop-out & Mini Player

Two ways to keep watching while you do something else in FunSync, both added in v0.8.0.

## Pop-out player (detached window)

Put the video in its own window: fullscreen it on a second monitor, or keep browsing the library in the main window while it plays.

**Open**: player overflow menu (`⋮`) → **Pop out player**. The same item reads **Bring player back** while it is out.

The pop-out is a real player, not a mirror:

- Full control bar with **heatmap seek bar, chapters, hover thumbnails, variant selector, playback speed, A-B loop, prev/next**, keyboard shortcuts, and its own shortcut card (press `?`).
- **X** ([[Orgasm Switch]]) and **Z** ([[Edge Hold]]) work in the pop-out too (v0.10.0).
- **Devices follow the pop-out**: the sync engines re-anchor to the detached window's playback, same as they do for VR or the web remote.
- The **main window is free**: browse the library, manage playlists, whatever. Clicking a new video in the library loads it into the pop-out.
- **Queue keeps working**: Play All advances inside the pop-out when a video ends, and the **Up Next** countdown card appears there too.
- It opens with your volume and loop setting.
- Pressing **E** while the player is popped out opens the script editor in its own window too.
- **Close the window** to fold playback back into the main player; devices re-attach automatically.

Fixed in v0.10.0: your keys, a global play/pause hotkey and Play All no longer start a hidden second copy of the video in the main window. A pop-out that crashes or freezes is noticed: a crash brings the video back into the main window, and a frozen one stops your devices and offers **Close player window**. A minimised pop-out comes back to the front when needed.

Limitations: the pop-out supports local library videos; videos loaded by drag-and-drop fall back to the inline player. It is also unavailable while a phone or VR headset is connected (one thing drives the devices at a time).

## Mini player

Leave the player view while a video is playing and it can dock into a small corner overlay instead of stopping, like YouTube's miniplayer.

- Keeps playing (and keeps devices syncing) while you browse the library, playlists or categories.
- Buttons: **Play / pause**, **Back to player** and **Close mini-player** (which stops playback).
- Auto-advance still works: a queue keeps playing in the corner, with a compact Up Next strip.
- Turn it on or off with **Settings → Playback → Playback → Keep playing while browsing**.

**New installs start with it off** (v0.10.0), so going back to the library stops the video and the device unless you ask otherwise. If you updated from an earlier version, your setting stays as it was.

## Queue panel

The queue panel (up-next list, history, and drag-to-reorder for your queued items) opens from the player top bar, from the **queue button** in the library header, or with **Shift+Q**. Since v0.10.0 the button is in the Playlists and Categories views too, and **Esc** closes the panel. You can inspect and reorder the queue while browsing with the mini player or pop-out running.
