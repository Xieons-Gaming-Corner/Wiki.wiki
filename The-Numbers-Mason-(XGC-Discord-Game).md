# The Numbers Mason - Version 1.5 Rules
**Release date:** July 20, 2026

## Overview
The Numbers Mason is a counting game played in `#🔟➖the-numbers-mason`. This is a variation of the popular Discord "Counting" Server game programmed by Xieon - 

Players work together to count upward one number at a time. If someone posts the wrong next number, the count resets back to `1`.

## Commands
### Slash commands
All users can use:

- `/numbers_leaderboard`
- `/the_numbers_mason`

Command behavior:
- `/numbers_leaderboard` shows the current leaderboard
- `/the_numbers_mason` shows the current rules embed

### Text commands
All users can also use these text commands in `#🔟➖the-numbers-mason`:

- `timeout left`
- `time left`
- `cooldown`

These commands show your current cooldown status.

## Scoring
Version 1.5 tracks score in 3 ways:

- Server highest number reached
- Player highest number reached
- Player points total

### Points
- You gain `+1` point each time you correctly increase the count.
- Your points can never drop below `0`.

## Cooldown rule
You cannot count again within 5 minutes of your last successful count unless another user has counted after you.

### If you violate cooldown
- You lose `2` points immediately.
- Your cooldown timer resets again.
- Your message does not advance the count.

## Wrong-number penalty
If you post a valid number or math result, but it is not the next correct number:

- The count resets
- You lose half of the expected next number, rounded down
- Your points cannot go below `0`

Examples:
- If the next number should be `40` and you post `50`, you lose `20` points.
- If the next number should be `41` and you post `50`, you also lose `20` points.

## Accepted counting input
You can count with:

- Plain positive integers like `1`, `25`, or `300`
- Basic math expressions that evaluate to a positive integer, like `5+5` or `(1+1)`

## Mathematics rule
### Important
`0` is **never** allowed in valid counting math.

Examples:
- If the next number is `2`, `1+1` is valid
- If the next number is `2`, `2+0` should fail

## Non-counting messages
Regular conversation is allowed in the channel.

How it works:
- Safe non-counting chat is ignored
- The bot reacts with `❓` to show the message was seen and ignored
- Messages that evaluate to a valid number may still be treated as count attempts

Example:
- `hello` is safe
- `999` is risky, because it may be treated as a count attempt

## Leaderboard
The leaderboard now shows the same synced output in both places:

- Text leaderboard command output
- `/numbers_leaderboard` slash command output

## One-time points migration
When Version 1.5 launched:

- Each player's previous highest number was copied into their starting points total
- Player highest-number records were still kept separately

## Milestones
Every time the count reaches a multiple of `100`, the bot celebrates automatically.