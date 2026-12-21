# MTG Commander Turn Timer

A single-page turn timer for a four-player Magic: The Gathering Commander pod. Each player gets a corner of the screen in their deck's colours. The active player's clock counts down from the turn limit, and the corner flashes red with **TIME'S UP!** once they go over.

## Running it

Open `MTG turn timer.html` in a browser. There's nothing to install, but it needs an internet connection: React, Tailwind and the icons load from CDNs, and the JSX is compiled in the browser by Babel. If it gets stuck on **LOADING POD...**, try Firefox or serve the folder locally (for example `python3 -m http.server`).

## Setup screen

- **Turn limit:** change it in 30-second steps with **−** and **+** (30 s minimum, 3:00 by default).
- **Players:** type each player's name and commander.
- **Colours:** tap the W / U / B / R / G mana symbols to set each deck's colours. Multicolour decks get a gradient background.

The turn limit and pod details are saved in the browser (`localStorage`), so your regular group is still there next time.

## During the game

| Action | What it does |
|---|---|
| Tap the active player's corner | Ends their turn and starts the next player's (Player 1 → 2 → 3 → 4 → 1) |
| Tap any other corner | Starts that player's turn |
| **Space** | Starts the next player's turn (Player 1 if no one has started) |
| **P** or the pause button | Pauses and resumes the clock |
| Setup button (next to pause) | Back to the setup screen |

Every turn starts with a full clock. A bar along the bottom of the active corner shows how much time is left. The circle in the middle shows total game time.

## Notes

- It's built for exactly four players.
- When the time runs out the clock keeps counting into negative time. Nothing is forced; it's just a nudge.
