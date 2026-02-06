# Installation

## Quick Install (Recommended)

Make sure you have [Spicetify](https://spicetify.app/) installed and working first.

Then run the command for your operating system:

**Linux / macOS:**
```bash
curl -fsSL https://raw.githubusercontent.com/Xndr2/listening-stats/main/install.sh | bash
```

**Windows (PowerShell):**
```powershell
iwr -useb 'https://raw.githubusercontent.com/Xndr2/listening-stats/main/install.ps1' | iex
```

The installer will automatically download the latest release, place it in your Spicetify CustomApps folder, and apply it.

## Manual Install

1. Download the latest release from the [Releases page](https://github.com/Xndr2/listening-stats/releases)
2. Extract the files to your Spicetify CustomApps folder:
   * **Linux/macOS:** `~/.config/spicetify/CustomApps/listening-stats`
   * **Windows:** `%APPDATA%\spicetify\CustomApps\listening-stats`
3. Enable and apply:
   ```bash
   spicetify config custom_apps listening-stats
   spicetify apply
   ```

## From Source

```bash
git clone https://github.com/Xndr2/listening-stats.git
cd listening-stats
npm install
npm run deploy
```

This will build the extension, copy the files to your Spicetify CustomApps folder, and apply it.

## Updating

Listening Stats will notify you when a new version is available. A small popup will appear in the top right corner with instructions.

To update, you can either:

* Click "Copy Install Command" in the update popup, paste it into a terminal, and restart Spotify
* Run the install command again (it handles updates automatically)

## Uninstalling

```bash
spicetify config custom_apps listening-stats-
spicetify apply
```

Then delete the `listening-stats` folder from your CustomApps directory.

## Next Steps

After installing, open Spotify and click "Listening Stats" in the sidebar. You will see a setup screen where you can choose your data source.

For the best experience, we recommend connecting a Last.fm account. See the [Last.fm Setup Guide](Last.fm-Setup-Guide) for instructions.
