# 🏏 Cricket Live Scorecard

A full-stack mobile-first cricket scoring app inspired by Cricbuzz — clean, real-time, and production-ready.

## Architecture

```
cricket-live/
├── backend/              # Node.js + Express + WebSocket
│   ├── src/
│   │   ├── server.js           # Entry point, WS broadcast
│   │   ├── migrate.js          # DB migration runner
│   │   ├── middleware/
│   │   │   └── auth.js         # JWT authentication
│   │   ├── routes/
│   │   │   ├── auth.js         # Login/register/me
│   │   │   ├── matches.js      # Match CRUD + scorecard
│   │   │   ├── scoring.js      # Ball-by-ball scoring API
│   │   │   ├── teams.js        # Team management
│   │   │   ├── players.js      # Player management
│   │   │   ├── series.js       # Series management
│   │   │   └── admin.js        # Admin dashboard API
│   │   └── services/
│   │       └── scoringEngine.js  # Core cricket logic
│   ├── migrations/
│   │   ├── 001_initial_schema.sql  # Full DB schema (16 tables)
│   │   └── 002_seed_data.sql       # Demo match: IND vs AUS
│   └── .env
│
└── frontend/             # React 18 + Zustand + React Router
    └── src/
        ├── App.js
        ├── index.css           # Full design system (CSS vars, dark/light)
        ├── store/index.js      # Zustand auth + theme store
        ├── services/api.js     # Axios API layer + WebSocket client
        ├── pages/
        │   ├── HomePage.js         # Live/Upcoming/Recent with search
        │   ├── MatchDetailPage.js  # Summary/Scorecard/Commentary/XI/Stats
        │   ├── LoginPage.js
        │   ├── SeriesPage.js
        │   └── admin/
        │       ├── AdminDashboard.js
        │       ├── AdminMatches.js
        │       ├── AdminCreateMatch.js
        │       ├── AdminTeams.js
        │       ├── AdminPlayers.js
        │       └── AdminScoring.js  # Live ball-by-ball scoring panel
        └── components/
            ├── common/
            │   ├── BottomNav.js
            │   ├── LoadingScreen.js  # Skeleton, Modal, Badge, TeamLogo, etc.
            │   └── MatchCard.js
            └── admin/
                └── AdminLayout.js
```

## Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL 14+

### 1. Database Setup

```bash
# Create database
createdb cricket_live

# Or with psql
psql -c "CREATE DATABASE cricket_live;"
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Configure environment
cp .env .env.local
# Edit .env.local with your DATABASE_URL

# Run migrations + seed data
node src/migrate.js

# Start development server
npm run dev
```

Backend runs at: http://localhost:4000

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm start
```

Frontend runs at: http://localhost:3000

### 4. Login

| Role   | Email                   | Password   |
|--------|-------------------------|------------|
| Admin  | admin@cricket.live      | Admin@123  |
| Scorer | scorer@cricket.live     | Admin@123  |

---

## Features

### Public App
- 🏠 Home screen: Live, Upcoming, Recent matches
- 📱 Mobile-first with bottom navigation
- 🌙 Dark/Light mode toggle
- 🔍 Search teams and series
- 🏏 Full match detail with 5 tabs:
  - **Summary**: Current batters/bowler, target, toss info, match info
  - **Scorecard**: Batting & bowling tables, extras, fall of wickets
  - **Commentary**: Ball-by-ball with over grouping, color-coded events
  - **Playing XI**: Both team squads with C/WK markers
  - **Stats**: Top batter, top bowler, innings summary
- 📡 Real-time WebSocket score updates
- 🔄 Auto-refresh for live matches

### Admin / Scoring Panel
- 🔐 JWT-secured admin login
- 📊 Dashboard with live match shortcuts
- 🏏 Create matches, teams, players
- ⚡ Live scoring panel:
  - Big tappable run buttons (0-6)
  - One-tap Wide/No Ball
  - Full extras modal with run selection
  - Wicket modal: 9 dismissal types, fielder selection, who got out
  - Bowler selection modal (end of over)
  - New batter selection (after wicket)
  - Undo last delivery
  - Toss setup, innings initialization
  - Live score + CRR + RRR display
  - Current over balls strip
  - Recent deliveries log

### Cricket Logic
- ✅ Wide = extra run, not legal ball, no batter credit
- ✅ No ball = 1 extra, not legal ball, bat runs credit to batter
- ✅ Bye/Leg bye = legal ball, extras only
- ✅ No dismissal by bowled/lbw/caught on no-ball
- ✅ Stumped not allowed on no-ball
- ✅ Strike rotation on odd runs
- ✅ End of over swap (striker/non-striker)
- ✅ Maiden over detection (0 runs, 6 legal balls)
- ✅ Auto CRR/RRR calculation
- ✅ Fall of wickets tracking
- ✅ Partnership tracking
- ✅ Innings end: all out / overs complete / target chased / declared
- ✅ Full event log per delivery
- ✅ Undo last ball (DB transaction reversal)

---

## API Reference

### Auth
- `POST /api/auth/login` — Login
- `POST /api/auth/register` — Register
- `GET /api/auth/me` — Current user

### Matches
- `GET /api/matches?status=live|upcoming|recent` — List matches
- `GET /api/matches/:id` — Full match details
- `GET /api/matches/:id/commentary` — Commentary
- `POST /api/matches` — Create (admin)
- `PATCH /api/matches/:id` — Update (admin)
- `POST /api/matches/:id/squads` — Set squads (admin)
- `POST /api/matches/:id/innings` — Init innings (admin)

### Scoring (Admin)
- `POST /api/scoring/delivery` — Record a ball
- `POST /api/scoring/undo` — Undo last ball
- `POST /api/scoring/set-batters` — Set current batters
- `POST /api/scoring/set-bowler` — Set current bowler
- `GET /api/scoring/:innings_id/current-over` — Current over state
- `POST /api/scoring/end-innings` — End innings

### WebSocket
Connect to `ws://localhost:4000/ws`

Subscribe: `{ "type": "subscribe", "matchId": "<id>" }`

Events:
- `score_update` — New delivery scored
- `match_update` — Match status changed
- `innings_end` — Innings completed
- `delivery_undone` — Last ball undone
- `notification` — Wicket/boundary/milestone

---

## Database Schema

16 normalized tables:
`users` · `teams` · `players` · `venues` · `series` · `matches` · `squads` · `innings` · `overs` · `deliveries` · `batter_stats` · `bowler_stats` · `partnerships` · `fall_of_wickets` · `commentary` · `notifications`

---

## Production Deployment

```bash
# Backend (Railway/Render/Heroku)
DATABASE_URL=postgresql://...
JWT_SECRET=<strong-random-secret>
NODE_ENV=production
FRONTEND_URL=https://your-frontend.com

# Frontend (Vercel/Netlify)
REACT_APP_API_URL=https://your-backend.com/api
REACT_APP_WS_URL=wss://your-backend.com/ws
```
