# XGC Pokemon MASTER POKEDEX Commands

Look up regular, Mega, and Gigantamax Pokémon, and check type advantages, with two commands.

## /pokedex — Interactive Pokédex
<img width="500" height="526" alt="image" src="https://github.com/user-attachments/assets/4f23602f-b2f7-4dd1-b982-46decff8570c" />


Enter `/pokedex` to open one panel with buttons. Regular, Mega, and Gigantamax lookups and three battle tools all live in the same panel, so there are no options to fill in.

### How to use it
1. Enter `/pokedex`.
2. Press a search button, then type a Pokémon name or National Dex number and submit.
3. Use **Previous** and **Next** to move through entries.
4. Use the mode buttons to switch between Regular, Mega, and Gigantamax. **Home** returns to the start and **Close** ends the session.

Only the person who opened the panel can use its buttons. The panel closes on its own after about **5 minutes**; run `/pokedex` again to reopen it.

### Regular Pokémon
<img width="363" height="241" alt="image" src="https://github.com/user-attachments/assets/f2efedb4-4e83-4b61-b7cf-d4dd3147e0bb" />

Press **Regular Pokédex** to search by full name or National Dex number.

Accepted examples:

```
Gastly
92
0092
#0092
MissingNo.
missingno
0
0000
#0000
```

Names ignore capitalization, accents, punctuation, and supported gender symbols.

The regular page displays:

- Pokémon name and National Dex number
- Type emojis, generation, and special form
- Weaknesses, resistances, immunities, and neutral incoming damage
- Normal thumbnail and shiny image when available
<img width="484" height="535" alt="image" src="https://github.com/user-attachments/assets/6a214e45-cd8e-4265-8611-1954e22bbbdc" />


### Mega Pokémon

Press **Mega Pokédex**, then search for a Mega name such as `Mega Charizard X` or `Mega Mawile`, or pick one from the dropdown. Mega entries include Primal forms.

Mega searches use names rather than National Dex numbers so different Mega forms remain distinct. The dropdown shows up to 25 entries per page; **Previous Page** and **Next Page** move between pages.

The Mega page displays:

- Mega name and description
- Type emojis, ability, and base stats
- Evolution Stone / Orb and its emoji when available
- Type matchups (weak to, resistant to, immune to, neutral)
- Mega thumbnail and shiny image when available
<img width="492" height="538" alt="image" src="https://github.com/user-attachments/assets/dfcb78ca-79f9-4123-8e3b-f569e6002e8e" />

### Gigantamax Pokémon

Press **Gigantamax Pokédex**, then search for a Gigantamax form by name or National Dex number, or pick one from the dropdown. Paging works the same way as in the Mega Pokédex.

The Gigantamax page displays:

- Name, National Dex number, and the generation the form was introduced
- Abilities, with the hidden ability marked
- G-Max move name, its type, and its effect
- Type matchups

Gigantamax does not change base stats; Dynamax raises battle HP only. Zacian and Zamazenta in their Crowned forms and Eternatus are included for reference as special legendaries. Dynamax and Gigantamax do not apply to them, and their pages show Sword/Shield base stats instead of a G-Max move.
<img width="330" height="738" alt="image" src="https://github.com/user-attachments/assets/10101152-6091-4a5f-98fa-1d62c56b505d" />



## Battle Tools

Three buttons at the bottom of the panel open extra tools:

|Button|What it does|
|--|--|
|Type Calculator|Choose a Pokémon or pick types yourself to see exact damage multipliers. Supports main-series and Pokémon GO rules.|
|GO Boss Counters|Enter a Pokémon GO raid boss to get estimated counters. Scores are relative estimates, not exact DPS.|
|Main-Series Counters|Enter a main-series boss, with an optional Tera type, to get counter suggestions based on what Pokémon can learn.|

### Type Calculator

The Type Calculator opens its own private panel that only you can see. It closes after about 5 minutes.

Controls:

|Control|What it does|
|--|--|
|Defending Type 1|Required. Pick one of the 18 types.|
|Defending Type 2|Optional second type. Choose (None) for a single type.|
|Attacking Type|Optional. Show the multiplier for one attacking type instead of the full list.|
|Pick Pokémon|Opens a box where you enter a Pokémon name or Dex number. The calculator fills in that Pokémon's types and shows its artwork. Leave the box blank to go back to manual typing.|
|Rules: Main series / Pokémon GO|Toggles between main-series and Pokémon GO multipliers.|
|Display to Chat|Posts the current result in the channel so others can see it. The post deletes itself after 30 seconds.|

