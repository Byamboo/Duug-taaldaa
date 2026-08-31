# Дуугталдаа (Duugtaaldaa)

A Heardle-style game for Mongolian listeners: guess the song from a growing
audio clip — 0.1s, 1s, 5s, 10s, 15s, 20s.

```
duugtaaldaa/
├── frontend/     static site — index.html, style.css, app.js, config.js
└── backend/      Node/Express server — signs tokens, proxies catalog search
```

## Two things worth knowing before you build further

**1. Spotify can no longer give you audio previews.**
Since November 27, 2024, Spotify's Web API stopped returning `preview_url`
for apps created after that date (and it's returning `null` for most tracks
even on older apps). This isn't a bug — Spotify deprecated it. So Spotify's
API is only useful here for *metadata* (track names, artists, search), not
for the actual audio snippet the game needs. Apple Music's Catalog API still
returns a 30-second `previews[].url` per song, which is why this project is
built around Apple Music for playback, with Spotify wired in as an optional
metadata source (`/api/spotify-token` in the backend).

**2. The Spotify/Apple developer dashboards are not website hosts.**
"Uploading to Spotify Developers" registers an *app* and gets you a client
ID/secret so your code is allowed to call the Spotify API — it doesn't put
your website on the internet. You'll register your app there, then deploy
the actual website separately (Vercel, Netlify, Render, etc. — see below).

## 1. Get your API credentials

**Apple Music (for the audio):**
1. Join the Apple Developer Program ($99/year) at developer.apple.com.
2. In Certificates, Identifiers & Profiles → Keys, create a key with
   **MusicKit** enabled. Download the `.p8` private key file (you only get
   this once) and note the Key ID and your Team ID.
3. Put the `.p8` file in `backend/`, and fill in `APPLE_TEAM_ID`,
   `APPLE_KEY_ID`, `APPLE_PRIVATE_KEY_PATH` in `.env`.
4. Build an Apple Music playlist of the Mongolian songs you want in the
   game (public or unlisted), copy its playlist ID (`pl.u-...`) into
   `APPLE_PLAYLIST_ID`.

**Spotify (optional, metadata only):**
1. Go to developer.spotify.com/dashboard → Create app.
2. Fill in an app name/description and a redirect URI (use your deployed
   frontend URL, or `http://localhost:5173` while developing).
3. Copy the Client ID and Client Secret into `backend/.env`.
4. This is what "uploading to Spotify developers" actually means in
   practice — registering the app, not hosting anything.

## 2. Run it locally

```bash
cd backend
cp .env.example .env   # fill in the values above
npm install
npm run dev             # http://localhost:8787
```

In another terminal:

```bash
cd frontend
# edit config.js: set API_BASE = "http://localhost:8787"
npx serve .              # or any static file server
```

Until `API_BASE` is set, the frontend runs in demo mode against the
placeholder songs in `config.js` so you can see the game work end to end
before wiring up real credentials.

## 3. Deploy

- **Backend** → Render, Railway, Fly.io, or a small VPS. Anything that can
  run a persistent Node process and hold your `.p8` key as a secret file.
  Set the same environment variables from `.env` in your host's dashboard.
- **Frontend** → Vercel, Netlify, GitHub Pages, or Cloudflare Pages. It's
  fully static — just point `config.js`'s `API_BASE` at your deployed
  backend URL and push.

## Extending the song pool

Right now `/api/song-of-day` reads from a single curated Apple Music
playlist, and `/api/search` queries the live Apple Music catalog for
autocomplete — so guesses aren't limited to the playlist, only the
"song of the day" is. Swap in a database of song IDs if you want daily
picks to come from a specific licensed Mongolian catalog rather than
whatever Apple's `mn` storefront returns.

## Legal note

Both Apple's and Spotify's developer terms require attribution and forbid
using preview clips as a substitute for licensed full-track streaming.
Keep clips short (this game already does, by design), credit "Apple Music"
near the player, and link back to the full track (the result card's
"Бүтэн дуугаар сонсох" button does this) rather than trying to serve full
audio yourself.
