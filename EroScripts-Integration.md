# EroScripts Integration

Search and download funscripts from the EroScripts community directly within FunSync.

## Accessing

Click the **EroScripts** button in the nav bar (between Library/Playlists/Categories and Devices).

## Login

1. Click the EroScripts button to open the panel
2. Click **Log In**
3. Enter your EroScripts username and password
4. If 2FA is enabled, a TOTP code input appears — enter your authenticator code
5. Session persists across app restarts (stored securely via safeStorage)

The EroScripts button turns **green** when logged in.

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

**2FA not working:** Enter the current TOTP code from your authenticator app. Codes expire every 30 seconds.

**No results:** Try shorter or different search terms. EroScripts search returns posts, not just topic titles.
