# Last.fm Setup Guide

Listening Stats uses Last.fm to track your plays across all your devices. Spotify's own API does not provide accurate play counts or full listening history, so Last.fm fills that gap by recording (scrobbling) every song you listen to.

This guide walks you through creating a Last.fm account, connecting it to Spotify, and then linking it to the extension.

## What You Need

1. A Last.fm account (free)
2. A Last.fm API key (free, takes 30 seconds)
3. Spotify connected to Last.fm so your plays get recorded

## Step 1: Create a Last.fm Account

1. Go to [last.fm/join](https://www.last.fm/join)
2. Fill in a username, email, and password
3. Confirm your email if prompted

If you already have a Last.fm account, skip to Step 2.

## Step 2: Connect Spotify to Last.fm

This step tells Last.fm to start recording your Spotify listens. Every song you play on Spotify (on any device) will be logged to your Last.fm profile automatically.

1. Go to [last.fm/settings/applications](https://www.last.fm/settings/applications)
2. Scroll down to the **Spotify Scrobbling** section
3. Click **Connect** next to the Spotify logo
4. You will be redirected to Spotify to authorize the connection. Log in if needed and click **Agree**
5. You should see a confirmation that Spotify is now connected

Once connected, Last.fm will start recording your plays in the background. There is nothing else you need to do on this side. It works on desktop, mobile, web, and any other Spotify client.

> **Note:** Last.fm only records plays going forward from the moment you connect. It cannot import your past Spotify history. The longer you have it connected, the more complete your stats will be.

## Step 3: Get a Last.fm API Key

The extension needs an API key to read your listening data from Last.fm. This is free and only takes a moment.

1. Go to [last.fm/api/account/create](https://www.last.fm/api/account/create)
   * Or if you already have one, find it at [last.fm/api/accounts](https://www.last.fm/api/accounts)
   * You must be logged in to your Last.fm account
2. Fill out the form:
   * **Application name**: anything you want (for example: `Listening Stats`)
   * **Application description**: anything you want (for example: `Spicetify extension`)
   * **Callback URL**: leave this blank
   * **Application homepage**: leave this blank
3. Click **Submit**
4. On the next page you will see your **API Key**. Copy it and keep it somewhere safe

You only need the **API Key**. You do not need the "Shared Secret" for this extension.

## Step 4: Connect to the Extension

1. Open Spotify with Spicetify installed
2. Navigate to the Listening Stats page
3. If this is your first time, you will see the setup screen automatically
4. Enter your **Last.fm username** and your **API key** in the fields provided
5. Click **Connect & Start**

The extension will validate your credentials and start loading your stats. If the connection is successful, you will see your listening data appear.

## Troubleshooting

### "Invalid API key" error
Double check that you copied the full API key with no extra spaces. Go back to [last.fm/api/accounts](https://www.last.fm/api/accounts) to view your existing keys.

### "User not found" error
Make sure you are entering your Last.fm username, not your email address. You can find your username at the top of your [Last.fm profile page](https://www.last.fm/user/).

### Stats are empty or showing zero plays
Last.fm only records plays from the moment you connect Spotify. If you just set it up, listen to a few songs and then refresh the stats page. It can take a minute or two for new scrobbles to appear.

### Plays from my phone are not showing up
Make sure the Spotify to Last.fm connection from Step 2 is still active. Go to [last.fm/settings/applications](https://www.last.fm/settings/applications) and check that Spotify shows as connected. The connection works across all devices tied to your Spotify account, so you only need to set it up once.

### I want to switch to a different Last.fm account
Open the settings panel in Listening Stats, disconnect your current account, and then go through the setup screen again with the new account details.

## Why Last.fm Instead of Spotify Directly?

Spotify's API has several limitations that make it unsuitable for detailed listening stats:

* **No play counts**: Spotify does not expose how many times you have played a specific track
* **Limited history**: The recently played endpoint only returns your last 50 tracks
* **No cross device tracking**: There is no unified API for tracking plays across all your devices over time

Last.fm solves all of these problems. It records every play with a timestamp, keeps a complete history, and works across every device where you use Spotify. The data is yours and you can access it anytime through your Last.fm profile as well.
