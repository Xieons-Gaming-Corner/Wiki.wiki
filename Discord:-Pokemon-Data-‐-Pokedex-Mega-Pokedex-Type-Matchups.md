# XGC Pokémon Commands

Look up Pokémon, browse Mega Evolutions, and check type advantages directly in Discord.

## `/pokedex` — Regular and Mega Pokémon

The Pokédex now combines regular Pokémon and Mega Pokémon in one command.

### How to use it

1. Enter `/pokedex`.
2. Set `is_mega`:
   - **Yes — Mega Pokémon:** Search the Mega Pokémon dataset.
   - **No — Regular Pokémon:** Search the regular Pokédex CSV.
3. Start typing in `pokemon` and select a suggestion, or enter a supported lookup manually.
4. Submit the command to display the Pokémon’s details.

Choose the Mega option before typing the Pokémon name. Suggestions switch based on that selection. If you change the option, select a matching Pokémon again.

### Regular Pokémon lookup

Choose **No — Regular Pokémon** to search by full name or National Dex number.

Accepted examples:

- `Gastly`
- `92`
- `0092`
- `#0092`
- `MissingNo.` or `missingno`
- `0`, `0000`, or `#0000` for MissingNo

Names ignore capitalization, accents, punctuation, and supported gender symbols. Partial names help filter autocomplete suggestions; manually submitted names must match a complete normalized name.

The regular Pokémon embed includes:

- Pokémon name and National Dex number
- Type emojis
- Generation and special form
- Defensive weaknesses, resistances, immunities, and neutral matchups
- Normal thumbnail and shiny image when available

Numeric lookups return the first CSV entry for that Dex number. Select a separately named form through autocomplete to look it up by its name. Identical names are not unique form identifiers.

Regular Pokédex responses automatically disappear after **60 seconds**.

### Mega Pokémon lookup

Choose **Yes — Mega Pokémon**, then select a Mega name such as `Mega Charizard X` or `Mega Mawile`.

Mega autocomplete uses the configured Mega dataset. Search by Mega name rather than a National Dex number so forms such as Charizard X and Charizard Y remain distinct.

The Mega Pokémon embed includes:

- Mega Pokémon name and description
- Type emojis
- Ability and stats
- Evolution Stone / Orb, with its configured emoji when available
- Mega thumbnail and configured shiny image when available

Mega responses automatically disappear after **30 seconds**.

### Example option selections

| Lookup | `is_mega` | `pokemon` |
| --- | --- | --- |
| Gastly by name | No — Regular Pokémon | `Gastly` |
| Gastly by number | No — Regular Pokémon | `0092` |
| MissingNo | No — Regular Pokémon | `0000` |
| Mega Charizard X | Yes — Mega Pokémon | `Mega Charizard X` |
| Mega Mawile | Yes — Mega Pokémon | `Mega Mawile` |

Availability depends on the entries configured in the bot’s datasets. Missing image files do not add new Pokémon entries; unavailable normal images may fall back to the XGC logo, and unavailable shiny images may be omitted.

## `/typechart` — Type Advantages and Offensive Coverage

Check both incoming damage and offensive coverage for one or two types.

### Options

- `type1`: Required first type.
- `type2`: Optional second type; leave it blank for a single type.

Example selections:

```text
/typechart type1:Fire
/typechart type1:Fire type2:Flying
/typechart type1:Ghost type2:Poison
```

### Defense: damage you receive

The defensive fields show how attacks of each type affect the selected typing:

- **Weak To:** Incoming attacks deal 2× or 4× damage.
- **Resistant To:** Incoming attacks deal ½× or ¼× damage.
- **Immune To:** Incoming attacks deal 0× damage.
- **Neutral Incoming Damage:** Incoming attacks deal 1× damage.

For dual typings, the bot multiplies the defensive effectiveness against both types. Selecting the same type twice treats it as a single type rather than applying it twice.

### Offense: your best selected move type

The offensive fields compare moves of your selected types against each single-type target. If you choose two types, the bot reports whichever selected move type has the better effectiveness against that target.

- **Strong Against — Offensive Coverage:** At least one selected move type deals 2× damage.
- **Neutral Offensive Coverage:** The best selected move type deals 1× damage.
- **Resisted Offensive Coverage:** The best selected move type deals ½× damage.
- **Cannot Hit With Either Selected Type:** All selected move types deal 0× damage.

This is type-based coverage, not a calculation using a Pokémon’s actual moveset. For a one-type lookup, the final field means that the one selected move type cannot hit the target.

Offensive coverage checks single-type targets only. It does not calculate damage against a specific dual-type opponent.

## `/type_matchup` — Defensive Matchups Only

Use this command when you only want to check incoming damage.

### Options

- `type_1`: Required primary type.
- `type_2`: Optional second type.

Example selections:

```text
/type_matchup type_1:Water
/type_matchup type_1:Fire type_2:Flying
```

It displays weaknesses, resistances, immunities, and neutral incoming damage without the offensive coverage fields.

Type names are case-insensitive. Leave the second option blank for a single type. Repeating the same type does not double its effects.

## Damage Multiplier Key

| Multiplier | Meaning |
| --- | --- |
| 0× | Immune |
| ¼× | Takes one-quarter damage |
| ½× | Takes half damage |
| 1× | Neutral effectiveness |
| 2× | Super effective |
| 4× | Double weakness from a dual typing |

## Type Calculation Limits

The commands use the configured standard 18-type chart. They do not apply abilities, held items, weather, special battle effects, or Terastallization rules.

An emoji existing in the master library does not automatically make it a supported matchup type. Stellar, Wind, and Mystery Tera emojis are not additional types in this calculation chart.

Regular Pokédex entries include defensive matchup fields. The current Mega embed displays Mega details and images; use `/typechart` or `/type_matchup` to check its typing separately.

## Join Xieon’s Gaming Corner

Discuss Pokémon, organize raids and trades, and stay connected with the community:

https://discord.gg/Xieon
