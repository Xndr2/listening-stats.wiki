# Troubleshooting

## General Issues

### Stats are not loading

* Open the settings panel and click **Refresh**
* If that does not help, click **Clear Cache** and then refresh again
* Check the browser DevTools console (Ctrl+Shift+I in Spotify) for error messages

### The extension is not showing up in the sidebar

* Make sure Spicetify is installed and applied: run `spicetify apply` in a terminal
* Verify the extension files exist in your CustomApps folder:
  * **Linux/macOS:** `~/.config/spicetify/CustomApps/listening-stats/`
  * **Windows:** `%APPDATA%\spicetify\CustomApps\listening-stats\`
* The folder should contain at least `index.js`, `listening-stats.js`, and `manifest.json`

### "Spicetify is not defined" error

This means the extension loaded before Spicetify finished initializing. This usually resolves itself on the next restart. If it keeps happening, try running `spicetify apply` again.

## Last.fm Issues

### "Invalid API key" error

* Make sure you copied the full API key with no extra spaces at the start or end
* Go to [last.fm/api/accounts](https://www.last.fm/api/accounts) to see your existing API keys and verify the one you are using

### "User not found" error

* Make sure you are entering your Last.fm username, not your email address
* Your username is visible at the top of your [Last.fm profile page](https://www.last.fm/user/)

### Stats are empty or showing zero plays

* Last.fm only records plays going forward from the moment you connect Spotify. If you just set it up, listen to a few songs and check back
* New scrobbles can take a minute or two to appear
* Verify that Spotify is connected to Last.fm at [last.fm/settings/applications](https://www.last.fm/settings/applications)

### Plays from my phone are not showing up

* The Spotify to Last.fm connection tracks all devices tied to your Spotify account, but make sure the connection is still active
* Go to [last.fm/settings/applications](https://www.last.fm/settings/applications) and check that Spotify shows as connected
* If it was disconnected, reconnect it and future plays will be recorded again

## Local Tracking Issues

### Stats reset after restarting Spotify

* Local Tracking uses IndexedDB which persists across sessions. If data is disappearing, check if your browser or system is clearing site data automatically
* Some privacy tools or cleaning software can wipe IndexedDB storage

### Stats seem inaccurate

* Local Tracking only counts plays on the device where Spicetify is running
* Plays from your phone, web player, or other devices will not appear
* If you want cross device tracking, switch to the Last.fm provider

## Performance Issues

### Rate limit errors (429)

* These are normal during heavy usage. The extension backs off automatically when rate limited
* You can click **Clear Cache** in settings to reset the rate limit state
* The Spicetify client shares rate limits with the Spotify desktop app, so high usage of both at the same time can trigger limits

### The dashboard loads slowly

* The first load after opening Spotify may take a few seconds while data is fetched
* Subsequent loads use cached data and should be faster
* Click **Clear Cache** if the cache seems stale or you want fresh data

## Still Having Problems?

If none of the above helps, [open an issue](https://github.com/Xndr2/listening-stats/issues) on GitHub with:

* A description of what is happening
* Your operating system
* Which data source you are using (Last.fm or Local)
* Any error messages from the DevTools console
