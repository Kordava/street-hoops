# Street Hoops

Street Hoops is a 3D browser basketball game. Players can practice their shot timing without an account or start a local match against the CPU. In a training session, hold **Space** to charge the shot meter and release it to send the ball toward the rim.

[Run and verify the demo](#run-and-verify-the-demo)

![Jalen Drift takes a practice shot on the Neon Tokyo rooftop court](docs/images/training-court.png)

## Run and verify the demo

Tested with Node.js **22.24.0**, npm **10.8.2**, and Google Chrome **159.0.8154.58** on Linux. Start in the repository root and use the Node version in [`app/.nvmrc`](app/.nvmrc).

```sh
cd app
npm ci
npm run build:web
HOST=127.0.0.1 PORT=8080 DB_PATH=:memory: STREET_HOOPS_WEB_BUILD=1 npm start
```

In a second terminal, check that `curl --fail http://127.0.0.1:8080/health` succeeds and returns JSON with `"ok":true`. Open **http://127.0.0.1:8080/** in Chrome. The demo uses an isolated SQLite database in memory.

1. Select **1V1 VS CPU**, then **TRAINING COURT**. The shot clock shows **∞**.
2. Hold **Space** briefly and watch the shot meter fill. Release **Space** to shoot. The meter returns to zero.
3. Select **MENU** to return to the home screen.

Press **Ctrl+C** in the server terminal to stop it. To play the same training scenario from a file, run `npm run build:offline` in `app/` and open `app/dist/offline/Street-Hoops-Offline.html` in Chrome. The file includes the game code and styles and opens directly without a server or account.

The server also supports Ranked 1v1 and 2v2, Story, and account-backed training and cosmetics. These modes use server-side profiles and progress.

## How a shot is scored

The [local runtime](app/public/client/local-runtime.js) and the [Ranked server](app/server/game-service.mjs) both call the [shared simulation](app/public/simulation.js) at a fixed [60 Hz](app/public/shared/game/config.js). The browser turns local input into simulation steps in CPU and Practice modes. In Ranked, the server advances the match and sends state to the browsers.

Counting points on a perfectly timed release would make the release animation decide the result before the ball reaches the rim. The simulation instead starts the ball's flight and awards points when the shot goes in. The [shot test](app/tests/simulation.test.mjs) checks that the score stays at zero after a green release and advances to three after the flight.

## Checks and builds

From `app/`, after `npm ci`:

- `npm run check` checks formatting, lint, types and module boundaries, runs the test suite, and builds both outputs.
- `npm run build:web` writes the server-served bundle to `app/dist/web/`.
- `npm run build:offline` writes the standalone HTML to `app/dist/offline/`.
- `npm run test:browser` checks that the web and offline renderers start in headless Chrome with WebGL disabled. It starts its own local server and expects both builds to exist. The interactive shot sequence is listed under [Run and verify the demo](#run-and-verify-the-demo).

The [Dockerfile](app/Dockerfile) expects `app/` as its build context. See the [build toolchain decision](app/docs/adr/002-build-toolchain.md) for the reasoning behind both outputs.

## Source and assets

This edition is based on the maintained Street Hoops Next Generation source tree. The courts, player models, and cosmetics are drawn procedurally by the game. The screenshot was captured from this edition with a test profile. The portfolio license and publication rights are pending owner review.
