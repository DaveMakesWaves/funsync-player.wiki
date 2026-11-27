# EroScripts Integration

Search and download funscripts from the EroScripts community directly within FunSync.

> **New in v0.11.0:** the [[EroScripts Tab]] browses the site with feeds, tags and Hide, and downloads a post's video as well as its script. This page covers logging in, searching from a video, and Get Script.

## Accessing

Click the **EroScripts** button in the nav bar (between Library/Playlists/Categories and Devices).

## Login

1. Click the EroScripts button to open the panel
2. Click **Log In** — a small browser window opens pointing at the real EroScripts login page
3. Sign in using whatever method you have configured on your EroScripts account
4. The window closes itself once your session cookie is captured; session persists across app restarts (stored securely via safeStorage)

Because the login happens in a real browser context (not a custom form inside the app), every authentication method EroScripts supports works:

- Password + TOTP authenticator app
- Password + backup code
- **Password + WebAuthn hardware key** (YubiKey, Titan, etc.)
- Any future method EroScripts adds (passkeys, OAuth providers, email-link login, etc.)

The EroScripts button turns **green** when logged in. A login that timed out counts as logged out everywhere (v0.10.0); it no longer shows "Connected".

**Searching needs the login** (v0.10.0). Logged out, the panel says "Log in to EroScripts to search."

**Privacy:** FunSync identifies itself to the forum with a browser-style User-Agent that names FunSync Player, and the login cookie is only ever sent to the forum.

> **Cloudflare "high load" page** — if EroScripts is under heavy load you'll see a "Server is currently experiencing high load" page instead of the login form. FunSync detects this and surfaces a toast; just close the window and try again in a few seconds. Server 5xx errors are handled the same way.

## Searching

1. Open the EroScripts panel
2. Type a search query (video name works best)
3. Results show: title, creator, likes, views, tags
4. Click a result to see available script attachments

No results? The panel offers **Search with fewer words**, which drops the last word and searches again. Partial titles often match better than full filenames.

**Auto-search:** If you open the panel while a video is loaded without a funscript, the video name is auto-filled and searched.

## Downloading

1. Click a search result
2. If multiple attachments exist, pick which file to download
3. Script auto-saves next to your current video file
4. **Auto-rename**: downloaded script is renamed to match your video filename for instant auto-pairing
5. Script loads immediately if a video is playing

If a different file already exists under that name, FunSync asks before replacing it (v0.10.0), and the old file goes to the Recycle Bin (Trash on Linux) so you can get it back. A file that is already identical is left alone ("Already up to date"). Zip attachments cannot be opened yet.

A script downloaded this way remembers its EroScripts post, so its [[Tags]] can be fetched later without searching again.

## Search from a video's options (v0.9.0)

You do not have to go to the EroScripts panel to find a script. A video with no script can be fixed on the spot:

1. Open the video's options (the **⋮** on its card) → **Script** → **Find on EroScripts…** (or **Search EroScripts...** in the Associate Funscript window)
2. Search by title. It pre-fills from the video's filename
3. Results show thumbnails, likes and views
4. Pick one and **Download & associate**: it downloads and attaches to that video

**Multi axis posts are grouped.** A post carrying a stroke script plus twist, roll or vibe attachments is presented as one result ("Main + 3 axes"), and **Download all** brings the whole set down and wires each file to its axis, rather than making you fetch them one at a time. **Main only** takes just the stroke script.

**The post is remembered** against the video when you download a script this way. Since v0.10.0 its tags show in the video's [[Tags]] section once you press **Get tags from EroScripts**, and in the library's Tags filter.

## Auto-Match on Video Load

When you load a video without a funscript while you are logged in, FunSync quietly searches EroScripts in the background (after 2 seconds). If a match is found:
- Toast notification: "Script found: [Title] — Get Script"
- Click the toast to open the search panel pre-filled with the result

## Session Management

- Session validated on startup (lightweight API call)
- Expired sessions: cleared automatically, toast "EroScripts session expired"
- Log out via the auth bar in the search panel
- Transient server errors (503) don't invalidate the session

## Troubleshooting

**"Unexpected DOCTYPE" error:** The API returned HTML instead of JSON — usually means the session expired or EroScripts is temporarily down. Try logging out and back in.

**2FA not working:** The login window is a real browser tab pointed at EroScripts — whatever flow works in your normal browser should work here. If your hardware key isn't being prompted, click in the window so it has focus before tapping the key. Backup codes work too (they didn't in the older in-app form).

**No results:** Try shorter or different search terms. EroScripts search returns posts, not just topic titles.
