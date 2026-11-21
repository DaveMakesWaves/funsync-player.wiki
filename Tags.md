# Tags

*Added in v0.10.0.*

Tags describe a video: who is in it, what device the script is for, how long it is, what happens in it. They are separate from [[categories|Library#categories]]: a category is a group you sort videos into yourself, tags describe what is in a video, and a video can have any number of them. You can turn any tag into a category.

## Where tags come from

FunSync collects tags from up to four places and shows them together. It never rewrites any of them.

| Source | Where the tags come from |
|---|---|
| **You** | Tags you type in a video's Tags section |
| **EroScripts** | The tags on the script's EroScripts post, fetched when you press **Get tags from EroScripts** |
| **The script file** | Tags in the funscript file's own metadata, read automatically |
| **Stash** | The scene's tags, performers and studio, if you link [[Stash]] |

Tags are sorted into groups: VR, Display, Length, Device, Axis, Script type, Sexuality, Threesome, Content, Performer, Creator and Studio. A tag FunSync does not recognise goes under Content.

## A video's Tags section

Open the video's options (⋮ on the card, see [[Video Options]]) and pick **Tags**.

- **Tags on this video (N)**: every tag from every source in one list, grouped. A find box narrows a long list.
- **Add a tag…**: type it and press **Add**. Suggestions come from tags you already use. To put a tag in a group, type the group first, for example `device:the handy` or `performer:Jane Doe`.
- Each tag has a menu:
  - **Show videos with this tag**: closes the dialog and filters the library to that tag
  - **Make a category from this tag…**: makes a category (or adds to an existing one of that name) holding every video with the tag. It tells you how many videos that is first
  - **Remove from this video**
- Removing a tag you added deletes it. Removing one that came from EroScripts, the script file or Stash **hides** it on this video only; nothing changes at the source. Hidden tags are listed under **Hidden on this video**, with **Show again**.
- **Where they came from** lists each source: the EroScripts post (title, creator, the date you got its tags, and *gone from EroScripts* if the post was removed), the script file's tag count, and Stash's tags, performers and studios.

Every change shows a toast with **Undo**.

## Getting tags from EroScripts

Per video, from its Tags section. There is no background batch: FunSync only asks EroScripts when you press the button.

1. The video needs to know which EroScripts post its script came from. Scripts you downloaded through FunSync's EroScripts panel already know it. For anything else, use one of:
   - **Paste a post link…** (an address starting with `https://discuss.eroscripts.com/t/`)
   - **Find the post on EroScripts…**: search, then pick the post. Nothing is downloaded
   - **Change post…** if the linked post is the wrong one
2. Press **Get tags from EroScripts**. It needs your EroScripts login (**Log in to get tags…** if you are not logged in) and sends one request at a time.

Linking a post sends nothing. The tags only come in when you press Get tags.

Good to know:

- Some creators link every script to their own **script index** ("Content Hub", "Script Index") rather than to the video's own post. FunSync does not use an index post's tags for a video unless you picked that post yourself, and says so. Use Find the post to link the video's own post.
- If EroScripts asks FunSync to wait, the button says how many seconds.
- If a post is removed from EroScripts, the tags you already got are kept.

## The library's Tags filter

**Library → Filters → Tags.**

- A **Find a tag** box.
- **Category**: your own categories.
- The tag groups, each with the number of videos per tag. Long groups show ten rows, then **Show all**.
- **Tags from**: EroScripts, Stash, The script file, You. Use it to see, for example, only the videos you tagged yourself.

How picks combine: tags picked in the **same group** match any of them (Performer: A *or* B); picks in **different groups** must all match (Performer: A *and* Device: The Handy). Each pick shows as a chip above the grid; click its ✕ to drop it, or **Clear filters** to drop all of them.

Worth knowing:

- The library **search box does not search tags**. Use the Tags filter.
- The Tags filter is not remembered when you close FunSync.
- It works together with Match status, VR and the search box.

## Tags on cards

**Settings → Appearance → Library → Tags on library cards** (off by default) shows a few of each video's tags under its name, then "+N". The video's options list them all.

## On the phone

The [[Web Remote]]'s filter sheet has the same Tags filter, and returns the same videos as the desktop.

## Moving files

Tags and categories follow a video you move to another folder inside your sources.

## Stash aliases and sub-tags

With [[Stash]] linked, **Settings → Sources → Stash → Use Stash's tag aliases and sub-tags** (off by default) shows tags from every source under Stash's name when Stash lists their spelling as an alias, and picking a tag in the Tags filter also finds its sub-tags. Tags you hid stay hidden. Turn it off and every tag shows as before.

## Related

[[Video Options]] · [[Library]] · [[EroScripts Integration]] · [[Stash]]
