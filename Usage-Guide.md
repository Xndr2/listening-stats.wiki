# Usage Guide

## Opening the Dashboard

After installation, you will find "Listening Stats" in the Spotify sidebar. Click it to open the dashboard.

## First Time Setup

The first time you open the app, a setup screen will ask you to choose a data source:

* **Last.fm** gives you accurate play counts across all your devices. You will need a free Last.fm account and API key. See the [Last.fm Setup Guide](Last.fm-Setup-Guide) for step by step instructions.
* **Local Tracking** stores data on your computer using IndexedDB. No account needed, but it only tracks plays on this device.

You can change your data source later in Settings.

## Dashboard Overview

The dashboard shows all your listening stats for the selected time period.

### Overview Cards

At the top of the page you will see:

* **Time Listened** with total tracks, artists, and unique track counts
* **Artist Payout** estimate based on your play count
* **Day Streak** showing how many consecutive days you have listened
* **New Artists** discovered (or Days Listened if no new artist data is available)
* **Skip Rate** showing how often you skip songs

If you are using Last.fm, you will also see your total scrobble count.

### Period Tabs

Use the period tabs to switch between different time ranges. The available periods depend on your data source:

**Last.fm periods:** Recent, 7 Days, 1 Month, 3 Months, 6 Months, 12 Months, Overall

**Local Tracking periods:** Today, This Week, This Month, All Time

### Top Lists

Below the overview you will find your top tracks, artists, and albums for the selected period. Each item shows its play count and rank. Click on any item to open it in Spotify.

### Activity Chart

A chart showing your listening activity by hour of the day. This helps you see when you listen to music the most.

### Recently Played

A list of your most recently played tracks with timestamps.

## Settings

Open the settings panel by clicking the gear icon or the Settings button in the footer.

### Data Source

Shows which provider you are currently using. Click "Change" to switch between Last.fm and Local Tracking. If switching to Last.fm, you will need to enter your username and API key.

### Actions

* **Refresh** reloads your stats from the data source
* **Clear Cache** clears cached API responses and resets rate limit state
* **Check Updates** checks if a newer version of the extension is available
* **Reset Local Data** (Local Tracking only) deletes all locally stored listening data. This cannot be undone.

### Export Data

You can export your stats in two formats:

* **JSON** exports your current stats as a structured JSON file
* **CSV** exports your current stats as a spreadsheet compatible file

If you are using Local Tracking, you also get options to export your complete raw listening history in JSON or CSV format.

### Last.fm Account

When using the Last.fm provider, this section shows which account is connected. You can disconnect your account here, which will switch you back to Local Tracking.
