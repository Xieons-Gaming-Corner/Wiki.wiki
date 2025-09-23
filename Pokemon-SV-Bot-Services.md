# Resources: 
> * Pokemon Showdown - "Showdown Set" - [Official Generator Tool](https://play.pokemonshowdown.com/teambuilder)
This is a great resource. PkHex is a deep dependency , and it uses Pokemon Showdown Style Sets - as such do most bots. You can use this tool to create correctly formatted Showdown Set Syntax to use with XGC's Raid & Trade Bots to requests Pokemon, or set the partner Pokemon for a raid. This is not how you request a raid, but is used for requesting trades, or setting the raid bots partner for the raid you have already requested. 


# Available Raids for Request:
The following are the raids available for Paldea, on the ``Violet`` Version of the Game - from Xieon's Gaming Corner that have the Jumbo/Mini Marks. 
## Map ``Paldea`` Version:``Violet`` Marks:``Jumbo or Mini`` Shiny: ``Yes``![image](https://github.com/user-attachments/assets/f7da468a-2f40-46d5-a773-59ac14b6e178)

# Image opf all raid posses for the ``Paldea`` Map on Pokemone Scarlet/Violet - 
> * <img width="497" height="681" alt="image" src="https://github.com/user-attachments/assets/5935b9ca-40bc-4b44-a07e-e9aca60ac5c9" />
> * <img width="790" height="484" alt="image" src="https://github.com/user-attachments/assets/d76360be-4056-4e2d-8796-814aebc95435" />



# Discord Users ``/RAID_CODE_REQUEST``
> * This command is specifically enabled for all users of the Discord to use as a slash command in [this channel](https://discord.com/channels/829181609156411463/1284690885224955904)
> * A command that when used in the specified channel(s) in the Xieon's Gaming Corner server that provides the user with a drop down list of Pokemon to select, and will return a raid seed to use for ["Self Service Raid Requests"](https://discord.com/channels/829181609156411463/1284690885224955904) such that you can run the command for a raid whenever you're available since we try to maintain as close to a 24/7 bot uptime as we can. 

## Overview
This command is dropdown menu that when called allows users to select from a list of Pokémon. The options are sorted so that Pokémon with "Teeny" and "Jumbo" prefixes appear at the top, followed by all other Pokémon in alphabetical order.

## Usage
When a user interacts with the dropdown, the bot will:
1. Display a list of Pokémon, with "Teeny" and "Jumbo" entries sorted by the word following those prefixes.
2. Allow users to select a Pokémon, returning the raid seed value tied to that choice.
3. Display the selected Pokémon's name with the appropriate emoji (for "Teeny" or "Jumbo").
- - The emoji codes are hard coded in and are Discord App Specific. Using this code for another Discord App will require updating the emoji's in the source code. 
### Visual Use Example

## Sorting Logic
- **Teeny Pokémon**: Sorted alphabetically by the word following "Teeny".
- **Jumbo Pokémon**: Sorted alphabetically by the word following "Jumbo".
- **All other Pokémon**: Listed in alphabetical order.

## Example Dropdown Options
- **Teeny ✨ Vaporeon**
- **Jumbo ✨ Vaporeon**
- **Blissey**
- **Qwilfish**
- **Polteageist**
- **Maushold 4 family (jumbo)**
- **Talonflame (jumbo)**
- **Toedscruel (jumbo)**
- **Toedscruel (Star 4)**
- **Toedscruel (Star 4 - variant)**
- **Dedenne (Star 4)**


## Integration For Developers or Bot Owners 

### Permissions
Ensure the bot has the #permissions:
- **Manage Messages** (if needed for interaction responses)
- **Read Messages** and **Send Messages**
- **Use Slash Commands**
Ensure that users are allowed to call the slash command in the appropriate channels. 
### 
To enable this command:
1. Add the python module for ``RAID_CODE_REQUESTS`` to your Python Discord Bot
2. Ensure intents for **message content** and **members** are enabled.

### Notes
- The sorting logic prioritizes "Teeny " and "Jumbo " entries first.
- If more categories are needed, the `sort_priority()` function can be extended.
