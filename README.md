# DogDay — Demo Tribute

![Concept art: A scruffy dog sneaks through a moonlit alley with a key, a bone and a tennis ball in reach.](docs/concept-art.svg)

## Overview

DogDay is a 1996 Windows 3D game demo by Asylum Productions, built on
DirectX 2 and distributed as a SETUP.EXE installer needing roughly
53 MB of hard disk space. The surviving README.TXT calls it "a fully
playable demo of DogDay with no punches pulled!" and describes a
purely point-and-click interface: click parts of the screen, drag
items onto targets, right-click for a context menu. The archive's
DOGINDEX.NDX index and mode archives — ARCADE.DOG, ALLEY.DOG,
HIDE.DOG — reveal three distinct game modes. This project is a fan
tribute that reimplements the documented interface and mode structure
as an original, self-contained HTML5 game.

The actual game payload (.DOG archives) does not survive in this
package — only the README, a DirectX redistributable license, and
auto-generated documentation — so every puzzle, character, and rule
below is an original invention built around the evidence.

## Features

- **Three modes matching the original archives** — ALLEY (escape
  puzzle), HIDE (hide-and-seek), and ARCADE (60-second fetch),
  switchable from tabs at the bottom of the screen.
- **Faithful point-and-click interface** — click anywhere to walk and
  interact; objects reveal themselves on approach.
- **Drag'n'Drop items** — collect the tennis ball, bone, and gate key;
  select an inventory item and click a target, or drag it directly
  onto the world (both gestures supported, per the README).
- **Working right-click context menu** — Resume, Save game, Load game
  (persisted via localStorage, the modern analogue of the original's
  save system), Settings stub, and Exit to title — mirroring the
  README's documented menu.
- **ALLEY escape chain** — lift the doormat to reveal the key, lure
  the cat away with the ball, then slip through the gate while the
  cat is distracted.
- **HIDE-and-seek AI** — the mailman patrols, chases on sight, and
  searches your last known position; accumulate 20 hidden seconds to
  win.
- **ARCADE fetch** — click to throw the ball, catch it before it
  lands for +100 and +2 seconds, all inside a 60-second clock.

## How to Play / Controls

- **Left click** — walk to a point, or interact with whatever is
  there (pickups, the doormat, the gate, hiding spots, the fetch
  thrower)
- **Click an inventory icon** — select an item, then click a target
  to use it (e.g. ball → cat)
- **Drag an inventory icon onto the world** — equivalent drag'n'drop
  item use, as described in the original README
- **Right click** — context menu: save, load, settings, exit
- **Bottom tabs** — switch between ALLEY, HIDE, and ARCADE modes

## Getting Started

No build step or dependencies. Open `game/index.html` in a modern
browser and click to start. The simulation core is DOM-free — run
`node game/tests/smoke.js` to exercise all three modes headlessly.

## Game Content

**ALLEY** is a small escape puzzle set in a fenced alley: collect the
tennis ball and bone, lift the doormat to expose the gate key, click
the cat with the ball selected to send it chasing, then reach the
gate during the distraction window. **HIDE** drops you in a park with
three concealment spots — hydrangea bush, bench, doghouse — while the
mailman's patrol/chase/search AI hunts you; only accumulated hidden
time counts. **ARCADE** is pure fetch: physics-driven ball throws,
wall bounces, catches, and a tightening clock.

## Project Structure

```
game/
  index.html        — canvas shell
  js/data.js        — scenes, items, mode definitions
  js/sim.js         — point-and-click sim: movement, interactions,
                      inventory, cat/mailman AI, fetch physics
  js/render.js      — top-down renderer, HUD, inventory bar
  js/game.js        — mouse input, context menu, mode tabs
  tests/smoke.js    — 14-check headless test suite
wiki/               — design documentation pages
docs/               — build plan, known issues, playtest notes
```

## Roadmap / Known Issues

Known gaps: the original is a 3D DirectX 2 game while this tribute is
2D; the "Record what you are doing" menu feature has no equivalent;
settings are a stub; and all content is invented since the .DOG
payloads were never decoded. Future work could add more alley puzzles,
additional hiding spots, fetch power-ups, and a simple replay recorder.

## Background

DogDay sits in Asylum Productions' catalogue of mid-90s Windows shareware
and budget titles — small-team 3D games distributed through download
sites and magazine cover disks. The point-and-click-with-drag'n'drop
interface and right-click context menu described in the README are
characteristic of that era's adventure-game conventions, and the
three-mode .DOG archive structure anticipates later "hub" game
organisations.

## Credits

Fan tribute created by the game-factory pipeline. The original game,
README, and documentation remain the property of Asylum Productions
and their respective owners. No original assets are distributed.

## Disclaimer

This is an unofficial fan-made tribute for preservation and
educational purposes. It is not affiliated with or endorsed by Asylum
Productions or Microsoft. All trademarks belong to their owners.

## License

MIT License — see LICENSE.
