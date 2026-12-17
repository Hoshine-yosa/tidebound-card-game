# TIDEBOUND — a roguelike card duel

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/c/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Hoshine-yosa/tidebound-card-game/rank.svg)](https://make.fun/c/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Hoshine-yosa/tidebound-card-game/reward.svg)](https://make.fun/c/best-card-game-20261218-0000)

You are the lighthouse keeper. The Fog Tide is coming for the light.
Hold **five battles** with nothing but your deck — the last one is the
**Heart of the Fog**, a two-phase boss.

## The hook: Resonance chains on three tide lanes

- **Three tide lanes** (west / center / east). Units strike the enemy
  opposite them; an open lane lets damage through to the hero — yours
  or theirs. Placement is a real decision every turn.
- **Resonance:** the 2nd card of the same type (⚔ Attack, 🛡 Defense,
  🌊 Tide, 🪔 Lamp) you play in one turn is **50% stronger**, the 3rd
  is **twice as strong**. Chaining a 0-cost Rising Wave into a doubled
  Harpoon is the game's signature play.
- **Banked energy:** 3 tide energy per turn, unspent energy banks up
  to 5 — save up for a three-card resonance turn or spend steadily.
- **Roguelike draft:** win a battle, choose 1 of 3 new cards (18-card
  pool), heal a little, and push deeper into the fog.
- **Readable AI:** every enemy telegraphs its intent, summons imps into
  open lanes, and the boss cracks into phase two at half health.

## Controls

Mouse: click a card, then click a glowing lane. Keyboard:
`1`–`8` pick a card, `Q`/`W`/`E` pick a lane, `Space` end turn,
`Enter` start. Sound is tiny WebAudio blips, mutable in-game.

## Run it

Open `game/index.html` in any desktop browser — fully offline, no
build step, no network, no libraries. Add `?seed=123` for a
reproducible run. The entry program `main.ts` (Node 22) copies
`game/` and `screenshots/` to `/output` and writes `dossier.json`.
