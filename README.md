# Raffle Duck Race

An offline duck race for raffles and prize draws. It handles up to 100 names and runs full screen.

## How to use

1. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari). It needs no internet and no install.
2. **1. Ducks:** type or paste names, one per line (max 100). You can also import a `.txt`/`.csv` file, or click **Fill 1 to N** to race numbered ducks.
3. **2. Race:** pick the race length (10 sec to 1½ min) and the number of winners (1 to 10). You can also remove winners from the list after each draw, and choose the duck colours and scene.
4. **3. Sound & Display:** set the race title, sound effects, music, live leaderboard, auto full screen, and which names show on the ducks.
5. Press **Start Race** (or Space). The winners are shown at the end, and you can copy the full finishing order.

Keys: `Space`/`Enter` start · `F` full screen · `M` mute.

## Fairness

The finishing order is drawn when the race starts, with the browser's cryptographically secure random generator (`crypto.getRandomValues` + Fisher–Yates shuffle). Every duck has an equal chance. The overtaking you see on screen is animation built around that draw.

## Install as an app (optional)

If you host the folder on any web server (e.g. GitHub Pages), browsers can install it as an app. The service worker (`sw.js`) caches it so it keeps working offline afterwards.

Settings, names and the winners log are saved in the browser (localStorage).
