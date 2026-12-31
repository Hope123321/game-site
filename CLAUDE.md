# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Traditional Chinese (zh-Hant-TW) landing page linking to children's learning games. Everything is plain static HTML/CSS/JS: no build step, package manager, dependencies, linter or tests. UI text and code comments are in Traditional Chinese; keep new ones the same.

## Running locally

Serve from this folder, then open `http://localhost:4180/` or `http://localhost:4180/games/<folder>/`:

```
python -m http.server 4180
```

Use localhost rather than `file://` when working on microphone or speech-recognition features. There are no automated tests; check changes in a browser.

## Repository layout

- The root (`index.html`, `games.js`, `style.css`) is the landing page. It is its own git repository (`game-site`, published at `https://hope123321.github.io/game-site/`); `games/` is gitignored there.
- Each folder under `games/` is its **own git repository** with its own `origin`, `main` branch and GitHub Pages site. Run git inside the game's folder, and commit each game separately.

| Folder | Repo / Pages path |
| --- | --- |
| `games/ABC字母樂園` | `abc-letter-land` |
| `games/注音小樂園` | `zhuyin-game` |
| `games/muscle-endurance-coach` | `muscle-endurance-coach` |
| `games/加減小農場` | `math-farm` |

The landing page renders its cards from the `GAMES` array in `games.js`; adding a game means adding an entry there (fields are documented at the top of the file). The `url` values are absolute links to the deployed Pages sites, so clicking a card locally opens the **published** game, not the copy in `games/`.

## Game architecture

Each game is a single self-contained `index.html` with inline CSS and one inline script (only Google Fonts is external). Speech uses the browser's `speechSynthesis`, sound effects are Web Audio oscillators, and all progress lives in `localStorage`.

All the games are served from the same origin (`hope123321.github.io`), so they share one `localStorage`. Keep keys prefixed per game: `abc-land*`, `zhuyin-*`, `mnl-*`, `math-farm`.

Saved data belongs to real players and there is no server copy. Achievement, badge and game ids/keys are stored in it, so don't rename them. Loaders sanitise what they read (`makePlayer`/`cleanBest` in ABC, `fixPlayer` in 注音), so a new player field must be added there or it is dropped on load.

### ABC字母樂園

- ES5 style (`var`, `function`) inside one IIFE; match it.
- Screens are `<section class="screen">` elements toggled by `show(id)`; a new one must be added to the `screens` array.
- `GAMES` × `DIFFS` (3 difficulties) defines the levels. Best stars are stored under `<game key>-<difficulty 0-2>`. Star totals, `BADGES` and the `PINS` shop are all derived from those arrays, so adding a game changes achievement goals too.
- Quiz games get their questions from `buildRound(key, d)` and run through `ask`/`answer`/`win`/`finish`. Memory, balloon and chain have their own `start*` functions and keep state in `B`.
- The read-aloud games (`read`, `readabc`) need `SpeechRecognition` and are removed from `GAMES` where it is unsupported.
- `load()` also migrates the older `abc-land` save format.

### 注音小樂園

- Modern, dense ES6+ style. `S` holds session state and settings; `go(id)` switches screens from a hard-coded id list.
- Each mode is a `q*` function registered in `QS`; `start(mode)` → `ask()` → `win()`/`miss()` → `finish()` → `record()`. Difficulty is 1-3, and clears are stored under `<mode>-<level>`.
- `GAMES` lists the modes that count toward the level achievements. `say` (跟我讀) is deliberately left out: it only records and plays back without judging correctness, so `finish()` handles it separately, skipping `record()` and granting only its own achievement (no total stars or wins).
- Change player data through `change(fn)`, which re-reads storage first so another tab's progress isn't overwritten. Spending adds to `spent`; never reduce `stars`, or achievement progress goes backwards.
- Player names are user input: render them with `textContent` / `el()`, never `innerHTML`.
- `zhuyin-game.html` is a committed copy of `index.html` without the 6-line document header and the closing `</html>`. Every commit so far updates both. After editing `index.html`, regenerate it (Bash, in the game's folder):

  ```bash
  tail -n +7 index.html | sed '$d' > zhuyin-game.html
  ```

- `注音小樂園.html` is a gitignored, out-of-date local copy; don't edit it.

### muscle-endurance-coach

- `EX` defines every exercise: text, tempo, and the `A`/`B` joint poses that `pose()` interpolates to animate the SVG stick figure.
- `build(si)` turns the session index (0-11), level and age mode (`kid`/`adult`) into a flat list of timed steps, which the `tick`/`frame`/`paint` player runs through.
- The training log is seeded with entries marked `sample:1`, which are not real user records.

### 加減小農場

- `MODES` × `LEVELS` (中班 / 大班 / 小一) defines everything; best stars are saved under `<mode key>-<level 0-2>`, and 3 stars unlocks that slot's sticker.
- `pool(op, lv)` lists every valid sum for a level (change number ranges there); `next()` → `answer()` → `finish()` runs a round.
- Delayed callbacks go through `later()`, which drops them once `run` changes (next question or leaving the screen).
