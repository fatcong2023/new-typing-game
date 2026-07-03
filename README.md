# Longbow — a Typing Defense Game

An **English longbowman** holds a tower against the advancing **French host**.
Type the word shown at the top of the screen, then press **SPACE** to loose an
arrow at the closest enemy. If the tower's HP reaches zero, the archer falls
with it.

The heraldry tells the story: the longbowman wears a white surcoat with St
George's cross and the tower flies the English standard, while every French
man-at-arms carries an azure heater shield charged with a gold fleur-de-lis,
mustering under a fleur-de-lis banner at the field's edge.

## Run it

Open `index.html` in any modern browser — no build step, no dependencies.
(Or serve the folder: `python3 -m http.server` and visit `http://localhost:8000`.)

## How to play

| Key | Action |
| --- | --- |
| letters | type the displayed word |
| Backspace | fix a mistake |
| Space | fire — **only works when your input matches the word exactly** |
| Enter | start / continue / retry |

## The campaign

The war is a **100-level campaign** (see [docs/enrichment-plan.md](docs/enrichment-plan.md)
for the full design). Each level is a finite, seeded French sortie — clear
everyone to advance. Every 10 levels is a tier; difficulty rises per tier on
two axes: **longer words** (3–4 letters at tier 1 up to 7–12 at tier 10) and
**more enemies per minute** (faster spawns and multi-man waves). Every 10th
level is a siege led by a named French champion with his own HP bar — long
words (9–12 letters) appear only while a champion lives.

Between levels the **armory** opens. Everything is bought by typing the ware
and pressing SPACE:

| Ware | Effect |
| --- | --- |
| `bodkin` | arrow damage 1 → 2 → 3 → 4 (3 ranks) |
| `masonry` | +40 max tower HP and +40 repair (8 ranks, 100 → 420) |
| `volley` | every 4th/3rd/2nd/every shot looses a second arrow (4 ranks) |
| `mend` | 30 gold for +30 tower HP, repeatable |
| `onward` | march to the next level |

Gold comes from kills (1–4 by armor), level-clear bonuses, champion bounties,
and a precision bonus for ≥97% level accuracy. Progress (level, gold, ranks,
tower HP) is checkpointed to localStorage after every clear and purchase —
`muster` starts a fresh campaign, `abandon` (on defeat) gives one up. Failing
a level lets you retry the **exact same assault** — same enemies, same words.
Clear level 100 and the **Endless March** opens. The campaign is tuned for
~45 WPM typists; 30 WPM will hit a wall in the mid-tiers.

## Rules & mechanics

- **Words** are picked from an embedded Webster-style common-English word list
  (3,682 words) using seeded RNG. The **campaign seed is the current
  timestamp** (shown in the corner; `index.html?seed=<number>` reproduces a
  whole war). Each level derives two independent RNG streams — words and the
  spawn script — so the assault never depends on your typing speed.
- The archer **always targets the closest man-at-arms**, and his **shooting
  angle auto-adjusts** — arrows fly on a ballistic arc with gravity, and the
  aim solver leads moving targets so the arrow lands on the enemy.
- French men-at-arms spawn at the right edge of the screen, in waves whose
  pace and size are set by the level's tier.
- Enemies that reach the tower start **knocking** it (champions knock
  hardest). At 0 HP the level is lost — retry it or abandon the campaign.
- **Armor tiers** appear as levels progress, each taking more arrows to kill:

  | Armor | Arrows to kill | Speed | Knock damage |
  | --- | --- | --- | --- |
  | Cotton | 1 | fast | 3 |
  | Leather | 2 | brisk | 4 |
  | Chain mail | 3 | slow | 5 |
  | Plate | 4 | slowest | 6 |

- Longer, harder words appear at higher levels; word length scales from 3–5
  letters at level 1 up to 6–12 letters in the late game.

## Design notes

- Single self-contained `index.html` — vanilla JavaScript + Canvas, ~60 fps
  `requestAnimationFrame` loop, tiny WebAudio synth for sound effects.
- Gameplay randomness (word choice, spawn timing, armor mix) flows through a
  seeded `mulberry32` generator for reproducible runs; cosmetic effects
  (particles, screen shake) use `Math.random`.
- When your input fully matches the word, the archer draws his bow and a faint
  dotted trajectory preview shows where the arrow will land.
