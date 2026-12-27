# Slipstream GP

A 3D racing game that runs in the browser. It is a single static page (`index.html`) built with Three.js, with no build step and no server.

## Features

- Race up to 30 AI drivers on the full 2026 F1 calendar, plus two original circuits, Coastline and Ridge Loop.
- Soft-body cars: bodywork flexes, dents and folds, wings and wheels tear off, and the damage changes how the car drives. Repair it in the pits, or set damage to looks only or off.
- A colour-coded car in the corner shows fourteen parts wearing separately, from green to red, plus the tread left on each tyre. Wings, nose, suspension and bodywork can be repaired in the pits; the floor, engine, gearbox and diffuser cannot.
- AI drivers have their own Pace, Qualifying, Racecraft and Aggression ratings. They defend, divebomb, use the slipstream and follow the racing line.
- Soft, medium and hard tyres with wear, pit stops (2 to 3.5 s, with a 5% chance of a fumbled 5 to 7 s stop), and car setup for downforce and drag.
- Qualifying in three sessions, Q1 to Q3, plus yellow flags, penalties and a safety car.
- Career mode: two-car teams, points, and car development between races.
- F1 2026 mode: the 2026 grid of teams and drivers in simplified team colours, with open-wheel cars and an F1-style cockpit view. This is an unofficial fan mode, not affiliated with Formula 1 or any team.
- Chase, TV and cockpit cameras. The cockpit view has working dials and a steering wheel that turns as you steer.
- Graphics: high dynamic range lighting with colour grading (Natural, TV or Cinematic look), skies and light that suit each circuit, and physically based materials for asphalt, grass, sand, gravel, concrete, carbon fibre and tyres. All textures are generated in code, so there is nothing to download.
- Trackside scenery placed by rules and drawn with instancing: spectators, grandstands, debris fences, tyre stacks, braking boards, sponsor boards, garages, trees, bushes, rocks and grass.
- Graphics setting: Auto, High or Fast. Auto lowers the quality by itself if the game runs slowly.

## Controls

| Key | Action |
| --- | --- |
| W / ↑ | Throttle |
| S / ↓ | Brake, hold to reverse |
| A / D | Steer |
| Space | Handbrake |
| C | Change camera |
| L | Racing line on or off |
| R | Reset to track |
| B | Box this lap (pit stop) |
| 1 / 2 / 3 | Tyres for the stop: soft, medium, hard |
| X | Qualifying: end your session |
| P | Pause |

Touch controls appear on phones and tablets.

## Run it locally

Open `index.html` in a browser. It needs an internet connection, because Three.js and the fonts load from public CDNs. Settings and career progress are saved in the browser.

## Hosting

**GitHub Pages:** go to Settings → Pages and set Source to "Deploy from a branch", Branch to `main`, and folder to `/ (root)`. The game then appears at `https://<user>.github.io/slipstream-gp/`.

**Render:** create a new Static Site from this repository with an empty build command and publish directory `.`. You can also use the included `render.yaml` blueprint.

## Credits

F1 circuit outlines are adapted from [bacinger/f1-circuits](https://github.com/bacinger/f1-circuits) (MIT License, © Tomislav Bacinger).
