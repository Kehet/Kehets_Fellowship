# Kehet's Fellowship

A World of Warcraft addon that keeps a record of the players you group with. Give them a score, a note and tags, and Fellowship tells you when they join your group again.

## How it works

Fellowship records every player you group with, in parties and in raids. When a known player joins your group, chat shows a line with their score, note and when you last grouped with them. Players with a positive score are announced as "Good player joined" in green.

When a rated player (a score other than 0) joins your group, Fellowship also plays a sound: a goblin greeting for a positive score and an annoyed night elf voice line for a negative score. Each sound plays at most once every 5 seconds, so joining a group with several good players gives one greeting. If that group has both good and bad players, both sounds play at the same time. You can turn the sound off for everyone, for guild members only, or for players on your friend list only. Change this on the settings page or with the `/fellow sound` commands below.

A loading screen hides chat and cuts off sounds. When you join a group through the Dungeon Finder, Fellowship holds the chat lines and the sound until about 2 seconds after the loading screen ends.

When you leave a group, a window opens with every player from that group. For each player you can:

- Give a score from -2 to 2. A positive score marks them as a good player.
- Write a note and press Enter to save it.
- Add comma-separated tags and press Enter to save them.
- Click a preset tag button to add that tag, or click it again to remove it. A lit button means the player has the tag. Change the list of presets with Edit Preset Tags on the settings page.

If the group lasted under 15 seconds, the window does not open. Chat shows a short message instead, and you can open the window with the minimap button or `/fellow reopen`.

The window adds the role each player had in the group (Tank, Healer or DPS) to their tags, unless they already have that tag.

When a player is removed from your group by a kick vote, Fellowship adds the `Vote-kicked` tag to them and adds the kick reason to their note.

When you mouse over a known player, the tooltip shows their score, note and when you last saw them. Positive scores are green and negative scores are red.

The player list is stored separately for each faction on each realm.

## Minimap button

Left-click the minimap button to open the rating window for your previous group again. Right-click it to open the player list.

In WoW: Forever the addon is also listed in the addon drawer by the minimap, with the same clicks. It stays there when the minimap button is hidden.

## Settings

Open the settings page from the game menu under Options, AddOns, Kehet's Fellowship, or use `/fellow config` to open it. The page has these settings:

- Play a sound when a rated player joins.
- Play the sound for guild members.
- Play the sound for friends.
- Show the minimap button.
- Edit Preset Tags: change the tags that the rating window shows as buttons.

The Messages page under it has the login message, the message for a known player who joins and the vote kick message. Each message has these settings:

- Show: turn the message on or off.
- Show in: one or more of the chat windows, the error frame, the raid warning frame, the boss emote frame and the floating combat text. Parrot, MikScrollingBattleText, BigWigs and DBM outputs are listed while those addons are loaded.

Mute all messages turns all of them off. Answers to slash commands always print.

## Player list

The player list window shows every known player in a table with their class, score, how many times you grouped, when you last grouped, tags and note.

- Click a column header to sort by that column. Click it again to reverse the order.
- Type in the search box to filter by name, class, tags or note.
- Use the score menu to show only positive, neutral or negative players.
- Use the Previous and Next buttons to move between pages of 25 players.
- Mouse over a row to see the full note and tags.
- Right-click a row to edit the player's score, note and tags, or to whisper, invite, add as friend or ignore the player, copy their name, or remove them from the list.

## Commands

Use `/fellow` or `/fellowship`. Player names use the format `name-realm`.

| Command | Action |
|---|---|
| `/fellow list` | Open the player list window |
| `/fellow show` | List all known players in chat |
| `/fellow reopen` | Open the rating window for your previous group again |
| `/fellow add <player> <score> [note [tags]]` | Set a score, and optionally a note and comma-separated tags |
| `/fellow remove <player>` | Remove a player from the list |
| `/fellow reset` | Remove all known players, after a confirmation |
| `/fellow config` | Open the settings page |
| `/fellow toggleicon` | Show or hide the minimap button |
| `/fellow sound` | Turn the rated player join sound on or off |
| `/fellow sound guild` | Turn the join sound on or off for guild members |
| `/fellow sound friends` | Turn the join sound on or off for friends (character and Battle.net) |
| `/fellow test` | Load test data and open the rating window |

## Requirements

- World of Warcraft: Mists of Pandaria Classic
- World of Warcraft: Classic Era
- World of Warcraft: Forever

## License

Public domain (The Unlicense). See `LICENSE`.
