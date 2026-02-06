# stats.fm Setup Guide

Listening Stats can use stats.fm (formerly Spotistats) as a data source. stats.fm provides accurate play counts and listening duration for every track, artist, and album in your Spotify history. All you need is a free stats.fm account with a public profile.

This guide walks you through creating a stats.fm account, making sure your profile is public, and connecting it to the extension.

## What You Need

1. A stats.fm account (free)
2. Your stats.fm username (the one in your profile URL, not your display name)
3. A public profile so the extension can read your data

## Step 1: Create a stats.fm Account

1. Go to [stats.fm](https://stats.fm)
2. Click **Sign up** and log in with your Spotify account
3. stats.fm will automatically start importing your Spotify listening history

If you already have a stats.fm account, skip to Step 2.

> **Note:** stats.fm imports your recent Spotify history when you first sign up, so you may already have data available right away. It also tracks new plays going forward.

## Step 2: Check Your Privacy Settings

The extension reads your data through the stats.fm API, which only works if your profile is set to public.

1. Go to [stats.fm/account/privacy](https://stats.fm/account/privacy)
2. Make sure **Profile visibility** is set to **Public**
3. Make sure **Streams visibility** is set to **Public** or **Everyone**

If your profile is private, the extension will not be able to load your stats and will show an error.

## Step 3: Find Your Username

Your stats.fm username is the text that appears in your profile URL, not your display name.

1. Go to your stats.fm profile page
2. Look at the URL in your browser. It will be something like `https://stats.fm/yourusername`
3. Your username is the part after `stats.fm/`. In this example it would be `yourusername`

> **Important:** Your username and your display name may be different. Always use the username from the URL bar, not the name shown on your profile page.

## Step 4: Connect to the Extension

1. Open Spotify with Spicetify installed
2. Navigate to the Listening Stats page
3. If this is your first time, you will see the setup screen automatically
4. In the **stats.fm** card, enter your username
5. Click **Connect & Start**

The extension will validate your username and start loading your stats. If the connection is successful, you will see your listening data appear.

## Available Time Periods

When using stats.fm as your data source, you can view stats for five different time periods:

* **Today** — plays from the current day
* **Last 7 Days** — the past week
* **Last 4 Weeks** — the past month
* **Last 6 Months** — the past six months
* **Lifetime** — all time since you connected stats.fm

## Troubleshooting

### "User not found" error
Make sure you are entering your stats.fm username from the URL bar, not your display name. Go to your profile page and copy the username from the URL directly.

### "Profile is private" error
Go to [stats.fm/account/privacy](https://stats.fm/account/privacy) and set both your profile and streams visibility to public.

### Stats are showing zero or very few plays
If you just created your stats.fm account, it may take some time for your Spotify history to be fully imported. Check your stats.fm profile directly to see if data is available there. If stats.fm shows data but the extension does not, try clearing the cache in the extension settings.

### Play counts seem different from what I expect
stats.fm tracks plays independently and may count them slightly differently than other services. Short plays or skips might not be counted depending on stats.fm's own thresholds.

### I want to switch to a different stats.fm account
Open the settings panel in Listening Stats, disconnect your current account, and then go through the setup screen again with the new username.

## Why stats.fm?

stats.fm is the recommended data source for Listening Stats because:

* **Accurate play counts**: stats.fm records actual play counts for every track, artist, and album
* **Listening duration**: stats.fm tracks exactly how long you have listened in milliseconds
* **No API key needed**: unlike Last.fm, you only need your username to get started
* **Automatic import**: stats.fm imports your Spotify history automatically when you sign up
* **Rich data**: includes genres, album art, and Spotify URIs for direct playback
