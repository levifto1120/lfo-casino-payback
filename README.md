# lfo-casino-payback

Casino Payback assist suite: movement cheats, mini-game automation, and a live money/goal HUD. Client-side only; money and outcomes stay server-authoritative.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-casino-payback/main/casino_payback.lua"))()
```

## Features

- Movement tab: Walk Speed Override (re-applied every frame, beats the 16/26 reset), Jump Power Boost, Infinite Jump, Noclip (holds altitude), Fly (WASD + Space/E up + LeftControl down), Teleport To Tablet by kind or exact station ID, Refresh Tablet Cache.
- Mini-Games tab: Auto Bet Loop for any tablet kind with optional Choice Key and Roulette Number + Bet Once; The Rocket auto cash-out at target multiplier and auto launch/relaunch; Blackjack hand readout on HUD, Auto Play Hand (HIT below the stand total, STAND at/above, optional Double 9-11).
- Money & Goal tab: HUD overlay with bank, quota, goal progress, clock, day, tickets, active FX, floor theme/phase, live blackjack and rocket state; auto-use Coffee at clock threshold plus Clover, Dice, Insurance, X-Ray Glasses, Time-Rewind Clock; Use All Items Now button; Auto Skip Cutscenes.
- Settings tab: JSON config save/load/delete with auto-load on start under `lfo_casino_payback/`, Discord invite copy, Unload Script.

## Notes

- RightShift toggles the panel.
- Tablet stations are discovered live from Workspace `EcranTablette` parts (attributes `Jeu` and `Station`). Leave Station ID blank to pick the nearest tablet of the chosen kind.
- The script never writes game state. It reads `ReplicatedStorage.Remotes.State` and fires the same remotes the stock client fires (`Tablet`, `UseItem`, `CutsceneDone`).