How it works:
- The panel starts by asking you to pick a Pokémon or a Defending Type 1. Results appear as soon as a type is chosen.
- The panel shows "Pokémon: (manual typing)" when you set types yourself. Changing a type dropdown after picking a Pokémon switches back to manual typing.
- Results are grouped by multiplier, or show the one multiplier for the Attacking Type you chose.
- A combined type icon appears next to the results.
- The bot needs permission to send messages and attach files in the channel for Display to Chat to work.

### Example selections

|Lookup|Button|Search|
|--|--|--|
|Gastly by name|Regular Pokédex|`Gastly`|
|Gastly by number|Regular Pokédex|`0092`|
|MissingNo|Regular Pokédex|`0000`|
|Mega Charizard X|Mega Pokédex|`Mega Charizard X`|
|Mega Mawile|Mega Pokédex|`Mega Mawile`|
|Charizard's weaknesses|Type Calculator → Pick Pokémon|`Charizard`|

Entry availability depends on the configured datasets. A missing normal image may fall back to the XGC logo; an unavailable shiny image may be omitted.
<img width="390" height="468" alt="image" src="https://github.com/user-attachments/assets/df940e22-1228-4ea0-8168-5bfcf6720de8" />
<img width="392" height="554" alt="image" src="https://github.com/user-attachments/assets/aad14569-8eec-4bc6-8121-2234aedeb434" />
after clicking show ``display to chat`` (only clickable/visable by the user who initiated the command) it will post the embed to the channel you're in: 
<img width="407" height="394" alt="image" src="https://github.com/user-attachments/assets/5884a94c-5fff-4c48-9b44-b6149bcefe6c" />



### Other battle tool limits
- **GO Boss Counters** uses released standard forms at equal levels with 15 IVs. It does not account for Shadows, Mega attackers, weather, friendship, dodging, raid tiers, or the boss's actual moves.
- **Main-Series Counters** is a heuristic over a fixed candidate pool. It is not a damage calculator or Tera Raid simulator, and it ignores abilities, items, EVs/IVs, levels, and speed.

## /typechart — Type Advantages and Matchups

*replicate command result:* `/typechart type1: Fire type2: Water`

Use `/typechart` for both defensive matchups and offensive coverage. This replaces the separate `/type_matchup` command.

### Options
- `type1`: Required first type.
- `type2`: Optional second type. Leave it blank for a single-type lookup.

```
/typechart type1:Fire
/typechart type1:Fire type2:Flying
/typechart type1:Ghost type2:Poison
```

### Defense — Damage You Receive

|Field|Meaning|
|--|--|
|Weak To|Incoming attacks deal 2× or 4× damage.|
|Resistant To|Incoming attacks deal ½× or ¼× damage.|
|Immune To|Incoming attacks deal 0× damage.|
|Neutral Incoming Damage|Incoming attacks deal 1× damage.|

For two types, the bot multiplies the incoming effectiveness against both types. Repeating the same type treats it as one type, rather than applying it twice.

### Offense — Your Best Selected Move Type

Offensive coverage compares moves of the selected types against each single-type target. When two types are selected, the bot reports the better effectiveness of the two.

|Field|Meaning|
|--|--|
|Strong Against — Offensive Coverage|At least one selected move type deals 2× damage.|
|Neutral Offensive Coverage|The best selected move type deals 1× damage.|
|Resisted Offensive Coverage|The best selected move type deals ½× damage.|
|Cannot Hit With Either Selected Type|All selected move types deal 0× damage.|

For a one-type lookup, the final field means that the one selected move type cannot hit the target.

This is type-based coverage, not a check of a Pokémon's actual moveset. Offensive targets are single types, not specific dual-type opponents.

### Damage Multiplier Key

|Multiplier|Meaning|
|--|--|
|0×|Immune|
|¼×|One-quarter damage|
|½×|Half damage|
|1×|Neutral effectiveness|
|2×|Super effective|
|4×|Double weakness from a dual typing|
<img width="404" height="404" alt="image" src="https://github.com/user-attachments/assets/4792896f-a85a-4471-853d-ee53105b9a6c" />

### Calculation Limits
- Uses the configured standard 18-type chart.
- Does not apply abilities, held items, weather, special battle effects, or Terastallization rules.
- The Type Calculator inside `/pokedex` covers defensive multipliers only, and lets you pick a Pokémon. Use `/typechart` when you also want offensive coverage.

## Join Xieon’s Gaming Corner

Discuss Pokémon, organize raids and trades, and stay connected with the community:

https://discord.gg/Xieon

> - Xieon's Gaming Corner Community Discord
> -
