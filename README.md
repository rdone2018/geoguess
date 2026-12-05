# GeoGuess

A real-time multiplayer **GeoGuess**-style game. Players are shown a random location from **Google Street View** and must guess where in the world they are by clicking on an interactive **OpenStreetMap**. After everyone has guessed (or the timer runs out), each player's guess is plotted against the real "wanted" location, scored, and ranked. Built for fast-paced local multiplayer sessions controlled by an admin.

![Stack](https://img.shields.io/badge/stack-node%20+%20express%20+%20mysql-blue) ![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ Features

- **Multiplayer sessions** — An admin creates a session and gets a shareable code (and URL). Players join with their name using that code.
- **Two map regions** — Choose between 🌍 **World** or 🏰 **Europe**, each with its own scoring scale.
- **Configurable rounds & timer** — Admin sets between 1–10 rounds and a per-round countdown (10–120s).
- **Split-screen gameplay** — Google Street View on the left, OpenStreetMap (Leaflet) on the right.
- **Click-to-guess** — Click anywhere on the map to drop your guess; the distance to the target is computed live.
- **Timeout support** — If you don't click before the timer ends, your guess at `[0, 0]` is recorded so the round can still finish.
- **Scoring system** — Points = base points (based on distance) **+** a speed time-bonus for guessing quickly.
- **Round-result view** — Shows the wanted location, every player's marker, a connection line, and distances. Auto-advances after a set delay.
- **Live ranking** — Score overlay updates during play; final leaderboard shown between rounds.
- **Anti-bot protection** — Honeypot field + IP rate-limiting on key endpoints.
- **MySQL persistence** — Users, sessions, locations, guesses, and scores are stored in MySQL.

---

## 🗂️ Project Structure

```
.
├── server.js                 # Express API server + static file serving
├── db.js                     # MySQL data-access layer (pool, schema, queries)
├── schema.sql                # Helper script to create the `geoguess` database
├── package.json              # Dependencies and scripts
├── public/
│   └── index.html            # Single-page app: login → lobby → game
├── world_random_streets.csv  # Pre-seeded random street locations (world)
├── europe_random_streets.csv # Pre-seeded random street locations (europe)
└── README.md
```

### Database tables (`db.js`)

| Table | Purpose |
|-------|---------|
| `users` | Player/admin accounts and role |
| `sessions` | Game session (code, status, rounds, timer, region) |
| `session_players` | Which users joined which session |
| `location` | Per-round target coordinates + place name (`city`) |
| `scores` | Each player's guess: distance, time bonus, points, lat/lng |
| `world_random_streets` / `europe_random_streets` | Seed data of random streets for location selection |

---

## ⚙️ Configuration & Environment

The app reads configuration from environment variables via `dotenv`. Create a `.env` file in the project root with at least the following:

```dotenv
# Google Maps Street View JavaScript API key
GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here

# MySQL connection details
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=geoguess

# Server port (optional, defaults to 3000)
PORT=3000
```

> The frontend fetches its Google Maps API key from `/api/config`, so `GOOGLE_MAPS_API_KEY` must be set before starting the server.

---

## 🛠️ Setup & Run

### Prerequisites

- **Node.js** (v18+ recommended)
- **MySQL** running locally or reachable on your network
- A **Google Maps Platform API key** enabled for the *Street View JavaScript* API

### 1. Install dependencies

```bash
npm install
```

This installs `express`, `mysql2`, and `dotenv`.

### 2. Create the database

Run the helper schema script against MySQL:

```bash
mysql -u root -p < schema.sql
```

(Or create the `geoguess` database manually — the app also runs `initSchema()` on startup to ensure the core tables exist.)

### 3. Start the server

```bash
npm start        # production-style start
# or
npm run dev      # auto-restart on change
```

The console will print `GeoGuess running at http://localhost:PORT`.

---

## 🎮 How To Play

1. **Admin** opens the app, enters a name, picks **World** or **Europe**, and clicks **Create Game Session**.
2. The admin sees a **lobby code** and optional shareable URL — send these to players.
3. **Players** open the app, enter the same code + their name, and click **Join Session**.
4. In the lobby, the admin sets rounds/timer and clicks **Start Game**.
5. Each round shows a random **Street View**. Players click on the map to place their guess before the timer ends.
6. Results are shown for each round (wanted marker, player markers, distances), then it advances automatically.
7. After the final round, scores are tallied and ranked.

---

## 📡 API Reference

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/admin/create` | Admin creates a new session (returns `code`, `status`, `region`) |
| POST | `/api/join` | Player joins a session by code + username |
| POST | `/api/session/:code/start` | Admin starts the game with chosen rounds/timer |
| POST | `/api/session/:code/next-round` | Advance to the next round / finish the game |
| GET  | `/api/session/:code` | Fetch current session state |
| POST | `/api/session/:code/guess` | Submit a guess; returns points, distance, time bonus |
| GET  | `/api/session/:code/guesses?round=N` | All guesses for a round (used in results) |
| GET  | `/api/session/:code/location` | Real wanted location + name for the current round |
| GET  | `/api/session/:code/scores` | Cumulative scores for ranking |
| GET  | `/api/session/:code/round-status?round=N` | Pending players / whether everyone has guessed |
| GET  | `/api/config` | Public Google Maps API key |
| GET  | `/api/coords` | Get or seed a random coordinate |
| GET  | `/api/db-status` | Ping MySQL connectivity |

### Scoring formula

```js
basePoints = max(0, regionMax - distanceKm);   // regionMax = 5000 (world) / 1000 (europe)
timeBonus  = basePoints > 0 ? (timerSeconds - remainingTime) * 10 : 0;
points     = basePoints + timeBonus;
```

Distance is computed with a great-circle (**Haversine**) formula around Earth's radius of `6371 km`.

---

## 🔑 Environment Variables Summary

| Variable | Default | Purpose |
|----------|---------|---------|
| `GOOGLE_MAPS_API_KEY` | — | Street View JavaScript API key |
| `DB_HOST` | `localhost` | MySQL host |
| `DB_USER` | `root` | MySQL user |
| `DB_PASSWORD` | *(empty)* | MySQL password |
| `DB_NAME` | `geoguess` | Database name |
| `PORT` | `3000` | HTTP server port |

---

## 🚀 Deployment Notes

- The app serves static files from `public/`, so it can sit behind any web server. A typical production setup uses **Nginx** in front of Node, with HTTPS and reverse-proxy headers (the code already honors `x-forwarded-for` for rate limiting).
- For load balancing across multiple Node instances, replace the in-memory rate-limit maps (`rateLimits`, `lastRequestTime`) with a shared store such as Redis.
- Run under a process manager (PM2, systemd, etc.) to keep the service alive.

---

## 📄 License

MIT — see [`LICENSE.txt`](./LICENSE.txt).
