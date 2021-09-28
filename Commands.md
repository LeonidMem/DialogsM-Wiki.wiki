## `/npc` or `/dnpc`
### Needed permission: `dialogsm.npc.*`
### Subcommands
* `create [NPC's file name]` - create NPC.
* `reload` - reload all NPCs' files.
* `config` - reload `config.yml`.

## `/dialog` or `/ddialog`
### Needed permission: `dialogsm.dialog.*`
### Subcommands
* `create [dialog's file name]` - create dialog's template.
* `add [player's nickname] [dialog's file name]` - add dialog as read to the player with given name.
* `remove [player's nickname] [dialog's file name]` - remove dialog as read from the player with given name.
* `reload` - reload all dialogs' files.
* `config` - reload `config.yml`.

## `/quest` or `/dquest`
### Needed permission: `dialogsm.quest.*`
### Subcommands
* `create [dialog's file name]` - create dialog's template.
* `add [player's nickname] [quest's file name]` - add quest as completed to the player with given name.
* `remove [player's nickname] [quest's file name]` - remove quest as completed or a quest in progress from the player with given name.
* `start [player's nickname] [quest's file name]` - add quest as in progress to the player with given name.
* `get [quest's file name]` - get needed items for the quest.
* `reload` - reload all quests' files.
* `config` - reload `config.yml`.

## `/quests`
### This command shows your quests in progress.