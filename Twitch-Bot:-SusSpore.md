# XGC Twitch Bot — SusSpore

`SusSpore` is XGC’s in-house Twitch.tv bot. [SusSpore on Twitch](https://twitch.tv/SusSpore)

## Commands

| Command | Alias | Description |
|---|---|---|
| ``^^flip`` | `` `` | Flip a Coin - ``Heads`` or ``Tails`` |
| `^^pokedex <number or name>` | `^^dex` | Look up a Pokémon by National Dex number or name |

---
<details>
<summary><strong>Flip— <code>^^flip</code></strong></summary>

<br>

Flip a Coin
### Syntax

```text
^^flip
```

### Input -> Output
When used in [Xieon's Twitch Chat](https://twitch.tv/Xieon) when XGC's Twitch Bot [SusSpore](https://twitch.tv/SusSpore) is online:

```text
^^flip -> {RESULT}

RESULT =
- heads (50% outcome based on RNG)
- tails (50% outcome based on RNG)
```


### NOTES:
Results in a ``heads`` or ``tails`` randomly decided with probabilities of each at 50%. To use RNG to pick from more than two outcomes, or with weighted odds use either ``^^spin`` or ``^^roll`` (Currently only D20 Dice Rolls Are Supported)


</details>

<details>
<summary><strong>Pokédex — <code>^^pokedex</code></strong></summary>

<br>

Look up a Pokémon by its National Pokédex number or its name.

### Syntax

```text
^^pokedex <Pokédex number or Pokémon name>
```

Short alias:

```text
^^dex <Pokédex number or Pokémon name>
```

### Search by Dex Number

```text
^^pokedex 1
^^pokedex 0001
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
^^pokedex Pikachu
^^pokedex Doduo
^^dex Charizard
```

Name searches are case-insensitive:

```text
^^pokedex pikachu
^^pokedex PIKACHU
^^pokedex PiKaChU
```

### Example Responses

```text
@Viewer | #0001 Bulbasaur | Type: Grass / Poison
@Viewer | #0004 Charmander | Type: Fire
@Viewer | #0084 Doduo | Type: Normal / Flying
@Viewer | #0025 Pikachu | Type: Electric
```

### Supported Formats

| Search Type | Example |
|---|---|
| Standard National Dex number | `^^pokedex 25` |
| National Dex number with leading zeroes | `^^pokedex 0025` |
| National Dex number with `#` | `^^pokedex #0025` |
| Pokémon name | `^^pokedex Pikachu` |
| Alias command | `^^dex Pikachu` |

### Not Found

If no result is found, SusSpore replies with a message similar to:

```text
@Viewer, no Pokémon was found for "MissingNo".
```

Check the spelling or search by National Dex number.

### Notes

- Pokémon names are case-insensitive.
- The command shows a secondary type when one exists.
- Single-type Pokémon show only their primary type.
- Available Pokémon and forms depend on SusSpore’s installed Pokédex data.

</details>