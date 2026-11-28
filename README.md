# Watchlog

A simple, mobile-friendly web app for keeping track of the movies and series you have watched, with a star rating and a short review for each one.

**Live demo:** https://sumaiyanila.github.io/watchlog/

screenshot 
[Watchlog screenshot](screenshot.png)


## Features

- **Log movies and series** with a title, date watched, 1 to 5 star rating and a short review (up to 280 characters)
- **Series tracking:** mark a series as finished or still watching, and note your progress (for example "Season 2, episode 5")
- **Stats at a glance:** total logged, movies, series and average rating
- **Search, filter and sort:** search titles and reviews, filter by movies or series, sort by newest, oldest, highest rated or A to Z
- **Edit and delete** any entry
- **CSV import:** bring in an existing list from a spreadsheet
- **Backup and restore:** copy your whole log as text and paste it back later or on another device
- **Works like an app on iPhone:** add it to the Home Screen from Safari for a full-screen experience with its own icon
- **Responsive design** with automatic light and dark mode

## Tech

- HTML, CSS and vanilla JavaScript, all in a single `index.html` file
- No frameworks, no build step and no backend
- Data saved in the browser with `localStorage`
- Hosted on GitHub Pages

## Privacy

Your list is stored **only in your own browser**. It is not uploaded anywhere, and nobody else can see it. Each person who opens the app gets their own separate, empty log.

Because of this, data does not sync between devices. Use **Backup / restore** to move your log from one device to another. Clearing your browser data will erase the log, so keep a backup.

## Importing a CSV

Click **Import CSV**, choose a file or paste the text, then click **Import**. The first row must be headers. These columns are recognised:

| Column | Required | Notes |
| --- | --- | --- |
| Title | Yes | Also accepts Name, Movie, Film, Show |
| Type | No | Anything containing "series", "tv" or "show" is treated as a series, otherwise a movie |
| Date | No | `2025-12-25` or `25/12/2025` (day first). Defaults to today if missing |
| Rating | No | Out of 5, 10 or 100. Converted to 5 stars automatically |
| Review | No | Also accepts Comment, Notes. Trimmed to 280 characters |
| Status | No | "Watching" marks a series as still watching |
| Progress | No | Series only, for example "Season 2" |

Existing entries are kept, and duplicates (same title, type and date) are skipped. If your file has no Type column, you can choose whether to treat everything as movies or series.

Example:

```csv
Title,Type,Date,Rating,Review
Inception,Movie,2025-03-14,9,Great ending
Breaking Bad,Series,2025-06-01,10,Best series ever
```

## Run locally

1. Download or clone this repository
2. Open `index.html` in a browser

That is all. There is nothing to install.

## Install on iPhone

1. Open the live link in **Safari**
2. Tap **Share**, then **Add to Home Screen**
3. Open it from the Home Screen icon

## How it works

- Each entry is a JavaScript object (`id`, `title`, `type`, `date`, `rating`, `review`, `status`, `progress`), and the log is an array of these objects
- Every change updates the array, saves it to `localStorage` and re-renders the list
- User text is escaped before it is shown on the page
- The CSV importer parses quoted fields, detects the delimiter, matches header names, converts rating scales and date formats, and skips duplicates

## Possible improvements

- Search for titles and add posters using the TMDB API
- User accounts and cloud sync (for example with Firebase or Supabase)
- Charts of ratings and watching habits over time
- A "want to watch" list
- Multiple profiles
