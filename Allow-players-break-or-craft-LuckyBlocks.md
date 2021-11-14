My plugin requers players to have special permissions to break or craft LuckyBlocks.
But dont worry. This topic will explain how you can grant these permissions to playes.

*You need a permission plugin like [PermissionsEx](https://dev.bukkit.org/projects/permissionsex) or [LuckPerms](https://luckperms.net/download)*

You can read about granting permission nodes on plugin's pages.

Permission nodes for **LuckyBlock NTD free/premium**:
* Break LuckyBlock permission - `luckyblock.break.color` (Example: `luckyblock.break.yellow`) or `luckyblock.break.*` for all colors
* Craft permissions - `luckyblock.craft.color` (Example: `luckyblock.craft.blue`) for crafting (8 gold ingots & dye) and `luckyblock.dye.color` (Example: `luckyblock.dye.red`) for coloring (LuckyBlock & dye)
* Commands permissions:
  * `luckyblock.command.*` - all commands
  * `luckyblock.command.checkforupdates` - check for updates
  * `luckyblock.command.support` - support
  * `luckyblock.command.get` - get (`luckyblock.command.get.color`)
  * `luckyblock.command.reload` - reload
  * `luckyblock.command.give` - give (`luckyblock.command.give.color`)
  * `luckyblock.command.list` - list
  * `luckyblock.command.gui` - gui (`luckyblock.command.gui.give`, `luckyblock.command.gui.edit`)

LuckPerms permission granting example for breaking pink luckyblock: `/lp group default permission set luckyblock.break.pink`
