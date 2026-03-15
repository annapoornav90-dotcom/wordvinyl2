# WORD → VINYL

A Spotify-powered music discovery app. Type any word or mood and instantly hear matching songs.

## Deploy to Vercel

### 1. Push to GitHub
- Create a new repo on GitHub (e.g., `word-vinyl`)
- Push this folder to the repo

### 2. Deploy on Vercel
- Go to [vercel.com](https://vercel.com) and sign in with GitHub
- Click **"Add New → Project"**
- Import your `word-vinyl` repo
- Click **Deploy** — that's it!
- Vercel will give you a URL like: `https://word-vinyl.vercel.app`

### 3. Update Spotify Redirect URI
- Go to [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard)
- Click your app → **Settings**
- Under **Redirect URIs**, add your Vercel URL:
  ```
  https://word-vinyl.vercel.app
  ```
  (Replace with your actual Vercel URL)
- Click **Save**

### 4. Extend Spotify User Quota (for public access)
Your Spotify app starts in **Development Mode** (25 users max).
To allow unlimited public users:
- In your Spotify Developer Dashboard, click **Settings**
- Click **Request Extension** under quota
- Fill in the form (app description, screenshots)
- Spotify reviews it (usually 1–3 days)

## How It Works
- Uses Spotify Web API to search tracks by keyword
- Plays 30-second previews directly in the browser
- Smart query enrichment maps moods to better search terms
- No backend needed — runs entirely client-side

## Tech
- Vanilla HTML/CSS/JS (single file, no build step)
- Spotify Implicit Grant auth flow
- Spotify Search API
