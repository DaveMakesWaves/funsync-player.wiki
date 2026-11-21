# Stash

*Added in v0.10.0.*

If you run your own [Stash](https://stashapp.cc/) server, FunSync can link to it and bring in each scene's tags, performers, studio, rating and markers. The link is **read-only**: FunSync never changes anything in Stash.

It is off, and out of the way, until you set it up.

## Requirements

- Your own Stash server, **v0.27.0 or newer**, that this PC can reach (on this PC or on your network).
- Stash needs to have scanned the same video files FunSync has. FunSync matches by file content, so the folder names do not have to agree.

## Setting it up

**Settings (gear icon) → Sources**, then scroll to **Stash** at the bottom.

1. **Address**: your Stash's address, starting with `http://` or `https://`, for example `http://127.0.0.1:9999`.
2. **API key**: only if your Stash has a username and password. In Stash it is under **Settings → Security → API Key**.
3. **Test connection**. A good test says which Stash version answered and how many scenes it has.
4. **Link Stash** (it works after a good test).
5. **Sync now** brings in the data. It shows its progress and has a **Cancel**.

Tick **Sync with Stash when FunSync starts** for one sync after the first library scan each launch. Otherwise FunSync only syncs when you press Sync now.

## How videos are matched

FunSync matches each video to a Stash scene by **file content** (the same file fingerprint, *oshash*, that Stash uses), not by its path.

- **One matching scene**: the video is linked.
- **Several possible scenes**, or a file at the same path that is not the same file: the video goes into **Need a check**. Press **Choose…** and pick **Use this scene**, **None of these**, **Use it anyway** or **Ignore**.
- Links you made yourself, and your **Not this scene** answers, are kept on every sync.
- If a sync links a video to a different scene (for example after scenes were merged in Stash), it is listed under **Re-linked**, with **Undo**.

**Path rules (advanced)**: only needed when Stash sees your videos under other folder names, for example in Docker or on a NAS. Each rule pairs a *FunSync folder* with the *Stash folder* it appears as. FunSync always matches by fingerprint first; path rules only help a second check.

## What you get

- **The video options' File → Stash section**: the scene's title, date, studio, code, rating, performers and markers, plus plays, last played and O-count. Buttons: **Sync this video**, **Find in Stash…** (search your Stash and link a scene by hand), **Not this scene…**, **Unlink** and **Open in Stash** (opens your browser). See [[Video Options]].
- **Stash tags** in the library's Tags filter, under *Tags from: Stash*. See [[Tags]].
- **Scene markers on the seek bar**, on the chapter strip, named "Stash marker: …".
- **Sorting** by *Stash Rating* and by *Recently Played in Stash*.
- **Filters**: *Stash rating* ("Rated 3 stars or more", and so on) and *Organised in Stash*, in **Library → Filters → Stash**.
- **Stash Groups as playlists**: each group shows in **Playlists → From Stash** as a read-only "Stash: *group name*" playlist that follows Stash. To change one, change it in Stash and sync. **Add to queue** queues its videos; **Copy to my playlists** makes your own editable copy. Scenes with no linked video in FunSync are skipped when the group plays.
- **Use Stash's tag aliases and sub-tags** (off by default): tags show under Stash's spelling when Stash lists theirs as an alias, and picking a tag also finds its sub-tags. See [[Tags#stash-aliases-and-sub-tags]].
- A **Looks the same (Stash)** tier in [[Find Duplicates]].

## Privacy and security

- FunSync **never writes to Stash**.
- The API key is only ever sent to the address it was saved for, and is never written to a log.
- If Stash is on another computer and the address is `http://`, the key travels unencrypted over your network. The setting warns you. Keep Stash on this PC, or use https.
- Stash listens on every network address unless you tell it not to. If it runs on this PC, use `127.0.0.1` (and set Stash's own host to `127.0.0.1`), or give Stash a username and password and paste its API key here.
- **Self-signed https certificate** (a NAS, say): FunSync shows the certificate's fingerprint and offers **Trust this certificate**, for that exact address only. Compare the fingerprint with the one your server shows first. **Stop trusting** undoes it.
- The key is stored **encrypted** on this PC. On the portable build, and on installs where Windows encryption is not available, it is stored in plain text in FunSync's data folder, and the setting says so.

## Turning it off or removing it

- **Turn off** hides everything from Stash in FunSync and keeps its data; **Turn on** brings it back.
- **Change…** edits the address or key.
- **Remove Stash data…** removes the Stash data for every video (and the saved key), with Undo. Nothing changes in Stash, and your own tags and hides stay.

## Known limits (v0.10.0)

- Tested against a local Stash v0.32.0 with a small library. Older versions, big libraries, password-protected servers and a NAS with its own certificate have not been tried on real setups yet. Reports welcome.
- Stash Groups are not on the phone or in HereSphere yet.

## Related

[[Video Options]] · [[Tags]] · [[Find Duplicates]] · [[Playlists]]
