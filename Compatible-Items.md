In config\Mine and Slash\compatible_items folder you can add as many files as you want for these compatible item configs, as long as they are correctly done, they will get added and there will be a message in your log file confirming it. 

If yours aren't getting added, check these things first:

1) Google json validator and copy paste the file text, check for errors. Or just go here https://jsonformatter.curiousconcept.com/
2) If there aren't any errors, make sure you actually have compatible items enabled in the common config.

Note, configs use gson, which means any wrong keys just don't do anything. So make sure in game that things work, especially if it's an old config, some names might have changed.

The folder comes with a file inside, CompatibleItems.txt. This file contains nearly all my mod's items as compatible ones. This is more than enough for an example, but if you need more you can always come to [[our discord]](https://discord.gg/3n9KSy) to see what others made.

I'll explain a few of the more confusing ones:
* itemType is self explainatory, but if you don't know all the types, they are in config\Mine and Slash\tutorials folder
* uniqueItemWeight, normalItemWeight and runedItemWeight are chances for the item to become either type. The larger the number compared to other options, the more likely it is.
* statsAddedOnlyOnDrop, means crafting or getting the item in any way besides loot drops controlled by my mod doesn't give the item stats. This can be used if you don't want craftable items to ruin the mob killing loot fest mod vibe.
* randomUniqueUpToTier and uniqueIsRandom are used only item can become unique. If uniqueIsRandom is true, then randomUniqueUpToTier is used to get uniques from a pool of that tier or less and choose a random one. 
* uniqueId is used if the item is unique and if uniqueIsRandom is false.
* levelVariance. Compatible items are made according to player level, so level variance is the only way i can add some randomness to the levels. It gives more or less up to that much lvls.
* dropWeight is used if dropsAsLoot is true. 
* minRarity and maxRarity are good ways to set boundaries for the power of the item. This only affects normal and runed items, not uniques.
* isSalvagable if false means you can't salvage it at the salvage station, and get materials and loot from it. This is needed if you say make a wooden sword compatible item, have automatic wood farm with say bonsai trees and automatic crafting with AE2. That means infinite resources from salvaging. If that's your thing you can allow it though.
