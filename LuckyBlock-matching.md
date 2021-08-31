# Since 2.2.8 matching method were changed.

### Old comparison logic -> If name of placing LuckyBlock matches with origin name, then it is a luckyblock
### New comparison logic based on your config options
* place.verify-name -> If name of placing LuckyBlock matches with origin name, then it is a luckyblock
* place.vetify-UUID -> If UUID of placing LuckyBlock matches with origin UUID, then it is a luckyblock
* both enabled -> If name and UUID of placing LuckyBlock matches with origin name and UUID, then it is a luckyblock

Some LuckyBlocks (That were generated not by LuckyBlock#getSkull()) method) may wont work. To fix this issue use command perform command `/ntdluckyblock iteminfo` and check if UUID and name matches with origin. Ideally, you should get two matches - name matches and UUID matches. If one of them missing, disable it in config. It will fix LuckyBlock's

**Note** that it is not recommended. Consider the ability to break all existing luckyblocks (That were generated not by LuckyBlock#getSkull()) and enable both check methods.

If you are getting join message that inform you about this update, just reload or restart server and message wont appear anymore.

# How i can check LuckyBlock using API?

Use `LuckyBlockAPI#isLuckyBlock(ItemStack item, boolean checkName, boolean checkUUID)` method

To get `LuckyBlockType` from `ItemStack` use `LuckyBlockAPI#getLuckyBlock(ItemStack item, boolean checkName, boolean checkUUID)`. (Returns null if not matches with any LuckyBlock)