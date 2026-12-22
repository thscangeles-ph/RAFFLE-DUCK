# Raffle Duck Race

An offline animal race for raffles and prize draws. It handles up to 100 names and runs full screen.

Choose your racers:

| Racer | Track |
|---|---|
| Duck | River |
| Horse | Racetrack with white rails and hoof beats |
| Pig | Muddy pen with a fence and barns |
| Chicken | Farmyard with straw and corn |
| Turtle | Beach with sea, palm trees and shells |
| Snail | Garden path with flowers and mushrooms |

Each racer has its own sound.

## How to use

1. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari). It needs no internet and no install.
2. **1. Ducks:** type or paste names, one per line (max 100). You can also import a `.txt`/`.csv` file, or click **Fill 1 to N** to race numbered ducks.
3. **2. Race:** choose your racers (duck, horse, pig, chicken, turtle or snail), then pick the race length (10 sec to 1½ min, or **Custom…** to type your own, from 5 to 600 seconds) and the number of winners (1 to 10). You can also have winners removed from the list automatically, and choose the duck colours and scene.
4. **3. Sound & Display:** set the race title, sound effects, the cute farm-style race music (with a **Preview music** button), live leaderboard, auto full screen, and which names show on the ducks.
5. Press **Start Race** (or Space). The winners are shown at the end. From there you can **Remove winner from list** so the picked name can't win again (**Put back in list** undoes it), copy the full finishing order, or race again.

Keys: `Space`/`Enter` start · `F` full screen · `M` mute.

## Fairness

The finishing order is drawn when the race starts, with the browser's cryptographically secure random generator (`crypto.getRandomValues` + Fisher–Yates shuffle). Every duck has an equal chance. The overtaking you see on screen is animation built around that draw.

## Install as an app (optional)

If you host the folder on any web server (e.g. GitHub Pages), browsers can install it as an app. The service worker (`sw.js`) caches it so it keeps working offline afterwards.

Settings, names and the winners log are saved in the browser (localStorage).
