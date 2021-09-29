# Events
There are `10` events in `DialogsM`:

### •‎ `DialogsConfigReloadEvent` - calls when `DialogsM`'s config was reloaded.

### •‎ `DialogLoadEvent` - calls when dialog was loaded from JSON file.
* `getDialogName()` - returns loaded dialog's file name.
* `getJsonMap()` - returns immutable map loaded from JSON file.

### •‎ `QuestLoadEvent` - calls when quest was loaded from JSON file.
* `getDialogName()` - returns loaded quest's file name.
* `getJsonMap()` - returns immutable map loaded from JSON file.

### •‎ `NPCLoadEvent` - calls when NPC was loaded from JSON file.
* `getNpcName()` - returns loaded NPC's file name.
* `getNpcUUID()` - returns attached entity's uuid.
* `getJsonMap()` - returns immutable map loaded from JSON file.

### •‎ `DialogOpenEvent` - calls when a dialog was opened to the player.
* `getDialogName()` - returns dialog's file name.
* `getPlayer()` - returns the player who opened the dialog.

### •‎ `DialogAddEvent` - calls when a dialog was added as read to the player.
* `getDialogName()` - returns dialog's file name.
* `getOfflinePlayer()` - returns the OfflinePlayer to whom the dialog was added.

### •‎ `DialogRemoveEvent` - calls when a dialog was removed as read to the player.
* `getDialogName()` - returns dialog's file name.
* `getOfflinePlayer()` - returns the OfflinePlayer from whom the dialog was removed.

### •‎ `QuestStartEvent` - calls when a quest was added as a quest in progress to the player.
* `getQuestName()` - returns quest's file name.
* `getPlayer()` - returns the player to whom the quest was added.

### •‎ `QuestCompleteEvent` - calls when a quest was added as completed to the player.
* `getQuestName()` - returns quest's file name.
* `getOfflinePlayer()` - returns the OfflinePlayer to whom the quest was added.

### •‎ `QuestRemoveEvent` - calls when a quest was removed as completed or as a quest in progress from the player.
* `getQuestName()` - returns quest's file name.
* `getOfflinePlayer()` - returns the OfflinePlayer from whom the quest was removed.

# DialogsAPI class methods
* `addDialog(OfflinePlayer player, String dialogName)` - returns `true` if dialog was added and `false` if not.
* `removeDialog(OfflinePlayer player, String dialogName)` - returns `true` if dialog was removed and `false` if not.
* `startQuest(OfflinePlayer player, String dialogName)` - returns `true` if quest was added as a quest in progress and `false` if not.
* `addQuest(OfflinePlayer player, String dialogName)` - returns `true` if quest was added as completed and `false` if not.
* `removeQuest(OfflinePlayer player, String dialogName)` - returns `true` if quest was removed as completed or as a quest in progress and `false` if not.
* `isDialogRead(Player player, String dialogName, boolean outIfExceptionOccurred)` - returns `true` if player has given dialog as read or `false` if not or value of `outIfExceptionOccured` if something went wrong. 
* `isQuestInProgress(Player player, String dialogName, boolean outIfExceptionOccurred)` - returns `true` if player has given quest as a quest in progress or `false` if not or value of `outIfExceptionOccured` if something went wrong. 
* `isQuestCompleted(Player player, String dialogName, boolean outIfExceptionOccurred)` - returns `true` if player has given quest as completed or `false` if not or value of `outIfExceptionOccured` if something went wrong. 