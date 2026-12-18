# Mirror Thief: Card Heist

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
![rank](https://make.fun/badge/best-card-game-20261218-0000/577104279/mirror-thief-card-heist/rank.svg)
![reward](https://make.fun/badge/best-card-game-20261218-0000/577104279/mirror-thief-card-heist/reward.svg)

Entry for the make.fun bounty ["Make the best card game"](https://make.fun/bounty/best-card-game-20261218-0000).

A turn-based **card stealth game** in a moonlit gallery. You hold a hand of
heist cards; your opponent, **the Warden**, holds his face-up — and plays the
leftmost one every guard phase, so every threat is readable and counterable.

Guards patrol the **real layer** and see in lantern cones. Cameras sweep the
**mirror layer**. Walls exist in one layer or the other, shadow tiles hide
you, and laser tiles burn only in the real world. Braid the two layers,
steal the gem, reach the exit. Three alarms and the gallery keeps you.

## How to run

Open `game/index.html` in a desktop browser. That's it:

- **100% offline** — no network, no downloads, no build step, no dependencies.
- All art is canvas vector drawing; all sound is synthesized with WebAudio.
- Works from its own files (`file://`) exactly as shipped.

## How to play

- You have **3 energy** and a hand of 5 cards each turn. Click a card, then a
  highlighted tile (or press **1–5**). **Space** ends your turn.
- **STEP** (1) move 1 tile · **DASH** (2) move up to 2 tiles ·
  **MIRROR STEP** (1) switch between the real and mirror layers ·
  **COIN TOSS** (1) pull nearby guards toward the click ·
  **VEIL** (1) unseen during the next guard phase ·
  **SECOND WIND** (0) draw a card and gain 1 energy.
- When you end your turn, the Warden plays his leftmost card —
  **LANTERN SWEEP** (guards move 2), **CAMERA PAN** (cameras rotate twice),
  **LOCKDOWN** (you get 2 energy next turn), **PATROL SHIFT** (guards
  reverse), **SPOTLIGHT** (shadow stops hiding you) — then guards patrol,
  cameras turn, and vision cones check your tile.
- Ending a turn inside a cone raises the alarm. Shadow tiles ☾ and VEIL
  protect you. Steal the gem ◆, then reach the exit, across **3 galleries**.
  Score, alarms (♥), turn count and a final **S/A/B/C ghost rank** track
  the run. Win and loss screens included; **R** restarts a gallery,
  **P** pauses, **M** mutes.

## Repository layout

- `game/index.html` — the complete game, one self-contained file.
- `screenshots/` — title, table (both hands, mirror layer), win and loss.
- `main.ts` — Node 22 hand-in program: copies `game/` and `screenshots/`
  to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` using
  `buildDossier` from the kit library.
- `vendor/makefun-game.ts` — make.fun's game library, unchanged.

## License

MIT — see `LICENSE`. Original idea, art, names and sound, made for this bounty.
