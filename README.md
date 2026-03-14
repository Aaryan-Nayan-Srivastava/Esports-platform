# NEXUS GG — Esports Platform

A fully self-contained esports platform frontend built in a single HTML file. No frameworks, no build tools, no dependencies beyond a Google Fonts import. Open it in any browser and it runs.

---

## Quick Start

```bash
# Just open the file
open nexusgg_esports_platform.html

# Or serve it locally
npx serve .
python -m http.server 8080
```

No installation required.

---

## Features

### 1. Player Registration
- Fill in your IGN, real name, and country
- Select your game from 9 titles (Valorant, CS2, BGMI, Dota 2, League, Apex, R6 Siege, Overwatch 2, Free Fire)
- Pick your role(s) — Duelist, IGL, AWPer, Support, Jungler, and more
- Enter stats: rank, K/D ratio, win rate, headshot %, hours played, and availability status
- Live profile preview card updates as you type

### 2. Find a Team
- Browse teams actively recruiting players
- Filter by game, region, rank requirement, and team type (Semi-Pro / Amateur / Casual)
- Each team card shows: roles needed, member count, rank gate, region, and recruitment status
- Search bar for quick lookup by team name, game, or role

### 3. Find Players
- Discover players who are Looking for Team (LFT) or open to trials
- Filter by game, role, availability, and minimum rank
- Each player card shows: IGN, game, country, rank, K/D, win rate, HS%, and LFT status
- Invite players directly from the card

### 4. Community
- Select your game from the sidebar (7 games supported)
- Live player count displayed per game
- Feed tabs: Feed, LFT Posts, Clips, Scrims
- Post composer for sharing clips, questions, or LFT threads
- Posts tagged with flairs: LFT, Discussion, Clip
- Community updates dynamically when switching games

### 5. Tournaments
Tiered tournament listings with live status badges:

| Tier | Scope | Examples |
|------|-------|---------|
| S | Global Championships | Valorant Champions, The International, IEM Cologne, LoL Worlds |
| A | National & Regional | BGMI India Series, VCT Challengers India, LCK, CBLOL, KeSPA Cup |
| B | Open Qualifiers | ESL India Premier, Skyesports Championship, Nodwin Gaming |

- Region filter for A-Tier: India, South Korea, China, Brazil, Europe, NA, Japan
- Status badges: LIVE NOW, REGISTRATION OPEN, UPCOMING
- Each card shows prize pool, team count, dates, and venue

---

## File Structure

```
nexusgg_esports_platform.html   # Entire app — HTML + CSS + JS in one file
README.md                       # This file
```

---

## Tech Stack

| Layer | Choice |
|-------|--------|
| Markup | Vanilla HTML5 |
| Styling | Vanilla CSS (CSS variables, grid, flexbox) |
| Logic | Vanilla JavaScript (no frameworks) |
| Fonts | Rajdhani (headings) + Barlow (body) via Google Fonts |
| Icons | Emoji (no icon library needed) |

No React, no Vue, no Tailwind, no npm. Zero build step.

---

## Design System

All colors are defined as CSS variables at `:root` for easy theming:

```css
--neon:    #00E5FF   /* Primary accent — cyan */
--neon2:   #FF3D6B   /* Secondary accent — red/pink */
--gold:    #FFD700   /* Rank and prize highlights */
--bg0:     #070B10   /* Deepest background */
--bg1:     #0D1219   /* Nav and cards */
--bg2:     #111820   /* Surface */
--bg3:     #1A2230   /* Elevated elements */
--text1:   #E8F0F8   /* Primary text */
--text2:   #7A8FA6   /* Secondary text */
--text3:   #4A5F78   /* Muted / placeholder */
```

Fonts:
- **Rajdhani** — all headings, labels, badges, nav tabs
- **Barlow** — body text, form inputs, post content

---

## Customisation

### Add a new game
In the `<div id="game-chips">` block (Register page), add:
```html
<div class="chip" onclick="selectGame(this,'YourGame')">YOUR GAME</div>
```

### Add a player card
In the `PLAYERS` array in the `<script>` block:
```js
{ ign:'YourIGN', game:'VALORANT', role:'IGL', rank:'Immortal 2',
  kd:'1.6', wr:'55', hs:'29', hrs:'1800', status:'LFT', country:'India' }
```

### Add a tournament
In `S_TOURNAMENTS`, `A_TOURNAMENTS`, or `B_TOURNAMENTS`:
```js
{ name:'Tournament Name', game:'🎯', org:'Organiser', prize:'$50,000',
  teams:'16', date:'Aug 1–5, 2025', loc:'City, Country',
  status:'reg', statusTxt:'REGISTRATION OPEN', region:'INDIA' }
```
`status` values: `'live'` | `'reg'` | `'upcoming'`

### Change the color theme
Edit the CSS variables in `:root` — the entire UI will update.

---

## Connecting a Backend

The frontend is ready to wire up to any API. Key integration points:

- **Register form** → `POST /api/players` with IGN, game, roles, stats
- **Find Team / Find Players** → `GET /api/teams` and `GET /api/players` with filter query params
- **Community posts** → `GET /api/posts?game=VALORANT` and `POST /api/posts`
- **Tournaments** → `GET /api/tournaments?tier=S&region=INDIA`

Replace the static `TEAMS`, `PLAYERS`, `POSTS`, `S_TOURNAMENTS`, `A_TOURNAMENTS`, `B_TOURNAMENTS` arrays with `fetch()` calls to your endpoints.

---

## Browser Support

Works in all modern browsers. No polyfills required.

| Browser | Support |
|---------|---------|
| Chrome 90+ | ✅ |
| Firefox 88+ | ✅ |
| Safari 14+ | ✅ |
| Edge 90+ | ✅ |

---

## License

MIT — use it, fork it, build on it.
