# Personal Portfolio

A Matrix-themed interactive portfolio website featuring a breakout-style game, built with React, TypeScript, and Anime.js.

## Features

- 🎮 **Interactive Game**: Breakout-style game on the home page with a custom physics engine, collision detection, lives, pause menu, and Web Audio sound effects
- 🏆 **Scoring**: Points with floating score popups, a play timer that pauses with the game, a best score saved in `localStorage`, and a global top-10 leaderboard (a Worker at `/api/scores` backed by a SQLite Durable Object)
- 🎨 **Matrix Theme**: Retro green-on-black aesthetic with Matrix rain, HUD frame, CRT backdrop (glow, scanlines, scan beam, vignette), and decrypting text effects
- 🔀 **Page Transitions**: Route changes animate with the View Transitions API
- 👤 **About Page**: Terminal-style hero, experience log, and GitHub stats (counters and language breakdown)
- 🗂️ **Projects Page**: Project cards driven by a simple data file
- ⚡ **Smooth Animations**: Powered by Anime.js, with support for `prefers-reduced-motion`
- 📱 **Responsive & Touch-Friendly**: Tailwind CSS layout with touch controls for the game
- 🔎 **SEO**: Per-route meta tags, structured data, `sitemap.xml`, and `robots.txt` generated at build time
- ☁️ **Cloudflare Ready**: Built and deployed with the Cloudflare Vite plugin and Wrangler

## Tech Stack

- **Framework**: React 19 with TypeScript
- **Build Tool**: Vite 8
- **Styling**: Tailwind CSS 4
- **Animations**: Anime.js 4
- **Routing**: React Router 7
- **Backend**: Cloudflare Worker + SQLite-backed Durable Object (leaderboard)
- **Testing**: Vitest with the Cloudflare Workers pool
- **Deployment**: Cloudflare (via Wrangler)
- **Icons**: Radix UI Icons

## Getting Started

### Prerequisites

- Node.js (v20 or higher recommended)
- npm

### Installation

```bash
npm install
cp .dev.vars.example .dev.vars
```

`.dev.vars` holds `SESSION_SECRET`, which the Worker uses to sign game-session tokens. Any long random string works locally. Without it the leaderboard API answers `503`.

### Development

```bash
npm run dev
```

Visit `http://localhost:5173` to view the application. The dev server is exposed on your network and prints a QR code so you can open it on a phone.

### Scripts

| Command              | Description                                          |
| -------------------- | ---------------------------------------------------- |
| `npm run dev`        | Start the Vite dev server                            |
| `npm run build`      | Type-check and build for production                  |
| `npm run lint`       | Run ESLint                                           |
| `npm run typecheck`  | Type-check all projects (`tsc -b`)                   |
| `npm test`           | Run the Vitest suite once                            |
| `npm run test:watch` | Run Vitest in watch mode                             |
| `npm run preview`    | Build, then serve the production build with Wrangler |
| `npm run deploy`     | Build, then deploy to Cloudflare                     |
| `npm run cf-typegen` | Regenerate Worker types from `wrangler.jsonc`        |

### Testing & Git Hooks

Tests run with Vitest. Worker tests (`worker/*.test.ts`) run inside the Workers runtime via `@cloudflare/vitest-plugin`, with a test `SESSION_SECRET` set in the Vitest config.

Husky runs `lint-staged` on commit: ESLint on the staged files, then the project-wide typecheck and tests whenever a JS/TS file is staged.

### Updating GitHub Stats

The About page reads a snapshot from `src/pages/About/github-stats.json`. [`.github/workflows/github-stats.yml`](.github/workflows/github-stats.yml) refreshes it every Monday at 06:00 UTC, or on demand from the Actions tab. It commits only when the numbers change (ignoring `fetchedAt`) and then dispatches CI so the new stats get deployed.

To refresh it by hand:

```bash
node scripts/github-stats.mjs

# Also sum lines added across repos (slow; set a token to avoid the 60 req/hr limit)
GITHUB_TOKEN=<token> node scripts/github-stats.mjs --lines
```

### CI & Deployment

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs lint, build (with typecheck) and tests on every pull request and push to `main`.

Deploying to Cloudflare on `main` is opt-in. To enable it, in the repo's GitHub settings:

1. Add the secrets `CLOUDFLARE_API_TOKEN` (with the "Edit Cloudflare Workers" template) and `CLOUDFLARE_ACCOUNT_ID`.
2. Add the repository variable `DEPLOY_ENABLED=true`.

`SESSION_SECRET` is a Worker secret, not a CI secret. Set it once with `npx wrangler secret put SESSION_SECRET`.

## Leaderboard API

The Worker in [`worker/index.ts`](worker/index.ts) serves `/api/sessions` (issues tokens) and `/api/scores` (reads and submits scores). A single `Leaderboard` Durable Object stores the board in SQLite.

- When the ball first goes into play, the client fetches a signed session token from `/api/sessions` (HMAC-SHA256 over the issue time and a nonce)
- On submit, the Worker checks the token and makes sure the claimed play time fits in the time since the token was issued. Each token can be used only once
- Submissions are validated with the same rules on client and server ([`shared/leaderboard.ts`](shared/leaderboard.ts)): name length and characters, a profanity filter, a maximum score, and a minimum time per point
- Each client can submit once every 10 seconds

> `MAX_SCORE` in `shared/leaderboard.ts` is based on the letters in the welcome text. Update it if you change `WELCOME_TEXT` in `src/pages/Home/constants.ts`.

## Project Structure

```
src/
├── components/
│   ├── common/     # Shared app pieces (navigation, game overlay, HUD, backdrop, Matrix rain, splash)
│   ├── layout/     # Page layout
│   └── ui/         # Small UI primitives (Button, Kbd, DecryptText, RotatingText, ...)
├── context/        # Game state (score, best score, lives, timer, sound)
├── data/           # Profile info shared by Home and About
├── hooks/          # Shared hooks (page meta, reveal, rotating text, sound, focus trap)
├── pages/          # Home (game), About, Projects, NotFound, route error page
├── routes/         # Router configuration and route paths
├── lib/            # Utilities and the leaderboard client
└── seo.ts          # Site and per-page SEO metadata
worker/             # Cloudflare Worker: /api/scores, Leaderboard Durable Object, session tokens
shared/             # Leaderboard types and validation used by both client and Worker
scripts/            # Maintenance scripts (GitHub stats snapshot)
seo-plugin.ts       # Vite plugin that injects SEO tags and emits sitemap/robots
```

## Game Controls

| Action           | Keyboard            | Touch                      |
| ---------------- | ------------------- | -------------------------- |
| Launch the ball  | `Space` or drag it  | Tap or flick the ball      |
| Move the paddle  | `←` / `→`           | Drag anywhere              |
| Pause / resume   | `Space` or `Esc`    | Pause button in the HUD    |

**Objective**: Break every character in the welcome text before you run out of lives (you start with 3).

**Scoring**:

| Event                                   | Points |
| --------------------------------------- | ------ |
| Ball hits a character                   | +10    |
| Catch a falling character on the paddle | +5     |

Your best score is kept between visits, and you can post a score to the global top-10 leaderboard.

**HUD & Menus**:

- While playing, the HUD shows your lives, score, and a play timer, plus buttons to mute sound and pause
- The timer only runs while the ball is in play, so pausing stops the clock
- The pause menu lets you resume, restart, or jump to the Projects page
- Winning or losing shows your score, lives, and best score (flagged when you set a new best), with options to play again or explore my work

## License

MIT
