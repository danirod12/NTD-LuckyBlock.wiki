## Content
* [Check build version](https://github.com/Official-DenBeKKer/ntdluckyblock/wiki/Developer-API#getting-started)
* [LuckyBlockTypes](https://github.com/Official-DenBeKKer/ntdluckyblock/wiki/Developer-API#luckyblocktypes)
* [Main API factory](https://github.com/Official-DenBeKKer/ntdluckyblock/wiki/Developer-API#luckyblockapi)
* [LuckyDrop](https://github.com/Official-DenBeKKer/ntdluckyblock/wiki/Developer-API#luckyblockapi)
* LuckyBlockBreakEvent

## Check plugin version

I change the API sometimes. Last big update was at **2.1.0 version**, _build 35_.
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
You can create your own `LuckyDrop` by `implementing LuckyDrop`. I will show example (Send custom message to player when he break block and do nothing if block were broken not by player. We will add this feature to ORANGE block)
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



