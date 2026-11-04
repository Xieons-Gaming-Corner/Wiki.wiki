# XGC Pokémon Commands

Look up regular and Mega Pokémon and check type advantages with two commands.

## `/pokedex` — Regular and Mega Pokémon

### How to use it

1. Enter `/pokedex`.
2. Choose `is_mega`:
   - **Yes — Mega Pokémon** for Mega entries.
   - *replicate command result* ``/pokedex is_mega: Yes — Mega Pokémon pokemon: Mega Abomasnow``
   - - <img width="409" height="256" alt="image" src="https://github.com/user-attachments/assets/e05602b2-06f6-4540-864d-58f2e2cf7900" />

   - **No — Regular Pokémon** for regular entries.
   - *replicate command result* ``/pokedex is_mega: No — Regular Pokémon pokemon: Missingno``
   - - <img width="412" height="378" alt="image" src="https://github.com/user-attachments/assets/83eb8cfe-1046-4655-b25e-b55d2a0bc9b9" />

3. Type in `pokemon` and select a suggestion, or enter a supported name or number.
4. Submit the command.

Choose Yes or No first: autocomplete switches between the Mega dataset and the regular Pokédex. If you change the selection, choose a matching Pokémon again.

### Regular Pokémon

Select **No — Regular Pokémon** to search by full name or National Dex number.

Accepted examples:

```text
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

Names ignore capitalization, accents, punctuation, and supported gender symbols. Partial names filter autocomplete; manually entered names must match a complete normalized name.

The regular embed displays:

- Pokémon name and National Dex number
- Type emojis, generation, and special form
- Weaknesses, resistances, immunities, and neutral incoming damage
- Normal thumbnail and shiny image when available

Numeric searches return the first CSV row for that Dex number. Separately named forms can be selected by name through autocomplete; identical names do not uniquely identify different forms.

Regular responses automatically disappear after **60 seconds**.

### Mega Pokémon

Select **Yes — Mega Pokémon**, then select a Mega name such as `Mega Charizard X` or `Mega Mawile`.

Mega searches use names rather than National Dex numbers so different Mega forms remain distinct.

The Mega embed displays:

- Mega name and description
- Type emojis, ability, and stats
- Evolution Stone / Orb and its configured emoji when available
- Mega thumbnail and configured shiny image when available

Mega responses automatically disappear after **30 seconds**.

### Example selections

| Lookup | `is_mega` | `pokemon` |
| --- | --- | --- |
| Gastly by name | No — Regular Pokémon | `Gastly` |
| Gastly by number | No — Regular Pokémon | `0092` |
| MissingNo | No — Regular Pokémon | `0000` |
| Mega Charizard X | Yes — Mega Pokémon | `Mega Charizard X` |
| Mega Mawile | Yes — Mega Pokémon | `Mega Mawile` |

Entry availability depends on the configured datasets. A missing normal image may fall back to the XGC logo; an unavailable shiny image may be omitted.

## `/typechart` — Type Advantages and Matchups
*replicate command result:* ``/typechart type1: Fire type2: Water``

<img width="393" height="454" alt="image" src="https://github.com/user-attachments/assets/cc492320-00c2-47d5-baae-d5b9c0bae292" />


Use `/typechart` for both defensive matchups and offensive coverage. This replaces the separate `/type_matchup` command.

### Options

- `type1`: Required first type.
- `type2`: Optional second type. Leave it blank for a single-type lookup.

```text
/typechart type1:Fire
/typechart type1:Fire type2:Flying
/typechart type1:Ghost type2:Poison
```

### Defense — Damage You Receive

| Field | Meaning |
| --- | --- |
| Weak To | Incoming attacks deal 2× or 4× damage. |
| Resistant To | Incoming attacks deal ½× or ¼× damage. |
| Immune To | Incoming attacks deal 0× damage. |
| Neutral Incoming Damage | Incoming attacks deal 1× damage. |

For two types, the bot multiplies the incoming effectiveness against both types. Repeating the same type treats it as one type, rather than applying it twice.

### Offense — Your Best Selected Move Type

Offensive coverage compares moves of the selected types against each single-type target. When two types are selected, the bot reports the better effectiveness of the two.

| Field | Meaning |
| --- | --- |
| Strong Against — Offensive Coverage | At least one selected move type deals 2× damage. |
| Neutral Offensive Coverage | The best selected move type deals 1× damage. |
| Resisted Offensive Coverage | The best selected move type deals ½× damage. |
| Cannot Hit With Either Selected Type | All selected move types deal 0× damage. |

For a one-type lookup, the final field means that the one selected move type cannot hit the target.

This is type-based coverage, not a check of a Pokémon’s actual moveset. Offensive targets are single types, not specific dual-type opponents.

### Damage Multiplier Key

| Multiplier | Meaning |
| --- | --- |
| 0× | Immune |
| ¼× | One-quarter damage |
| ½× | Half damage |
| 1× | Neutral effectiveness |
| 2× | Super effective |
| 4× | Double weakness from a dual typing |

### Calculation Limits

- Uses the configured standard 18-type chart.
- Does not apply abilities, held items, weather, special battle effects, or Terastallization rules.
- Stellar, Wind, and Mystery Tera emojis do not add supported types to the matchup calculator.
- Regular Pokédex embeds include defensive matchup fields. For Mega entries, use `/typechart` with the displayed typing to check matchups separately.

## Join Xieon’s Gaming Corner

Discuss Pokémon, organize raids and trades, and stay connected with the community:

https://discord.gg/Xieon
