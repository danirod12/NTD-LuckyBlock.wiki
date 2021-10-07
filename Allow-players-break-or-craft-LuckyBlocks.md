My plugin requers players to have special permissions to break or craft LuckyBlocks.
But dont worry. This topic will explain how you can grant these permissions to playes.

*You need a permission plugin like [PermissionsEx](https://dev.bukkit.org/projects/permissionsex) or [LuckPerms](https://luckperms.net/download)*

You can read about granting permission nodes on plugin's pages.

Permission nodes for **LuckyBlock NTD free/premium**:
* Break LuckyBlock permission - `luckyblock.break.color` (Example: `luckyblock.break.yellow`) or `luckyblock.break.*` for all colors
* Craft permissions - `luckyblock.craft.color` (Example: `luckyblock.craft.blue`) for crafting (8 gold ingots & dye) and `luckyblock.dye.color` (Example: `luckyblock.dye.red`) for coloring (LuckyBlock & dye)
* Commands permissions:
  * `luckyblock.*` - all commands
  * `luckyblock.use` - must be provided for any command
  * `luckyblock.checkforupdates` - check for updates
  * `luckyblock.support` - support
  * `luckyblock.get` - get
  * `luckyblock.reload` - reload
  * `luckyblock.give` - give
  * `luckyblock.lsit` - list
  * `luckyblock.gui` - gui
  * `luckyblock.gui.get` - get gui

LuckPerms permission granting example for breaking pink luckyblock: `/lp group default permission set luckyblock.break.pink`
