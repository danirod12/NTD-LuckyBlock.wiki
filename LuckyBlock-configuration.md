## Content
* [LuckyBlock custom texture](https://github.com/danirod12/NTD-LuckyBlock/wiki/LuckyBlock-configuration#luckyblock-custom-texture)
* [LuckyBlock custom name & lore](https://github.com/danirod12/NTD-LuckyBlock/wiki/LuckyBlock-configuration#luckyblock-custom-name-and-lore)
* [LuckyBlock's shop & options](https://github.com/danirod12/NTD-LuckyBlock/wiki/LuckyBlock-configuration#luckyblock-shop-and-options)
* [LuckyBlock animation](https://github.com/danirod12/NTD-LuckyBlock/wiki/LuckyBlock-configuration#luckyblock-animation)
* [LuckyBlock drop format](https://github.com/danirod12/NTD-LuckyBlock/wiki/LuckyBlock-configuration#luckyblock-drop-format)
* [LuckyDrop types](https://github.com/danirod12/NTD-LuckyBlock/wiki/LuckyBlock-configuration#luckydrop-types)

## LuckyBlock custom texture
You can set custom texture for my luckyblocks. By default luckyblocks have build-in textures that can be found [here](https://minecraft-heads.com/custom-heads/search?searchword=Lucky&author=Danirod_Gaming)

Texture format is unique id from skull url (Example: `8534b17d2d3b5a64c57f5f080dd777945761d9f71d82e8f599f242976e4d0c05`). You can find it at the bottom of the heads page at [minecraft-heads.com](minecraft-heads.com)

## LuckyBlock custom name and lore
* You can set custom name (Item name) for my luckyblocks. By default it is `&<color_code><COLOR_NAME> LuckyBlock`.

Enter new name to `name` field like `name: "&4My cool luckyblock name"`. You can use same names to all luckyblocks _(Since 1.3)_. You can use colors with `&` symbol

* You can also change custom system name (Will be used as a color for give commands and more). 

Enter new name to `custom_name` field like `custom_name: "YELLOW"` _(Since 1.3)_. My suggestion - no colors.

* You can change lore. Enter new lore to `lore` field. Like:
```
lore:
- "&7Place me :D"
- "&7A am a luckyblock &6^_^"
```

## LuckyBlock shop and options
You can buy luckyblocks using command `/ntdluckyblock gui shop`. Setup:
* You can toggle luckyblocks from shop by setting `shop: false`.
* You can toggle luckyblock cost by setting `price: <amount>` (Example: `price: 250`)
* You can disable economy per luckyblock by `eco: false`. LuckyBlock will become available for free

## LuckyBlock animation
You can disable breaking animation with `animation: false`. Also you can change animation type with `animation_type: <type>`. Example `animation_type: "MOBSPAWNER_FLAMES"`. You can find all supported animations [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Effect.html)

## LuckyBlock drop format
You can add as many as you want. All LuckyDrops splited with unique names. If you want add new LuckyDrop you must add new field `drop.number` and describe LuckyDrop using string list. Example:
```
drop:
  `0`:
  - description
  - description...
  `1`:
  - description
  ...
```

You can find available descriptions at LuckyDrop types section. But before reading it you must familiarize with my arguments designations.

I will use [] for required arguments and <> for not required arguments. I will use <<>> for unlimited/a large number of not required arguments.

LuckyDrop format will represent `TYPE : [argument] : <argument> : <<arguments>>`
All arguments will be splited with ` : ` (With two spaces)

## LuckyDrop types
The main logic part that you must understand. My plugin have 7 luckydrop types + 4 special drop types
### CommandDrop (`COMMAND`)
* Arguments map: `[command]`
* Description example: `"COMMAND : say Hello %player%!"`
* Additional Information: You can use `%player%` placeholder that will return player name if luckyblock broken by player
### ConsoleDrop (`CONSOLE`)
* Arguments map: `[command]`
* Description example: `"CONSOLE : give %player% diamond"`
* Additional Information: You can use `%player%` placeholder that will return player name if luckyblock broken by player
### EntityDrop (`ENTITY`)
* Arguments map: `[entity type] <amount>`
* Description example: `"ENTITY : GHAST"`, `"ENTITY : GHAST : 4"`
* Additional Information: You can find entity types [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)
### ItemDrop (`ITEM`)
* Arguments map: `[material] [amount] [data] <name> <<[enchantment] [level]>>`
* Description example: `"ITEM : IRON_SWORD : 1 : 0"`, `"ITEM : IRON_SWORD : 1 : 0 : Iron sword : DAMAGE_ALL : 2"`
* Additional Information: For 1.8 - 1.12 servers data will change multiblock types (Wool color (Example `WOOL : 1 : 14` - one red wool), stone type) and also tools corruption. For 1.13+ servers you must provide data "0" for all blocks and corruption amount for tools. 
### LuckyItemDrop (`LUCKY_BLOCK_ITEM`)
* Arguments map: `[type] <amount>`
* Description example: `"LUCKY_BLOCK_ITEM : BLUE : 2"`, `"LUCKY_BLOCK_ITEM : BLACK"`
### MessageDrop (`MESSAGE`)
* Arguments map: `[message]`
* Description example: `"MESSAGE : Hello %player%!"`
* Additional Information: You can use `%player%` placeholder that will return player name if luckyblock broken by player
### SchematicDrop (`SCHEMATIC`)
* Arguments map: `[file] [type]`
* Description example: `"SCHEMATIC : bedrock_problem : BLOCK"`, `"SCHEMATIC : cage_lava : PLAYER"`
* Additional Information: Schematic have two types `BLOCK` and `PLAYER`. This is responsible for where the schematic will be inserted.
### SpecialDrop (`SPECIAL`) _Note for API: no class SpecialDrop will be presented. Use TypeSpecial classes_
* Arguments map: `[special type] arguments...?`
* Special types and description for each:
### PigSpecial (`PIG`)
* Special arguments map: `<amount>`
* Description example:  `"SPECIAL : PIG"`, `SPECIAL : PIG : 4`
### WaterBucketSpecial (`WATER_BUCKET`)
* Special arguments map: `<height>`
* Description example:  `"SPECIAL : WATER_BUCKET : 64"`, `"SPECIAL : WATER_BUCKET"`
### LightningSpecial (`LIGHTNING`)
* Special arguments map: `<amount>`
* Description example:  `"SPECIAL : LIGHTNING : 4"`, `"SPECIAL : LIGHTNING"`
### DiamondColumnSpecial (`DIAMOND_COLUMN`)
* Special arguments map> `<<block material>>`
* Description example: `"SPECIAL : DIAMOND_COLUMN : RED_TERRACOTTA : YELLOW_TERRACOTTA : GREEN_TERRACOTTA : LIGHT_BLUE_TERRACOTTA : BLUE_TERRACOTTA : MAGENTA_TERRACOTTA"`





