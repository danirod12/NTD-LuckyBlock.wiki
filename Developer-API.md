## Content
* Check build version
* LuckyBlockTypes
* Main API factory
* LuckyBlockBreakEvent

## Getting started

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
* `void addLuckyDrop(LuckyBlockType type, LuckyDrop drop) throws LuckyBlockNotLoadedException` - Add custom `LuckyDrop` to `LuckyBlock` by type **[Since 2.1.2]**
* `void addLuckyDrop(LuckyBlockType type, Collection<LuckyDrop> drop) throws LuckyBlockNotLoadedException` - Add custom <`LuckyDrop`> to `LuckyBlock` **[Since 2.1.2]**
* `void placeLuckyBlock(Block b, LuckyBlockType type) throws LuckyBlockNotLoadedException` - Place LuckyBlock at block by type **[Since 1.1]**
* `boolean isLuckyBlock(Block b)` - Check if target block is LuckyBlock. **If luckyblock not loaded, but placed this will return true [Since 1.1]**


