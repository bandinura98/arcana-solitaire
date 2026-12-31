# Arcana Solitaire

54 solitaire games in one static page. No build step, no ads, no tracking.

**Play:** https://bandinura98.github.io/solitaire/

## Games

| Family | Games |
|---|---|
| Klondike | Klondike, Klondike (Draw 3), Klondike (Single Pass), Thumb and Pouch, Whitehead, Gargantua, Westcliff, Easthaven, Somerset, Agnes Sorel |
| Canfield | Canfield, Canfield (Draw 1) |
| Yukon | Yukon, Russian Solitaire, Alaska, Scorpion, Wasp |
| Spider | Spider (1, 2 and 4 suits), Black Widow, Spiderette, Will o' the Wisp, Simple Simon |
| FreeCell | FreeCell, Baker's Game, Eight Off, Seahaven Towers, Double FreeCell |
| Forty Thieves | Forty Thieves, Number Ten, Rank and File, Indian, Lucas, Diplomat, Napoleon's Square, Busy Aces, Gypsy, Miss Milligan |
| Castle | Baker's Dozen, Spanish Patience, Castles in Spain, Beleaguered Castle, Streets and Alleys, Fortress, Flower Garden |
| Fans | La Belle Lucie, Trefoil, Shamrocks, Cruel |
| Pairing | Golf, TriPeaks, Pyramid, Aces Up |

## Features

- Three themes: **Standard** (green felt), **Esoteric** (gold sacred geometry, parchment cards) and **Dark** (neon).
- Soft, rounded cards with full pip layouts that switch to big suit marks at small sizes.
- Drag and drop, or click a card to send it to its best spot.
- Undo, auto-move to foundations, auto-finish once the game is won.
- Hints list every useful move, best first: press again for the next one. You are told when no useful move is left.
- Every deal has a number: `#klondike/42` always gives the same deal.
- English and Turkish. Wins and best times stay in your browser.
- Works on phones.

Keys: `Z` undo · `H` hint (again for the next) · `N` new game · `Esc` close.

## How it is built

- `js/engine.js`: pure rules engine with no DOM. Every game is data: pile kinds (stock, waste, foundation, tableau, cells, reserve, pyramid slots), build rules, move limits, and win conditions.
- `js/games.js`: the 54 game definitions and their layouts.
- `js/ui.js`: rendering, input, animation, themes and stats.
- `css/solitaire.css`: the three themes.

URL options: `?theme=standard|esoteric|dark`, `?lang=en|tr`.

## License

MIT
