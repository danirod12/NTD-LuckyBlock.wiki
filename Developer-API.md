## Content
* [Check build version](https://github.com/danirod12/ntdluckyblock/wiki/Developer-API#getting-started)
* [LuckyBlockTypes](https://github.com/danirod12/ntdluckyblock/wiki/Developer-API#luckyblocktypes)
* [Main API factory](https://github.com/danirod12/ntdluckyblock/wiki/Developer-API#luckyblockapi)
* [LuckyDrop](https://github.com/danirod12/ntdluckyblock/wiki/Developer-API#luckydrop)
* [LuckyBlockBreakEvent](https://github.com/danirod12/ntdluckyblock/wiki/Developer-API#luckyblockbreakevent)

## Check plugin version

I change the API sometimes. Last big update was at **2.3.0 version**, _build 55_.
This wiki page is made for **2.1.0 version**, _build 35_. (In fact for free version there is no big changes, some methods marked as deprecated. But premium version is required a new API usage)

So i suggest you to check plugin build before make your plugin that use my API.
You can get build number from main class `me.DenBeKKer.ntdLuckyBlock.LBMain`, import it.

Example:
```
if(LBMain.getBuild() < 35) {
   getLogger().log(Level.SEVERE, "You must use plugin version 2.1.0 (build 35) or higher");
   Bukkit.getPluginManager().disablePlugin(this);
   return;
}
```
Some updates examples (VERSION - BUILD):
* 1.1 - 8
* 1.2 - 13
* 1.[3-5] - [16-18]
* 1.[6-9] - [24-27]
* 2.0.[0-2] - [28-30]
* 2.0.[3-4] - [32-33]
* 2.1.0 - 35
* 2.1.1 - 36
* Other - [click me](https://www.spigotmc.org/resources/luckyblock-ntd-1-8-1-16-api.92026/updates)

Some buils were broken due to which I didn't release them
You can check versions popularity [here, click](https://bstats.org/plugin/bukkit/ntdLuckyBlock/11218#pluginVersion)

## LuckyBlockTypes
My plugin have enum `me.DenBeKKer.ntdLuckyBlock.LBMain.LuckyBlockType` with colors (`BLACK`, `BLUE`, `BROWN`, `CYAN`, `GRAY`, `GREEN`, `LIGHT_BLUE`, `LIGHT_GRAY`, `LIME`, `MAGENTA`, `ORANGE`, `PINK`, `PURPLE`, `RED`, `WHITE`, `YELLOW`).
You can use some static methods: `LuckyBlockType.list()` will return Set<LuckyBlockType> with loaded luckyblock types and `LuckyBlockType.map()` will return loaded luckyblock types with luckyblocks HashMap<LuckyBlockType, LuckyBlock>.

You can check if LuckyBlock loaded using
```
if(LuckyBlockType.COLOR.get() != null) {
   // So luckyblock COLOR loaded
}
```
* Force load it - `LuckyBlockType.COLOR.load()`
* Get luckyblock skull UUID - `LuckyBlockType.COLOR.getUUID()`
* Get custom name - `LuckyBlockType.getCustomName()`
* Get default texture - `LuckyBlockType.getTexture()`
* Get glass item - `LuckyBlockType.getItem()`
* Get DyeColor of luckyblock - `LuckyBlockType.asDye()`

## LuckyBlockAPI
My main API factory take place at `me.DenBeKKer.ntdLuckyBlock.api.LuckyBlockAPI` and have next methods:
* `LuckyDrop loadDrop(String)` - System method for loading `LuckyDrop` from config string **[Since 2.1.0]**
* _@Deprecated_ `LuckyItem loadItem(String)` - System method for loading `LuckyItem` from config string **[Until 2.1.0]**
* `void addLuckyDrop(LuckyBlockType, LuckyDrop) throws LuckyBlockNotLoadedException` - Add custom `LuckyDrop` to `LuckyBlock` by type **[Since 2.1.2]**
* `void addLuckyDrop(LuckyBlockType, Collection<LuckyDrop>) throws LuckyBlockNotLoadedException` - Add custom <`LuckyDrop`> to `LuckyBlock` **[Since 2.1.2]**
* `void placeLuckyBlock(Block, LuckyBlockType) throws LuckyBlockNotLoadedException` - Place LuckyBlock at block by type
* `boolean isLuckyBlock(Block)` - Check if target block is LuckyBlock. **If luckyblock not loaded, but placed this will return true**
* `void breakLuckyBlock0(Block, boolean)` - Break LuckyBlock, but not by player. Boolean param will prevent this action from cancelling
* `void breakLuckyBlock(Block, Player, boolean, boolean)` - Break LuckyBlock by player, first boolean param false will break LuckyBlock without dropping luckyitems or performing any action (So you can use breakLuckyBlock(Block, null, false, true) for removeing LuckyBlock without drop) and second boolean param will prevent this action from cancelling

## LuckyDrop
* You can create your own `LuckyDrop` by `implementing LuckyDrop`. I will show example (Send custom message to player when he break block and do nothing if block were broken not by player. We will add this feature to ORANGE block)

One item:
```
try {
   LuckyBlockAPI.addLuckyDrop(LuckyBlockType.ORANGE, new LuckyDrop() {
      
      @Override
      public void execute(Block b, Player target) {
         target.sendMessage("Hello! This is an example of using my API!");
      }
      
      @Override
      public void execute(Block b) { return; } // Block were broken not by player
      
   });
} catch(LuckyBlockNotLoadedException e) {
   // LuckyBlock wasnt loaded
}
```

Multiply items (We will place bedrock and send message):
```
try {
   LuckyBlockAPI.addLuckyDrop(LuckyBlockType.ORANGE, Arrays.asList(new LuckyDrop() {
      
      @Override
      public void execute(Block b, Player target) {
         target.sendMessage("Hello! This is an example of using my API!");
      }
      
      @Override
      public void execute(Block b) { return; } // Block were broken not by player
      
   }, new LuckyDrop() {
      
      @Override
      public void execute(Block b, Player target) {
         b.setType(Material.BEDROCK);
      }
      
      @Override
      public void execute(Block b) { return; } // Block were broken not by player
      
   }));
} catch(LuckyBlockNotLoadedException e) {
   // LuckyBlock wasnt loaded
}
```

* Also you can use build in classes for creating luckydrop (`CommandDrop`, `ConsoleDrop`, `EntityDrop`, `ItemDrop`, `LuckyItemDrop`, `MessageDrop`, `DiamondColumnSpecial`, `LightningSpecial`, `PigSpecial`, `WaterBucketSpecial` and other). They take place at `me.DenBeKKer.ntdLuckyBlock.variables.drop` and `me.DenBeKKer.ntdLuckyBlock.variables.drop.special`.

Example using build in classes:
```
LuckyDrop drop1 = new  MessageDrop("Hey, %player%, you are the best!");
LuckyDrop drop2 = new  WaterBucketSpecial(56); // Height here
```


* Using `LuckyDrop` instance for your own drop _class_. Example (Legal `MessageDrop` class):
```
package me.DenBeKKer.ntdLuckyBlock.variables.drop;

import org.bukkit.block.Block;
import org.bukkit.entity.Player;

import me.DenBeKKer.ntdLuckyBlock.variables.LuckyDrop;

public class MessageDrop implements LuckyDrop {
   
   private String cmd;
   
   public MessageDrop(String message) {
      this.cmd = message.replace("&", "\u00a7");
   }
   
   @Override
   public void execute(Block b, Player target) {
      target.sendMessage(cmd.replace("%player%", target.getName()));
   }
   
   @Override
   public void execute(Block b) { return; }
   
}
```

## LuckyBlockBreakEvent
My plugin have custom event `me.DenBeKKer.ntdLuckyBlock.api.LuckyBlockBreakEvent` with some methods:
* `getBlock()` - will return `Block` that were broken
* `isTargetable()` - **[Important]** check if block were broken by player. So if this return _false_, `getPlayer()` will return _null_
* `getPlayer()` - get target
* `getLuckyBlock()` - get `LuckyBlock` class (Maybe you can compare it with `LuckyBlockType.COLOR.get()` using _equals_)
* `setIgnoreCancelled()` - ignore cancelling
* `isCancelled()` - check if event were cancelled or ignored by cancelling
* `setCancelled()` - cancel event. You must provide boolean value. TRUE - cancelled