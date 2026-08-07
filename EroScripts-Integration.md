# EroScripts Integration

Search and download funscripts from the EroScripts community directly within FunSync.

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

The EroScripts button turns **green** when logged in.

> **Cloudflare "high load" page** — if EroScripts is under heavy load you'll see a "Server is currently experiencing high load" page instead of the login form. FunSync detects this and surfaces a toast; just close the window and try again in a few seconds. Server 5xx errors are handled the same way.

## Searching

1. Open the EroScripts panel
2. Type a search query (video name works best)
3. Results show: title, creator, likes, views, tags
4. Click a result to see available script attachments

**Auto-search:** If you open the panel while a video is loaded without a funscript, the video name is auto-filled and searched.

## Downloading

1. Click a search result
2. If multiple attachments exist, pick which file to download
3. Script auto-saves next to your current video file
4. **Auto-rename**: downloaded script is renamed to match your video filename for instant auto-pairing
5. Script loads immediately if a video is playing

## Search from the Associate Funscript window (v0.9.0)

You do not have to go to the EroScripts panel to find a script. The **Associate Funscript** window has its own search box, so a video with no script can be fixed on the spot:

1. Kebab menu on the video, **Scripts & subtitles ▸ Associate Funscript**
2. Search by title. It pre-fills from the video's filename
3. Results show thumbnails, likes and views
4. Pick one and it downloads and attaches to that video

**Multi axis posts are grouped.** A post carrying a stroke script plus twist, roll or vibe attachments is presented as one result, and downloading it brings the whole set down and wires each file to its axis, rather than making you fetch them one at a time.

**Post tags are saved** against the video when you download a script this way. They are recorded now and not yet shown anywhere, so they are there for later filtering.

## Auto-Match on Video Load

When you load a video without a funscript, FunSync silently searches EroScripts in the background (after 2 seconds). If a match is found:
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
