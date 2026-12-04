# E-Team slot machine

A real-estate-themed slot machine built to draw agents to a recruiting booth at a convention (Nov 2025; brief in
`prompt.md`). An iPad registers the player, a TV shows the reels, results and leaderboard, and a physical button on a
Raspberry Pi triggers the spin. The reels are lead sources (Zillow, Realtor, Homes.com, Google, Smart Sign); a Banana
triggers a bonus wheel.

**Status: dormant.** Last commit 2025-11-15. The default branch is **`winstons-branch`**, not `main`; `main` is far behind.

## Stack & commands
- **Backend**: Rails 7.2 in API mode, Ruby 3.4.1, SQLite. Models `Player`, `Spin`, `GameState`; `ReelValueGenerator`;
  controllers in `app/controllers/api/` (players, game_states, spins incl. `apply_bonus`, leaderboard).
  `GameChannel` (ActionCable) broadcasts game state. rack-cors is open to all origins.
  - Run with `bin/rails server`. Test with **RSpec**: `bundle exec rspec` (factory_bot, faker, shoulda-matchers).
- **Frontend** (`frontend/`): React 19, Vite, TypeScript, Tailwind 4, Zustand, TanStack Query. Sub-apps are
  `src/apps/player-ipad`, `display-tv` (`?display=tv`) and `qa-debug`.
  - `cd frontend && npm run dev` (port 5173), `npm run lint`, `npm run build`. Env: `VITE_API_URL`, `VITE_WS_URL`.
- **Button**: `scripts/gpio_daemon_gpiod.py` on the Pi calls the API when the button is pressed. Setup in
  `docs/RASPBERRY_PI_SETUP.md`; `BUTTON_TROUBLESHOOTING.md` matches the current code.

## Hosting
- Meant to run on the LAN (Mac or Pi backend, Pi kiosk for the TV), not in the cloud. A Heroku app `eteam-slots`
  exists with 0 dynos, and no git remote points at it.

## Known issues (not fixed yet)
- CI runs `bin/brakeman` and `bin/rubocop`, but neither gem is in the Gemfile, so CI fails. The Dockerfile runs
  `bin/thrust`, which isn't installed either.
- `scripts/gpio_daemon_gpiod.py` hard-codes the dev Mac's LAN IP for the backend. Update it for the venue.
- README says React 18 and that the button "isn't implemented yet"; both are wrong. `docs/DEPLOYMENT.md` describes a
  Heroku app `slot-machine-api` that doesn't exist. `docs/plans/` and `TESTING_RESULTS.md` are historical.
