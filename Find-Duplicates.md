# Find Duplicates

Looks for videos you have more than one copy of, and moves the spares to the Recycle Bin (Trash on Linux) to get the space back.

## Opening it

**Settings (gear icon) → Data → Duplicates → Find duplicates…**

It checks your whole library, then lists groups of copies with how much space each group would free ("3 groups, up to 4.2 GB to reclaim").

## How sure it is

Copies are grouped by how strong the evidence is, strongest first:

| Tier | What it means |
|---|---|
| **Identical** | Same file size, length and content. FunSync proves it by reading parts of the files |
| **Looks the same (Stash)** | Only with [[Stash]] linked: Stash gives them the same picture fingerprint, probably a re-encode |
| **Likely** | Same length, different size, and names that agree. Probably a re-encode |
| **Possible** | Similar names only. **Check these yourself** |

A group is only as strong as its weakest member, so one doubtful file never makes a whole group look certain.

Two numbered clips of the same length ("Episode 01" and "Episode 02") are treated as different videos, not as copies.

It will **not** spot the same video re-encoded at a very different quality.

## Removing spares

- **Nothing is selected for you.** Tick the copies you want gone, or use **Select spares in Identical** (and the same for each tier) to tick every spare in that tier.
- In each group one copy is marked **Keep**: the copy that has a funscript, where there is one. Its box cannot be ticked, so you can never remove your last copy, however you select.
- **Move to Recycle Bin** (Linux: **Move to Trash**) asks once more, with the number of files and their size. Files are never deleted outright; you can get them back from the Recycle Bin if you change your mind.
- A file that is open or read-only is left where it is, and the dialog says how many could not be moved.

## Tips

- Plug in every drive your library uses first. A file on an offline drive cannot be read, so it can never be proven **Identical**.
- Copies that share an identical filename can also simply be hidden from the library view: **Settings → Appearance → Library → Hide duplicate names**. That only changes what the library shows; it does not touch any file.

## Related

[[Library]] · [[Stash]]
