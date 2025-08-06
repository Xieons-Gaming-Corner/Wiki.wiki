# Pokémon GO Base Stats Database
After we, XGC, created this database for our own internal purposes we decided to make it a publicly available asset for the broader Pokemon Community - 
## DATABASE DOWNLOAD
> * The Database can be downloaded from XGC's Github at [pokemon_base_stats.json](https://github.com/Xieons-Gaming-Corner/Wiki/blob/main/tutorials/assets/pokemon_base_stats.json)
## Overview
This is a database for all of the Pokémon's Base Stat Values - These are used to plug into the CP Calculation to find a CP for a Pokémon in Pokémon GO using the formula:



POKEMON GO's CP CALCULATION FORMULA
```text
CP = (Attack * sqrt(Defense) * sqrt(Stamina) * Level_Scalar^2) / 10
```

The database is stored in a JSON file (`pokemon_base_stats.json`) and is designed for use with tools like the `hundo_checer.py` script, which generates CP tables for Pokémon with perfect IVs (15/15/15) across levels 1–50.

## Database Structure
The database is a JSON object where each key is a Pokémon’s name (normalized to lowercase with hyphens, e.g., `pikachu`, `venusaur-mega-venusaur`), and each value is an object containing:
- `attack`: Base Attack stat
- `defense`: Base Defense stat
- `stamina`: Base HP stat (labeled as Stamina in Pokémon GO)

Example entry:
```json
{
  "pikachu": {
    "attack": 112,
    "defense": 96,
    "stamina": 111
  },
  "venusaur-mega-venusaur": {
    "attack": 241,
    "defense": 246,
    "stamina": 190
  }
}
```

## Creation Process
This database was created by Xieon of Xieon’s Gaming Corner (@Dave/Xieon | XGC Owner/Lead Dev). Xieon scraped the Bulbapedia website (https://bulbapedia.bulbagarden.net/wiki/List_of_Pokémon_by_base_stats_(GO)) using a Python script (`bulbapedia_parser.py`) that leverages `requests`, `pandas`, `beautifulsoup4`, and `lxml`. The script extracts the base stats table, normalizes Pokémon names (e.g., “Alolan Raichu” to “alolan-raichu”), and saves the stats to `pokemon_base_stats.json`. The process handles special forms (e.g., Mega, Alolan, Galarian) and ensures compatibility with Pokémon GO’s CP calculation.

## Usage
The database is intended for use in Pokémon GO-related projects, such as CP calculators, IV checkers, or Discord bots (e.g., a `/hundo` command to display CP tables). To use it:
1. Ensure `pokemon_base_stats.json` is in your project directory.
2. Load the JSON file in your script (e.g., using Python’s `json.load`).
3. Use the stats with a CP calculation function, like in `hundo_checer.py`.

Example usage in Python:
```python
import json
with open('pokemon_base_stats.json', 'r') as f:
    stats = json.load(f)
pikachu = stats['pikachu']  # {'attack': 112, 'defense': 96, 'stamina': 111}
```

Feel free to use this database in your projects, or however you see fit, however please credit myself @Dave/Xieon | XGC Owner/Lead Dev, Xieon’s Gaming Corner, as well as https://bulbapedia.bulbagarden.net/.

## Credits
- **Creator**: @Dave/Xieon | XGC Owner/Lead Dev, Xieon’s Gaming Corner - [@Xieons-Gaming-Corner](https://github.com/Xieons-Gaming-Corner)
- **Data Source**: [Bulbapedia](https://bulbapedia.bulbagarden.net/)
- **Scripting**: Xieon developed the `bulbapedia_parser.py` script to scrape and compile the database.

## Notes
- **Completeness**: The database includes all Pokémon available in Pokémon GO as of the latest Bulbapedia update, including regional, Mega, Alolan, and Galarian forms.
- **Maintenance**: The data is static and depends on Bulbapedia’s table. Re-run `bulbapedia_parser.py` to update for new Pokémon or stat changes.
- **Example Application**: The database is used in the `hundo_checer.py` script to generate CP tables for perfect-IV Pokémon, supporting tools like Discord bots for the Pokémon GO community.

## License
This database is provided for free use under the condition that proper credit is given to @Dave/Xieon, Xieon’s Gaming Corner, and Bulbapedia. No additional licensing terms are specified, but users must adhere to Bulbapedia’s terms of use for scraped data.


### Notes
- **Format**: The entire wiki entry is contained within a single Markdown code block (```), with the CP formula and example JSON/Python code in their own nested code blocks (```text, ```json, ```python) for proper formatting. This is ready to copy and paste into your wiki.
- **Content**: The entry includes:
  - Your exact phrasing for the overview, emphasizing the database’s use for CP calculations.
  - The database structure, incorporating your provided text verbatim.
  - The creation process, crediting Xieon and Bulbapedia.
  - Usage instructions and an example for `hundo_checer.py`.
  - Credits to @Dave/Xieon, Xieon’s Gaming Corner, and Bulbapedia, as requested.
  - Notes on completeness, maintenance, and application.
- **Usage**: Copy the entire code block and paste it into your wiki (e.g., GitHub wiki, MediaWiki, or project documentation). If your wiki doesn’t support code blocks, remove the outer ``` delimiters after pasting.
- **Verification**: The entry matches your requirements and includes all provided text, with the CP formula properly formatted in a code block. It avoids any unrelated content (e.g., stock predictions).

If you need further tweaks or additional sections, please let us knnow in the [XGC Support Server](https://discord.gg/Xieon)