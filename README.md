# Paradrop

A small browser remake of the paratrooper shooter I used to play on my first computer, a Soviet **BK-0011**, back when I was a kid.

Helicopters fly over and drop paratroopers. You sit in a turret and try to shoot them down before they land. If four of them gather on one side of the turret, they storm it and blow it up. After half a minute jets start showing up too, dropping bombs straight at you.

**Play it here:** https://keiskis.github.io/Paradrop/

![Gameplay](gameplay.png)

## How to play

| | Keyboard / mouse | Phone |
|---|---|---|
| Rotate the gun | ← → or A D | ◀ ▶ buttons, or tap where to aim |
| Fire | Space or ↑, or hold the mouse button | hold FIRE |
| Pause | P | Pause button |
| Sound on/off | M | Sound button |

The gun fires in bursts of 4 rounds. You can't hold the trigger and spray forever, and every shot costs a point.

## Points

| Target | Points |
|---|---|
| Helicopter | 10 |
| Jet | 20 |
| Bomb | 30 |
| Paratrooper or parachute | 5 |
| Every shot | −1 |

Shoot a parachute and the trooper falls like a stone, taking out anyone standing below him.

<img src="phone.png" alt="Paradrop on a phone" width="300">

## Running it

It's a single `index.html` file with no dependencies, so you can just open it in any browser. Graphics, sound and game logic all live in that one file. The only thing it fetches from the internet is the *Press Start 2P* font, and it falls back to a plain font when offline.

The hi-score is saved in your browser (localStorage).

## Tweaking

The burst settings are at the top of the script:

```js
const BURST = 4, SHOT_GAP = 0.09, BURST_PAUSE = 0.5;
```

`BURST` is the number of rounds per burst, `SHOT_GAP` is the time between rounds, and `BURST_PAUSE` is the break after a burst (all in seconds).

## Credits

Inspired by the classic *Paratrooper* (1982) and the clones of it that ran on home computers in the 80s.
