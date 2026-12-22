# ChiChi BD TreasureHunt

A pixel treasure hunt through Melbourne CBD, in one file. The map is the real city grid. Her character follows her phone, a stop unlocks when she is close, and each solved stop gives one letter of the final password and the clue to the next place.

## Playing

Phone location only works over `https://` (such as GitHub Pages) or on `localhost`. Opening the file directly still works with **Practice walk**, which uses the buttons instead.

The location is only used on the phone. It isn't sent or stored anywhere else.

## Changing the hunt

Everything is in the `HUNT` block near the top of the script in `index.html`. All of it is sample content for now.

- `stops`: name, `lat`/`lon`, the clue that leads there, the task and the letter it gives
- `start`: where she begins (now Australia 108, 70 Southbank Blvd)
- `radius`: how close she must be, in metres
- `practice`: set to `false` for the real day, so she can't walk there with the buttons

This repository is public, so don't commit the real clues, answers or gift location in plain text.

Street and landmark positions: City of Melbourne open data.
