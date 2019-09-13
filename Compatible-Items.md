In config\Mine and Slash\compatible_items folder you can add as many files as you want for these compatible item configs, as long as they are correctly done, they will get added and there will be a message in your log file confirming it. 

If yours aren't getting added, check these things first:

1) Google json validator and copy paste the file text, check for errors. Or just go here https://jsonformatter.curiousconcept.com/
2) If there aren't any errors, make sure you actually have compatible items enabled in the common config.

Note, configs use gson, which means any wrong keys just don't do anything. So make sure in game that things work, especially if it's an old config, some names might have changed.

The folder comes with a file inside, CompatibleItems.txt. This file contains nearly all my mod's items as compatible ones. This is more than enough for an example, but if you need more you can always come to [[our discord]](https://discord.gg/3n9KSy) to see what others made.

Explanation of the structure within these configs:
```##  This section should remain unchanged for the file to funtion properly.
{
  "ConfigType": "compatible_items",
  "version": "1.3",
  "enabled": true,
  "map": {

##  Entries for each item you're adding compatibility for start with "modID:itemName".  F3+H in game to show Advanced ToolTips is a good method for finding this information.
    "minecraft:stone_axe": {

##  This is the M&S Item type this item should be treated as.  This setting determines the 'Activation'/'Attack' and Energy Cost.  A full list of these can be found in ..config/Mine and Slash/tutorials/GearTypeGUIDS-TUTORIAL.txt.
      "itemType": "Axe",

##  Pretty Simple. Suggested to set for false for anything that can be crafted, especially low-tier (wooden/stone) gear, for balance purposes
      "isSalvagable": false,

##  Weight value used to determine if this item is *the loot drop* for a weighted roll
      "dropWeight": 1000,

##  These values combine to form a pool of relative chance based on their weight.  (ex - Unique 0.1%, Runed 25%, Normal 74.9%)
      "uniqueItemWeight": 1,
      "normalItemWeight": 749,
      "runedItemWeight": 250,

##  If the Uniques for this item are Random, Max: 10
      "randomUniqueUpToTier": 0,

##  Common 0, Uncommon 1, Rare 2, Epic 3, Legendary 4, Mythic 5 - MUST BE maxRarity => minRarity
      "minRarity": 0,
      "maxRarity": 1,

##  How far from the Players Current Level this item can generate it's level, IF the player is within the minLevel/maxLevel range. If players level is outside this range, the nearest of min/max is used as baseline, then variance.
      "levelVariance": 2,

##  Which specific Unique this item should generate as. [CURRENTLY Unsure of any listing of values]
      "uniqueId": "",

##  Wether uniques are random or not
      "uniqueIsRandom": false,

##  The level range that the items will have if craftable. IF dropsAsLoot=TRUE, also determines levels of mobs that will drop it.
      "minLevel": 1,
      "maxLevel": 100,

##  Should this Drop as loot? IF it does, does it only acquire Stats when it does so?   These settings combined, can make crafted versions still have no stats. 
      "statsAddedOnlyOnDrop": true,
      "dropsAsLoot": true
	  },
    "minecraft:stone_axe": {
	--Entries as above, clipped for example--
    }
  },
  "list": []
}```