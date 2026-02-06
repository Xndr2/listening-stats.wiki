# Listening Stats

A real time listening statistics dashboard for Spotify, built as a Spicetify custom app.

Listening Stats gives you a detailed breakdown of your music habits directly inside the Spotify desktop client. It tracks what you listen to and shows you stats like top tracks, artists, albums, listening time, streak days, skip rate, and more.

## How It Works

The extension uses one of three data sources to build your stats:

**stats.fm (recommended)** provides accurate play counts and listening duration from your Spotify history. It only requires a free stats.fm account and your username. No API key needed.

**Last.fm** records every song you play across all your devices automatically. This gives you accurate play counts and a complete listening history. It requires a free Last.fm account and an API key.

**Local Tracking** stores your listening data on your computer using IndexedDB. It works without any accounts but only tracks plays on the device where Spicetify is installed.

When you open Listening Stats for the first time, a setup screen will ask you to pick your data source. You can change this later in Settings.

## Features

* Total listening time with track, artist, and unique counts
* Top tracks, artists, and albums with play counts
* Activity chart showing your listening patterns by hour
* Recently played tracks
* Estimated artist payout based on your play count
* Listening streak tracking (consecutive days)
* Skip rate percentage
* New artists discovered / days listened
* Total scrobble count (Last.fm)
* Data export in JSON and CSV formats
* Auto update notifications when a new version is available

## Quick Links

* [Installation](Installation)
* [stats.fm Setup Guide](stats.fm-Setup-Guide)
* [Last.fm Setup Guide](Last.fm-Setup-Guide)
* [Usage Guide](Usage-Guide)
* [Troubleshooting](Troubleshooting)

## Requirements

* [Spicetify](https://spicetify.app/) installed and working
* Spotify desktop client
* (Optional) A free [stats.fm](https://stats.fm) or [Last.fm](https://www.last.fm) account for accurate play counts
