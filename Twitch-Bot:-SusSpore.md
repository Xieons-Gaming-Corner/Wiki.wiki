# XGC's In House Twitch.tv Bot is ``SusSpore``

## COMMANDS

### POKEDEX
# Twitch Pokédex Command

Use the `^^pokedex` command in Twitch chat to look up a Pokémon by its National Pokédex number or name.

## Command Syntax

```text
^^pokedex <Pokédex number or Pokémon name>
```

You can also use the short alias:

```text
^^dex <Pokédex number or Pokémon name>
```

## Examples

### Search by National Dex Number

```text
^^pokedex 1
```

```text
^^pokedex 0001
```

```text
^^pokedex #0001
```

All three examples return Bulbasaur.

```text
^^pokedex 84
```

Returns Doduo.

```text
^^dex #0025
```

Returns Pikachu.

### Search by Pokémon Name

```text
^^pokedex Bulbasaur
```

```text
^^pokedex Pikachu
```

```text
^^pokedex Doduo
```

```text
^^dex Charizard
```

Pokémon name searches are not case-sensitive, so these work the same way:

```text
^^pokedex pikachu
^^pokedex PIKACHU
^^pokedex PiKaChU
```

## Example Responses

A successful lookup returns the National Dex number, Pokémon name, and typing.

```text
@Viewer | #0001 Bulbasaur | Type: Grass / Poison
```

```text
@Viewer | #0004 Charmander | Type: Fire
```

```text
@Viewer | #0084 Doduo | Type: Normal / Flying
```

```text
@Viewer | #0025 Pikachu | Type: Electric
```

## Supported Search Formats

| Search Type | Example |
|---|---|
| Standard National Dex number | `^^pokedex 25` |
| National Dex number with zeroes | `^^pokedex 0025` |
| National Dex number with `#` | `^^pokedex #0025` |
| Pokémon name | `^^pokedex Pikachu` |
| Short command alias | `^^dex Pikachu` |

## Not Found Response

If the bot cannot find a matching Pokémon, it responds with a message similar to:

```text
@Viewer, no Pokémon was found for "MissingNo".
```

Check the spelling or try searching by National Dex number.

## Notes

- The command uses National Pokédex numbers.
- Pokémon name searches are case-insensitive.
- A secondary type appears when the Pokémon has one.
- Single-type Pokémon display only their primary type.
- Available Pokémon and forms depend on the Pokédex data installed on the bot.