# Pokemon Go Discord Commands - 

## Top Pokemon Go Raid Attackers + Budget Attackers: 

## `/top_dps_by_type`

Displays the top raid attackers for a selected Pokémon type in Pokémon GO.

### Syntax
`/top_dps_by_type [pokemon_type]`

### Description
Use this command to view the strongest raid attackers for one of the 18 Pokémon types.  
The bot returns:
- Top 5 overall raid attackers
- Top 3 budget-friendly counters
- A type dropdown to switch results without rerunning the command

### Parameter
- `pokemon_type` — Optional. The type you want to view.

### Supported Types
- Normal
- Fire
- Water
- Electric
- Grass
- Ice
- Fighting
- Poison
- Ground
- Flying
- Psychic
- Bug
- Rock
- Ghost
- Dragon
- Dark
- Steel
- Fairy

### Default Behavior
If no type is selected, the command uses the configured default raid type.

Example:
`/top_dps_by_type`

### Example With Type
`/top_dps_by_type pokemon_type: Bug`

### What the Bot Shows
The embed includes:
- Type name and emoji
- Top 5 attackers for that type
- Top 3 budget counters
- Pokémon GO branding thumbnail
- Auto-delete footer notice

### Dropdown Behavior
After the command runs, a dropdown appears below the embed.
- Select any of the 18 types
- The same message updates instantly
- No new message spam is created

### Access Behavior
Only the user who opened the dropdown can interact with it.  
Other users can still view the message, but they cannot change the selected type.

### Timeout Behavior
After a short period:
- The dropdown is disabled
- The message is deleted automatically

### Missing Data Behavior
If a type has no configured raid data, the bot sends a fallback embed explaining that the data for that type is missing instead of crashing.

### Best Use Cases
- Planning raid teams
- Checking top counters by type
- Comparing high-end vs budget raid attackers
- Helping newer players decide what to power up
## Anniversary Background Commands Guide

This guide explains how to use the anniversary background commands in the Discord bot.

### Available commands

The system includes four user-facing slash commands:

- `/anniversary_bg` — opens the editable personal checklist.
- `/anniversary_bg_display` — posts a public display-only version of the current checklist.
- `/anniversary_bg_upload` — uploads an image for one registered catch.
- `/anniversary_bg_showoff` — opens a gallery-style showoff view for saved catch images.

### What the checklist tracks

The checklist is designed to track 10th anniversary background catches across these groups:

- Gen 1 Starters (Costumes)
- Gen 1 Starters (Non-Costumes)
- Gen 2–9 Starters
- Gimmighoul
- Professor Willow Pikachu
- 10th Anniversary Pikachu

Each tracked Pokémon is mapped to a number in the bot, and users register catches by entering those numbers. A `*` next to a number means the user has the shiny version with the background as well.

### Number entry format

The command uses a simple number-based registration format.

Examples:

- `1, 2, 7, 31`
- `2*, 14*, 33*`
- `1, 2*, 7, 14*, 31, 33*`

In that format:

- A plain number means the Pokémon is owned with the anniversary background.
- A number followed by `*` means the Pokémon is owned as shiny with the anniversary background.

### `/anniversary_bg`

This is the main command for viewing and editing the checklist. It opens as an ephemeral response, which means only the person who ran the command can see it in Discord.

When the command is used, the bot:

- Loads the user’s current saved checklist data.
- Shows totals such as owned entries and shiny-background entries.
- Displays buttons for editing the checklist.
- Sends a log embed to the configured bot log channel describing what was accessed and by whom.

### Buttons inside the checklist

The editable checklist includes three buttons:

1. **Register New Pokémon** — opens a modal where numbers can be entered to add new entries.
2. **Remove / Correct Entries** — opens a modal where numbers can be entered to remove entries or remove shiny status.
3. **Done Editing** — disables editing and triggers a self-delete countdown for the checklist message.

The Done Editing button is designed to close the temporary editor cleanly by removing the message after 60 seconds.

### How adding entries works

When **Register New Pokémon** is clicked, a modal opens and accepts a comma-separated number list.

Examples:

- `1, 2, 3`
- `14*, 31, 33*`

The bot then:

- Adds any newly registered entries.
- Upgrades entries to shiny-background status if a `*` is included.
- Ignores invalid numbers or malformed inputs.
- Replies with an updated embed showing the current checklist state.
- Logs the additions or updates in the log channel.

### How removing entries works

When **Remove / Correct Entries** is clicked, the modal accepts the same number format.

Examples:

- `2, 7, 31`
- `14*`

