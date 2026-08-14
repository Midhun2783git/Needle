# Needle — search here, listen on YouTube

A single-file website: a Spotify-style landing page with a search bar. It
searches using the **official YouTube Data API v3** (metadata only — titles,
channels, thumbnails) and every result opens directly on **youtube.com** in
a new tab. Nothing is embedded, downloaded, or extracted — this site never
touches audio/video streams, only YouTube's own public search metadata.

## Setup (2 minutes)

1. Go to [Google Cloud Console](https://console.cloud.google.com/), create
   a project (or use an existing one).
2. Enable **YouTube Data API v3** under "APIs & Services."
3. Create an API key under "Credentials."
4. Open `index.html`, find this near the bottom:
   ```js
   const YOUTUBE_API_KEY = 'YOUR_YOUTUBE_DATA_API_KEY';
   ```
   and paste your key in.
5. Open `index.html` in a browser, or host it anywhere static (GitHub
   Pages, Netlify, Vercel, S3 — it's a single file, no build step, no
   server required).

## Before making it public

Restrict the API key in Google Cloud Console to your domain (**HTTP
referrers** restriction) so nobody else can spend your free daily quota.
The default free quota is 10,000 units/day; each search costs 100 units,
so roughly 100 searches/day before you'd need to request a quota increase
or add caching.

## How it works

- Search box → calls `youtube.com/v3/search` → renders result cards with
  thumbnail, title, channel.
- Click a card → `window.open('https://www.youtube.com/watch?v=<id>')` —
  playback, controls, and background-audio behavior are entirely
  YouTube's from that point on (governed by whether the visitor has
  YouTube Premium, etc.) — this site has no further involvement.

## Customizing

Everything is in one file (`index.html`) — styles, markup, and script.
The design tokens (colors, fonts) are declared as CSS custom properties
at the top of the `<style>` block if you want to reskin it.
