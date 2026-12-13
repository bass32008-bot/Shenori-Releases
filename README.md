# Shenori for Cloudstream

Use the current Cloudstream Android prerelease on your phone, Android TV or Google TV.
This is an experimental beta. Live catalog access, sponsor interaction, playback and
TV controls have not been verified.

1. Open **Settings → Extensions → Add repository**.
2. Paste the following URL and save.

   https://github.com/bass32008-bot/Shenori-Releases/releases/latest/download/repo.json

3. Open the Shenori repository, install **Shenori**, and select it as a provider.

Shenori prefers plain Dailymotion when available. Fixed Dailymotion resolutions appear only if the plain stream is missing. After updating, close the player and reopen the episode to request fresh links.

If playback fails with 2004, look for a Dailymotion HTTP status message. In Extensions, open the Shenori settings gear, select **Show all sources**, then close and reopen the episode. Cloudstream may prioritize a fixed resolution in this mode. Select **Prefer plain Dailymotion** to restore the default. Sign-in is under **Account**.

Refresh extensions to check for updates. For manual installation, download
[Shenori.cs3](https://github.com/bass32008-bot/Shenori-Releases/releases/latest/download/Shenori.cs3)
if your Cloudstream version supports local plugins.

Only access content you have permission to view. Complete any required sponsor or
account steps on the site. Never paste credentials or session cookies into repository URLs.

## Reloading an episode

Cloudstream can start a background request as soon as you choose Reload links.
Version 4 replaces an unfinished request when the same episode is opened again.
Complete any sponsor step and select Continue within 60 seconds. If the window
times out, open the episode again. Reloading cannot guarantee that the video
server will accept a stream or clear a cached link held by the player.

## Browsing on TV

Select Shenori on Home and open **2D Anime & Similar**. The row uses site categories
when available and includes likely matches by title, such as cultivation, sect and
system stories. Some results may use other animation styles. **Latest Releases**
loads extra results up front when available. Select **View All** to continue.

## Similar shows

Open an anime and look for Cloudstream’s recommendations button on your phone or
the recommendations list on TV. Select a poster to open that title. Shenori uses
related titles from the site and matches themes in the catalog. Cloudstream hides
the section when no matches are available.

## VIP keyboard on Android

Open Extensions → Shenori settings → Account and use the site's login form.
Tap the email or password field. If the on-screen keyboard stays hidden, tap
**Keyboard** at the bottom of the account window after selecting the field.
The button requests Android's keyboard. It does not read or submit credentials.

## Signed-in playback

If direct extraction returns no links, v8 opens the episode in the site window.
Start the player, complete any site prompts and select Continue. If needed, choose
a different server before trying Continue again. Browser-only video may still
be incompatible with Cloudstream. The window closes after 60 seconds.

On Android phones look for the list icon beside Search on a title's details
page. On TV scroll to the recommendations list. Cloudstream hides these controls
if no related titles were found. The 2D Anime & Similar home row is separate.
