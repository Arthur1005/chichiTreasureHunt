# ChiChi BD TreasureHunt

A pixel treasure hunt through Melbourne CBD, in one file. The map is the real city grid. Her character follows her phone, a stop unlocks when she is close, and each solved stop gives one letter of the final password and the clue to the next place.

## Playing

Phone location only works over `https://` (such as GitHub Pages) or on `localhost`. Opening the file directly still works with **Practice walk**, which uses the buttons instead.

The location is only used on the phone. It isn't sent or stored anywhere else.

## Changing the hunt

Everything is in the `HUNT` block near the top of the script in `index.html`. Lines marked SAMPLE are placeholders.

- `stops`: for each place, its exact spot (`lat`/`lon`), the clue that leads there (`go`), the clue within 100 m (`near`), the question (`task`), the gift silhouette and the code. The last stop has `final: true` and asks her to unscramble the letters into `finalAnswer` (IT'S MY BIRTHDAY!).
- `near` / `spot`: the two distances, in metres
- `prize`: what she reads after the last code
- `practice`: set to `false` for the real day

To record a spot, stand there with the game open, then go to **Bag**, then **Show my GPS**.

This repository is public, so don't commit the real clues, answers or gift location in plain text.

Street and landmark positions: City of Melbourne open data.
