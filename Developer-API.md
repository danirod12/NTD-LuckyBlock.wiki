## Content
* [Check build version](https://github.com/danirod12/ntdluckyblock/wiki/Developer-API#getting-started)
* [LuckyBlockTypes](https://github.com/danirod12/ntdluckyblock/wiki/Developer-API#luckyblocktypes)
* [Main API factory](https://github.com/danirod12/ntdluckyblock/wiki/Developer-API#luckyblockapi)
* [LuckyDrop](https://github.com/danirod12/ntdluckyblock/wiki/Developer-API#luckydrop)
* [LuckyBlockBreakEvent](https://github.com/danirod12/ntdluckyblock/wiki/Developer-API#luckyblockbreakevent)
* [LuckyBlockPlaceEvent](https://github.com/danirod12/ntdluckyblock/wiki/Developer-API#luckyblockplaceevent)

## Check plugin version

I change the API sometimes. Last big update was at **2.4.3 version**, _build 68_.

So i suggest you to check plugin build before make your plugin that use my API.
You can get build number from main class `me.DenBeKKer.ntdLuckyBlock.LBMain`, import it.

Example:
```
if(LBMain.getBuild() < 68) {
   getLogger().log(Level.SEVERE, "You must use plugin version 2.4.3 (build 68) or higher");
   Bukkit.getPluginManager().disablePlugin(this);
   return;
}
```
Some updates examples (VERSION - BUILD) -> [click me](https://www.spigotmc.org/resources/luckyblock-ntd-1-8-1-16-api.92026/updates)

Some buils were broken due to which I didn't release them
You can check versions popularity [here, click](https://bstats.org/plugin/bukkit/ntdLuckyBlock/11218#pluginVersion)

## LuckyBlockTypes
My plugin have enum `me.DenBeKKer.ntdLuckyBlock.LBMain.LuckyBlockType` with colors (`BLACK`, `BLUE`, `BROWN`, `CYAN`, `GRAY`, `GREEN`, `LIGHT_BLUE`, `LIGHT_GRAY`, `LIME`, `MAGENTA`, `ORANGE`, `PINK`, `PURPLE`, `RED`, `WHITE`, `YELLOW`, `TINTED`, `ICED`).
You can use some static methods: `LuckyBlockType.enabled()` will return Set<LuckyBlockType> with loaded luckyblock types and `LuckyBlockType.map()` will return loaded luckyblock types with luckyblocks HashMap<LuckyBlockType, LuckyBlock>.

You can check if LuckyBlock loaded using
```
if(LuckyBlockType.COLOR.isLoaded()) {
   // So luckyblock COLOR loaded
}
```
* Force load it - `LuckyBlockType.COLOR.load()`
* Get luckyblock skull UUID - `LuckyBlockType.COLOR.getUUID()`
* Get custom name - `LuckyBlockType.getCustomName()`
* Get default texture - `LuckyBlockType.getTexture()`
* Get glass item - `LuckyBlockType.getItem()`
* Parse LuckyBlockType - LuckyBlockType.parse(String name / UUID uuid / ColorData data)
* Get DyeColor of luckyblock - `LuckyBlockType.asDye()` (Deprecated since 2.4.1)
* Get ColorData of luckyblock - `LuckyBlockType.asColorData()` (Since 2.4.1)
### **All methods may be missed on older versions, check manually**

## LuckyBlockAPI
My main API factory take place at `me.DenBeKKer.ntdLuckyBlock.api.LuckyBlockAPI` methods (Description is presented in class):

https://github.com/danirod12/NTD-LuckyBlock/blob/main/me/DenBeKKer/ntdLuckyBlock/api/LuckyBlockAPI.java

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

* Also you can use build in classes for creating luckydrop (`CommandDrop`, `ConsoleDrop`, `EntityDrop`, `ItemDrop`, `LuckyItemDrop`, `MessageDrop`, `DiamondColumnSpecial`, `LightningSpecial`, `PigSpecial`, `WaterBucketSpecial` and other). They are presented at `me.DenBeKKer.ntdLuckyBlock.variables.drop` and `me.DenBeKKer.ntdLuckyBlock.variables.drop.special`.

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
* `getBlock()` - will return `Block` that was broken
* `isTargetable()` - **[Important]** check if block was broken by player. So if this return _false_, `getPlayer()` will return _null_
* `getPlayer()` - get target
* `getLuckyBlock()` - get `LuckyBlock` class (Maybe you can compare it with `LuckyBlockType.COLOR.get()` using _equals_)
* `setIgnoreCancelled()` - ignore cancelling
* `isCancelled()` - check if event were cancelled or ignored by cancelling
* `setCancelled()` - cancel event. You must provide boolean value. TRUE - cancelled

## LuckyBlockPlaceEvent
My plugin have custom event `me.DenBeKKer.ntdLuckyBlock.api.LuckyBlockPlaceEvent` with some methods:
* `getBlock()` - will return `Block` that was placed
* `getPlayer()` - get target
* `getLuckyBlockType()` - get `LuckyBlockType` enum was placed
* `getLuckyBlock()` - get `LuckyBlock` class (`#getLuckyBlockType#get`)