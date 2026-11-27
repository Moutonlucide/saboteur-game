# SABOTEUR - Landing Page & Game

A modern landing page with an interactive multiplayer sabotage game, deployed on Cloudflare Pages with D1 database.

## Features

- **Landing Page**: Modern, responsive design with Tailwind CSS
- **Interactive Game**: Multiplayer sabotage game with real-time mechanics
- **Leaderboard**: Global rankings stored in Cloudflare D1
- **Auto-deployment**: Connected to GitHub for continuous deployment

## Tech Stack

- Cloudflare Pages (hosting)
- Cloudflare D1 (SQLite database)
- Cloudflare Workers (API functions)
- Tailwind CSS (styling)
- Vanilla JavaScript (game logic)

## Deployment

1. Push to GitHub
2. Connect repo to Cloudflare Pages
3. Configure D1 database binding
4. Deploy

## Local Development

```bash
npm install
npx wrangler pages dev .
```

## Project Structure

```
├── index.html              # Landing page + game
├── wrangler.toml           # Cloudflare configuration
├── package.json
├── migrations/
│   └── 0001_initial_schema.sql
└── functions/
    └── api/
        ├── game/create.js  # Game creation endpoint
        └── leaderboard.js  # Leaderboard CRUD
```
