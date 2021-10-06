# Events

## Connected with the dialogs

* `DialogsPreReloadEvent` - calls when dialogs' files are going to be loaded.
* `DialogsReloadEvent` - calls when dialogs' files were loaded.

* `DialogLoadEvent` - calls when a dialog was loaded from the map.
  * `getDialogName()` - returns loaded dialog's file name.
  * `getMap()` - returns immutable map from which the dialog was loaded.

* `DialogPreOpenEvent` *(cancellable)* - calls before a dialog was opened to the player.
  * `getDialogName()` - returns dialog's file name.
  * `getPlayer()` - returns the player who opened the dialog.
* `DialogOpenEvent` - calls when a dialog was opened to the player.
  * `getDialogName()` - returns dialog's file name.
  * `getPlayer()` - returns the player who opened the dialog.

* `DialogAddEvent` - calls when a dialog was added as read to the player.
  * `getDialogName()` - returns dialog's file name.
  * `getOfflinePlayer()` - returns the OfflinePlayer to whom the dialog was added.
* `DialogRemoveEvent` - calls when a dialog was removed as read to the player.
  * `getDialogName()` - returns dialog's file name.
  * `getOfflinePlayer()` - returns the OfflinePlayer from whom the dialog was removed.

## Connected with the quests

* `QuestsPreReloadEvent` - calls when quests' files are going to be loaded.
* `QuestsReloadEvent` - calls when quests' files were loaded.

* `QuestLoadEvent` - calls when a quest was loaded from the map.
  * `getQuestName()` - returns loaded quest's file name.
  * `getMap()` - returns immutable map from which the quest was loaded.

* `QuestStartEvent` - calls when a quest was added as a quest in progress to the player.
  * `getQuestName()` - returns quest's file name.
  * `getPlayer()` - returns the player to whom the quest was added.

* `QuestPreCompleteEvent` *(cancellable)* - calls before a quest was added as completed to the player.
  * `getQuestName()` - returns quest's file name.
  * `getOfflinePlayer()` - returns the OfflinePlayer to whom the quest was added.
* `QuestCompleteEvent` - calls when a quest was added as completed to the player.
  * `getQuestName()` - returns quest's file name.
  * `getOfflinePlayer()` - returns the OfflinePlayer to whom the quest was added.

* `QuestRemoveEvent` - calls when a quest was removed as completed or as a quest in progress from the player.
  * `getQuestName()` - returns quest's file name.
  * `getOfflinePlayer()` - returns the OfflinePlayer from whom the quest was removed.

## Connected with the NPCs

* `NPCsPreReloadEvent` - calls when NPCs' files are going to be loaded.
* `NPCsReloadEvent` - calls when NPCs' files were loaded.

* `NPCLoadEvent` - calls when NPC was loaded from the map.
  * `getNpcName()` - returns loaded NPC's file name.
  * `getNpcUUID()` - returns attached entity's uuid.
  * `getMap()` - returns immutable map from which the NPC was loaded.

## Other

* `DialogsConfigReloadEvent` - calls when `DialogsM`'s config was reloaded.



# DialogsAPI class methods
* `addDialog(OfflinePlayer player, String dialogName)` - returns `true` if the dialog was added and `false` if not.
* `removeDialog(OfflinePlayer player, String dialogName)` - returns `true` if the dialog was removed and `false` if not.
* `startQuest(OfflinePlayer player, String dialogName)` - returns `true` if the quest was added as a quest in progress and `false` if not.
* `addQuest(OfflinePlayer player, String dialogName)` - returns `true` if the quest was added as completed and `false` if not.
* `removeQuest(OfflinePlayer player, String dialogName)` - returns `true` if the quest was removed as completed or as a quest in progress and `false` if not.
* `isDialogRead(Player player, String dialogName, boolean outIfExceptionOccurred)` - returns `true` the if player has given dialog as read or `false` if not or value of `outIfExceptionOccured` if something went wrong. 
* `isQuestInProgress(Player player, String dialogName, boolean outIfExceptionOccurred)` - returns `true` if the player has given quest as a quest in progress or `false` if not or value of `outIfExceptionOccured` if something went wrong. 
* `isQuestCompleted(Player player, String dialogName, boolean outIfExceptionOccurred)` - returns `true` if the player has given quest as completed or `false` if not or value of `outIfExceptionOccured` if something went wrong.
* `getReadDialogsNames(Player player, List<String> outIfExceptionOccurred` - returns list of the dialogs, which the player has as read.
* `getReadDialogsNames(Player player, List<String> outIfExceptionOccurred` - returns list of the dialogs, which the player has as read.
* `loadDialogFromMap(String fileName, Map<String, Object> map)` - loads a dialog from the map.
* `loadQuestFromMap(String fileName, Map<String, Object> map)` - loads a quest from the map.
* `loadNPCFromMap(String fileName, Map<String, Object> map)` - loads a NPC from the map.