# stardust-rings

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/jz520/stardust-rings/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/jz520/stardust-rings/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

A perspective chase-view flight game in one self-contained HTML file. It runs in desktop Chrome with zero dependencies or network requests.

## Features

- Fly through Twilight Canyon, climb above Cloud Sea, and reach Starfall Night. The course passes through a reflective river valley, layered mountains and clouds, then beneath an aurora and moon.
- Thread cyan, gold, narrow magenta, and moving green rings. Chain clears for score multipliers, skim ring edges for near-miss points, and earn extra points by rolling or dashing through a ring.
- Collect stardust to recharge the dash, pick up shields, and avoid terrain and asteroids. Dash through an asteroid to shatter it. Three randomized missions award points in each endless run as flight speed ramps up.
- Track altitude, speed, heading, hull, shield, charge, and mission progress with the flight HUD. Synthesized engine, wind, and chimes run in Web Audio. Menus and the HUD support English and Simplified Chinese. Best scores are saved locally.
- Steer with the arrow keys, WASD, mouse, or touch drag. Hold Shift or Ctrl to adjust throttle, press Space to dash, and use Q or E to roll. P or Esc pauses, M toggles sound, and R restarts.
- Append `?shot=1` through `?shot=4` to open deterministic gameplay compositions with the HUD visible. The presets show the canyon, a canyon dash, the cloud sea, and the night stage.

## Run it

```sh
python3 -m http.server 8080 --directory game
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=1qwprxvn&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
