# Slipstream GP

A 3D racing game that runs in the browser. It is a single static page (`index.html`) built with Three.js, with no build step and no server.

## Features

- Race up to 30 AI drivers on the full 2026 F1 calendar, plus two original circuits, Coastline and Ridge Loop.
- Fourteen legendary circuits from outside the calendar: Le Mans, the Daytona road course and oval, the Indianapolis oval, the Nürburgring Nordschleife, Bathurst, Laguna Seca, Sebring, Road America, Watkins Glen, Brands Hatch, Fuji, Mugello and Imola. They follow real maps and real terrain heights, from Bathurst's mountain to the Corkscrew.
- Banked turns that hold the car at speed, up to 31 degrees at Daytona.
- Soft-body cars: bodywork flexes, dents and folds, wings and wheels tear off, and the damage changes how the car drives. Repair it in the pits, or set damage to looks only or off.
- A colour-coded car in the corner shows fourteen parts wearing separately, from green to red, plus the tread left on each tyre. Wings, nose, suspension and bodywork can be repaired in the pits; the floor, engine, gearbox and diffuser cannot.
- AI drivers have their own Pace, Qualifying, Racecraft and Aggression ratings. They defend, use the slipstream and pick their moment: late dives and long-range dive bombs, passes around the outside, dummies, and switchbacks when a rival runs in too deep. The more aggressive the driver, the more often and the bolder, and being stuck behind someone wears their patience thin. Now and then one gets it wrong and runs wide, spins or crashes, and aggressive drivers do so most.
- Thirteen ratings for every car, each of which changes how it drives. Performance: top speed, acceleration, braking, cornering grip, downforce and drag efficiency. Character: tyre wear, battery use, reliability, wet grip, stability, slipstream and pit stops. A comparison table shows all the cars side by side.
- The 2026 F1 cars are rated from that season's average qualifying gaps, pit stop award points, retirements and reported strengths and weaknesses. Where nothing was published, the rating is an estimate from how quick the car was. In the fictional field you choose one of ten cars that are equally good overall but suit different circuits.
- Car failures: an unreliable car may lose top gear, electric power or brakes, or break down for good. This can be switched off.
- Soft, medium and hard tyres with wear, pit stops (2 to 3.5 s, with about a 5% chance of a fumbled 5 to 7 s stop, depending on the car's crew).
- A garage with nineteen settings: wings, final drive, differential, springs, anti-roll bars, ride height, camber, toe, brakes and tyre pressures. It shows what each change does on the circuit you are at, with an estimated lap time, and has ready-made setups and an engineer who works one out for you. Setups are kept for each circuit and used in every mode; front wing and tyre pressures can also change at a pit stop.
- Race starts with a rev counter: hold the revs in the green zone, which moves with the tyres and the road, and go when the lights go out. Too many revs spin the wheels, too few bog the car down.
- A formation lap before the start: weave to warm the tyres and brake hard to heat the brakes. Choose the last part of the lap, the full lap or none, or skip it as it runs. If you let go of the controls, the car drives itself to its grid slot.
- Tyre temperatures and brake heat: each tyre has its own temperature and each compound its own working window. Softs warm quickly and overheat when pushed, hards take longer, slicks go cold on a wet road and wet tyres cook on a dry one. Cold brakes bite late and overheated ones fade. A small panel shows all of it in figures and colours.
- Sector times in purple (fastest of anyone), green (your best), yellow (slower) and red (much slower), for you, in qualifying and on the timing ladder.
- Weather that changes during a race: showers build and clear, water collects on the road and in puddles, and a dry line appears where the cars run. Intermediate and wet tyres, aquaplaning, spray, and a forecast on screen. Choose Dry, Local climate, Showers or Rain.
- A strategy page before every race you drive and every race of a watch career: the forecast lap by lap, several recommended plans with their stops and estimated time against the fastest one, and a plan of your own with any tyres and laps. The engineer then calls you in at the right time with the right tyres ready, and gives new advice when the weather changes.
- AI strategy works out the whole race ahead: tyre wear, pit time, traffic and the forecast. Teams compare stopping now with waiting, switch between slicks, intermediates and wets as the road changes, and do not all gamble the same way.
- Battery management, modelled on the 2026 rules: a 350 kW motor and a 4 MJ battery that recharges under braking, with Recharge, Balanced and Attack modes.
- Overtake mode: cross a detection line within a second of the car ahead to unlock extra electric power until the next line. AI drivers manage their batteries and use it to attack and defend. It is closed on the opening lap, under yellow flags and the safety car, and in the wet.
- A daily challenge: one race a day, generated from the date, so everyone gets the same circuit, car, grid, rivals, weather and tyres. Six kinds take turns: charge from the back, sprint, hold the lead from pole, a duel, a perfect lap and a time trial, often with a twist such as worn tyres, no battery or more power. Three attempts count, then you can practise. There are bronze, silver and gold medals, and it changes at midnight UTC.
- An online leaderboard for the daily challenge, with the last two weeks, and for the best clean laps on every circuit, with separate boards for the fictional cars and the F1 cars. See [Online leaderboard](#online-leaderboard) to switch it on for your own site.
- Qualifying in three sessions, Q1 to Q3, plus yellow flags, penalties and a safety car.
- No overtaking under yellow flags or behind the safety car, for you and the AI alike. Whoever gains a place has to give it back or gets 5 seconds (yellow) or 10 (safety car). Lift, and the car you passed by accident comes straight back past. AI drivers get it wrong now and then, bold ones more often, and some take the penalty.
- Red flags: a bad enough crash stops the race. Cars are repaired, you choose tyres and can change the setup, and everyone lines up again for a second standing start.
- A team radio: hold or tap the radio key and pick a line to box, ask for gaps, tyres, strategy, weather or damage, or tell the engineer to keep quiet. The engineer also speaks up when something matters. Words only, or with a voice. The voice is a Claude voice on claude.ai where that is offered, otherwise the browser's own speech, and where neither works, a small speech synthesizer built into the game. Options has a button to test it.
- Team orders: ask your teammate to let you past or to hold position. Calm drivers usually agree and aggressive ones often refuse. The team can also ask you to move over, and in a career it remembers what you did. AI teams give orders to each other too.
- Career mode over as many seasons as you like: two-car teams, points, car development, a reputation, contracts, and offers from better teams when you beat what your car should manage. Drivers change teams, retire and are replaced over the winter, and every season has a new calendar of 6, 8, 12 or 24 races.
- Career car development by upgrade packages: floors, wings, sidepods, engines, batteries, gearboxes, suspension, brakes, lighter or stronger parts, pit equipment, and once a season a B-spec car. Each takes races to build, costs development points and money, and gives something up for what it gains. Build it carefully, normally or in a rush. When it arrives it may work as planned, do more, do less or fail, and you choose whether to fit it, work on it or leave it off. A crash can destroy new parts, and rival teams develop under the same rules.
- Career difficulty: Normal, Hard or Extreme sets how fast the rivals develop, how often packages go wrong and what repairs cost.
- Career calendars: the F1 calendar, only the legendary circuits, or a mix of both, with 6 to 24 races a season.
- Career staff: hire a race engineer, technical director, pit crew chief and commercial manager from a list that keeps changing. Better people cost more and bring less tyre wear, more development points, quicker and safer stops, or better sponsor money.
- Career sponsors: one main sponsor and two partners, each with a payment per race and a bonus for a goal such as finishing in the top five, beating your teammate or setting the fastest lap. Miss too many in a row and they leave. The budget pays the wages, transfers and extra development points.
- Driver skills: tyre care, wet driving, starts, braking, car control, slipstream, battery and leadership, ten levels each. They grow with what you do in races, and every race gives you training sessions to spend on the skill you choose.
- Press interviews: after most races a reporter asks about what really happened, from a slow stop to a fight with a rival. Your answers change team morale, your reputation, how your teammate feels about you and what a rival does next, and a promise is checked at the next race.
- Team morale: a happy team makes quicker stops, has fewer failures and brings more development points. Results, team orders, money and interviews move it.
- Your own team: choose a name, colours, a backer, an engine deal, a car concept and a teammate, and join either grid as an extra team. Build up a factory, a wind tunnel, a simulator, a pit crew centre and a fan centre, change engines between seasons, or sell up and drive for someone else. The sponsors you sign appear on your cars.
- Career transfers: after each season you choose who drives next to you, and then the other teams fill their seats with the drivers whose contracts are up.
- A page of stats about you: results, overtakes by type, starts, top speed, rivals, records at each circuit, and a driver profile on the same scale as the AI drivers.
- F1 2026 mode: the 2026 grid of teams and drivers in simplified team colours, with open-wheel cars and an F1-style cockpit view. This is an unofficial fan mode, not affiliated with Formula 1 or any team.
- Watch career: the same career, but your driver races by themselves and you watch it on TV. You pick a real 2026 driver, look after a driver of your own or found a team, and make every decision around it: training, car development, staff, sponsors, contracts, transfers and interviews. It has its own save next to the career you drive.
- The pit wall in a watch career: call your driver in and choose the tyres, tell them to stay out, push or save the tyres, swap the two cars or hold positions, and ask for gaps and tyre life. Before the race you choose the strategy, the pace, who decides on pit stops, and whether to see qualifying. Races run at 1×, 2× or 4× speed, or skip straight to the result.
- Watch a race: AI drivers fill the whole grid and a TV director covers it. It cuts between trackside cameras, a helicopter and onboards, looks for battles, overtakes, pit stops and incidents, and favours the cars near the front. Choose any driver or camera yourself at any time.
- While watching, a timing ladder down the left side shows every car with intervals, gaps, last laps, tyres and stops, timed every 50 metres. The weather panel only appears when the weather changes or is about to matter.
- An announcer calls the race: starts, overtakes and how they were done, pit stops, incidents, flags, weather and the last laps, with subtitles. Its sentences are put together from interchangeable parts, and it remembers the race: who has fought whom, who spun and came back, how the lead changed hands, and what it said would happen. It uses the same voices as the team radio and waits while the radio speaks.
- While watching, a yellow flag, safety car or red flag is followed by a slow-motion replay of what caused it, with the driver named and the reason given. The race stands still meanwhile and goes on from the same moment. Skip replay, → or Esc goes straight back.
- Slow-motion replays of the best overtakes after the race, from trackside, the helicopter and on board. They play by themselves when you watch a race, and from the results page when you drive.
- Two chase cameras, bonnet, cockpit and, in F1 mode, a camera above the halo. The cockpit view has working dials and a steering wheel that turns as you steer.
- Graphics: high dynamic range lighting with colour grading (Natural, TV or Cinematic look), skies and light that suit each circuit, and physically based materials for asphalt, grass, sand, gravel, concrete, carbon fibre and tyres. All textures are generated in code, so there is nothing to download.
- Trackside scenery placed by rules and drawn with instancing: spectators, grandstands, debris fences, tyre stacks, braking boards, sponsor boards, garages, trees, bushes, rocks and grass.
- Graphics setting: Auto, High or Fast. Auto lowers the quality by itself if the game runs slowly.

## Controls

| Key | Action |
| --- | --- |
| W / ↑ | Throttle, and revs on the grid |
| S / ↓ | Brake, hold to reverse |
| A / D | Steer |
| Space | Handbrake |
| C | Change camera |
| L | Racing line on or off |
| R | Reset to track |
| B | Box this lap (pit stop), or skip the formation lap |
| 1 – 5 | Tyres for the stop: soft, medium, hard, intermediate, wet |
| T | Team radio, then a number to choose a line (hold, or tap to keep it open) |
| E | Battery mode: recharge, balanced, attack |
| F | Overtake mode, when it is ready |
| X | Qualifying: end your session |
| P | Pause |

While watching a race:

| Key | Action |
| --- | --- |
| ← / → | Previous or next driver (or click a name on the timing ladder) |
| T | Let the director choose the driver again (in a watch career: switch between that and your own driver) |
| C, or 1 – 7 | Camera: auto, TV, helicopter, halo, cockpit, rear, chase |
| G | Timing ladder: change columns |
| V | Announcer: voice, subtitles only, off |
| R, then a number | Watch career: pit wall |
| F | Watch career: speed 1×, 2×, 4× |

During replays, → or Space goes to the next one, ← goes back and Esc skips them all.

On a phone, hold it sideways. Steer with the arrow buttons, or choose **Tilt the phone** under Steering and turn it like a wheel. Slide your thumb up from GAS to use overtake mode. RADIO opens the team radio. The pause screen has tilt sensitivity and a button to set the level position. Tilt needs a secure (https) page, and iPhones ask for permission first.

## Run it locally

Open `index.html` in a browser. It needs an internet connection, because Three.js and the fonts load from public CDNs. Settings, setups, stats and career progress are saved in the browser.

## Hosting

**GitHub Pages:** go to Settings → Pages and set Source to "Deploy from a branch", Branch to `main`, and folder to `/ (root)`. The game then appears at `https://<user>.github.io/slipstream-gp/`.

**Render:** create a new Static Site from this repository with an empty build command and publish directory `.`. You can also use the included `render.yaml` blueprint.

## Online leaderboard

A static site cannot store anything by itself, so the leaderboard needs a small free database. Without one the daily challenge still works, and results stay on each player's device.

1. Create a project at [console.firebase.google.com](https://console.firebase.google.com). The free Spark plan is enough. Then choose Firestore Database and create a database named `(default)`, in production mode.
2. Open the Rules tab there, paste in the contents of `firestore.rules` from this repository, and publish.
3. Put the project ID into `leaderboard.json`, for example `{ "project": "my-racing-game" }`, and push.

The project ID is not a secret, and no key is needed. The rules let anyone read the boards and add a result, and replace a result only with a better one. Races are timed in the player's browser, so someone with technical skills could send in a made-up time. You can delete such entries in the Firebase console, under `boards`.

## Credits

F1 circuit outlines are adapted from [bacinger/f1-circuits](https://github.com/bacinger/f1-circuits) (MIT License, © Tomislav Bacinger). So are Mugello and Imola.

The outlines of the other legendary circuits are made from map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/). That licence also covers the outline data derived from it in `index.html`. Heights come from the [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) open dataset, which combines public sources such as SRTM and USGS 3DEP.

The word list of the built-in voice is taken in part from the [CMU Pronouncing Dictionary](http://www.speech.cs.cmu.edu/cgi-bin/cmudict), copyright © 1993-2015 Carnegie Mellon University, all rights reserved. Its licence text is in `index.html`, next to the word list.