The bot interprets them like this:

- A plain number removes the registered catch entirely.
- A starred number removes only the shiny flag for that entry.

If the entry does not exist, the bot reports it as not found. Removal and correction actions are also written to the log channel.

## `/anniversary_bg_display`

This command posts a public, display-only version of the current checklist for the user who ran it. It is not ephemeral, so other people in the channel can see it.

The display message is temporary and auto-deletes after **60 seconds**. The bot also sends a log entry noting that the display checklist was posted.

Use this command when the goal is to quickly show current progress without opening the editing interface.

## `/anniversary_bg_upload`

This command lets a user upload an image for one registered anniversary background catch. The command takes two parameters:

- `number` — the numbered checklist entry.
- `image` — the uploaded image attachment.

### Upload rules

A catch image can only be uploaded if:

- The number exists in the checklist mapping.
- The uploaded file is an image.
- The user has already registered that entry in their checklist.

If all checks pass, the bot stores the image reference in the user’s checklist data and confirms that the image was saved. The upload is also logged in the log channel.

### Example

A user who has already registered entry `31` for Gimmighoul can run `/anniversary_bg_upload`, choose `31` as the number, and attach a screenshot of that catch. The bot will then attach that image to the saved gallery for later use in the showoff command.

## `/anniversary_bg_showoff`

This command opens the saved gallery of catch images for the user who runs it. It is intended as a public way to show off the collection visually.

If the user has no saved images yet, the bot responds with a message telling them to use `/anniversary_bg_upload` first. If images do exist, the bot posts a gallery embed with image navigation buttons.

### Gallery navigation

The showoff gallery includes two buttons:

- `<` — moves to the previous saved image.
- `>` — moves to the next saved image.

The gallery updates the same message as the user presses the buttons.

Each gallery page can show details such as:

- Pokémon name
- Entry number
- Category
- Whether the registered entry is shiny-background
- The saved image for that catch

## Logging behavior

The checklist system sends log embeds to the configured log channel whenever important actions happen. This helps moderators or bot maintainers see how the feature is being used.

Typical logged actions include:

- Opening the editable checklist
- Posting the public display checklist
- Adding new entries
- Removing or correcting entries
- Finishing editing
- Uploading a catch image
- Opening the showoff gallery

## Typical user workflow

A normal user flow looks like this:

1. Run `/anniversary_bg` to open the personal checklist.
2. Click **Register New Pokémon** and enter the numbers for newly caught entries.
3. Use `*` on any entry that is shiny with the background.
4. Run `/anniversary_bg_upload` to attach screenshots to registered catches.
5. Run `/anniversary_bg_showoff` to browse the saved image gallery with `<` and `>` buttons.
6. Run `/anniversary_bg_display` when a quick public summary is needed.
7. Click **Done Editing** when finished working in the editor.

## Tips for users

- Register the catch first before trying to upload an image for it.
- Use commas between entries in the modal.
- Use `*` only when the entry is shiny with the anniversary background.
- Use `/anniversary_bg_display` for a short public flex post.
- Use `/anniversary_bg_showoff` when the goal is to highlight the image gallery instead of the text checklist.

## Troubleshooting

### “That number is not in the anniversary checklist.”

This means the entered number does not match one of the bot’s mapped checklist entries. Recheck the number list being used in the server’s anniversary checklist guide.

### “Please upload a valid image file.”

This means the uploaded attachment is not being recognized as an image. Try uploading a normal screenshot or image file format supported by Discord attachments.

### “You need to register this entry before uploading an image for it.”

This means the catch has not been added yet through `/anniversary_bg`. Add it first, then upload the image.

### The public display disappeared

That is expected. `/anniversary_bg_display` is designed to self-delete after 60 seconds so it acts like a temporary public summary rather than a permanent channel post.

## Command summary table

| Command | Purpose | Visibility | Auto-delete | Notes |
|---|---|---|---|---|
| `/anniversary_bg` | View and edit the checklist | Ephemeral | Done Editing deletes after 60 seconds | Main checklist editor |
| `/anniversary_bg_display` | Post current checklist publicly | Public | 60 seconds | Display-only version |
| `/anniversary_bg_upload` | Upload an image for a registered catch | Ephemeral confirmation | No automatic delete required | Requires a valid registered entry |
| `/anniversary_bg_showoff` | Open the saved image gallery | Public | Depends on bot behavior | Uses `<` and `>` buttons to cycle images |

This command set gives users both a private management flow and a public showoff flow, while keeping the visible channel output temporary and organized.