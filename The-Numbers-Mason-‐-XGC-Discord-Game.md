# The Numbers Mason – XGC's Numbers Station Counting Game

**"The numbers, Mason... What do the numbers mean?"**  
A chaotic, points-driven twist on classic Discord counting — now with direction reversals, penalties, and an armory of power-ups.

**Channel:** #the-numbers-station (ID: 1105521858557788180)

## Core Mechanics

- The game maintains a **current number** and a **direction** (up or down).
- Players post **only the next integer** (e.g. `5`, `0`, `-3` — plain numbers, no math expressions).
- Correct post advances the count and awards **+1 point** to the player.
- Wrong number → **reset** to 1 (direction = up) + player loses **half the expected number** (floored, min 0 points).  
  *Example:* Next was 2, you posted 3 → lose **1** point.
- **Same-user rush penalty:** If the same player posts two correct numbers in a row with **< 5 minutes** between them → number is accepted, but they get **-2 points** instead of +1.
- When counting **down** and the number reaches **0 or below** → auto-flips direction to **up** and resets current number to **1**.

## The Numbers Station Armory

**Current Item:**

- **Uno-Reverse Card** – **15 points** (single use)  
  - Instantly reverses the counting direction (up ↔ down).  
  - Anyone can buy one immediately after to flip it back — chain reactions encouraged.  
  - When direction is down and count hits 0 → auto-flips back to up (as normal).

**How to interact:**

- Type **`score`** (exact word, nothing else) → shows your current points + armory info
- Type **`store`** → shows armory + available items
- Type **`store uno`**, **`buy reverse`**, **`store card`**, etc. → attempts to purchase Uno-Reverse Card

## Scoring & Points

- **+1 point** – normal correct advance by any player (including yourself after cooldown)
- **-2 points** – same-user rush penalty (within 5 min window)
- **-X points** – reset penalty (X = expected number // 2)
- Points cannot go below 0
- Points are stored per Discord user ID and persist across restarts

## Tips & Etiquette

- Chat, memes, and off-topic messages are allowed (they don't affect the count).
- Posting anything that's not a valid next number or command is ignored by the counting logic.
- Chain Uno-Reverse cards for maximum chaos.
- Highest achieved count and longest streaks earn eternal XGC glory (no formal leaderboard... yet).

**Last updated:** February 21, 2026  
**Bot features subject to change** – report bugs/suggestions in #bot-commands or to <@XIEON_DUID>

Enjoy the numbers, agents.