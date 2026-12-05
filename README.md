# Boss Pattern — Pattern Breaker

A 2D HTML5 Canvas action game for challenge G0317.

## Play online
https://viruthikasri.github.io/Boss-Pattern/

## Objective
Learn the Sentinel's repeating attack sequence, dodge each telegraphed move, and press Space while its core is exposed to counter.

## Levels
- Level 1 — First Contact: learn horizontal sweep, ring pulse, and tracking bolt attacks. Counters are unlimited.
- Level 2 — The Switchboard: activate both relays with E and manage a limited supply of three counters.

## Controls
- WASD or arrow keys: move
- Space: counter during the exposed window
- E: activate a nearby relay in Level 2
- Restart Run: restart the game

## Run locally
Serve this folder with VS Code Live Server or another static HTTP server. JavaScript modules need HTTP hosting, not a file:// URL.

## Deployment
GitHub Actions publishes the repository root to GitHub Pages on every push to main. Enable Pages with GitHub Actions as the deployment source in repository Settings if it is not already selected.

## Technology
HTML5 Canvas, CSS, and vanilla JavaScript ES modules. No external libraries or build step.