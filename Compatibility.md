### 1.12.2
To add support to your mod using the Mine and Slash API, simply create a new class and call the MineAndSlashAPI.

EX:
`MineAndSlashAPI.addCompatibleItem("modid:theitem", new ConfigItem().setType(new Staff()));`

The above example would add your item as a Staff type. You can see all the ConfigItem settings you can set [HERE](https://github.com/RobertSkalko/Mine-and-Slash/blob/master/src/main/java/com/robertx22/config/non_mine_items/ConfigItem.java). 

All the valid gear types can be found below:

<details><summary>Gear Types</summary>

* Boots

* Pants

* Helmet

* Chest

* Ring

* Sword

* Necklace

* Bracelet

* Bow

* Charm

* Hammer

* Staff

* Axe

* Shield
</details>

### 1.14.4
To add support to your mod using the Mine and Slash API, simply create a new class and call the MineAndSlashAPI.

EX:
`MineAndSlashAPI.addCompatibleItem("modid:theitem", new ConfigItem().setType(Staff.INSTANCE));`

The above example would add your item as a Staff type. You can see all the ConfigItem settings you can set [HERE](https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/java/com/robertx22/mine_and_slash/config/compatible_items/ConfigItem.java). 

All the valid gear types can be found below:

<details><summary>Gear Types</summary>

* LeatherChest

* LeatherHelmet

* LeatherPants

* LeatherBoots

* ClothChest

* ClothHelmet

* ClothPants

* ClothBoots

* PlateBoots

* PlatePants

* PlateHelmet

* PlateChest

* Shield

* Torch

* Ring

* Necklace

* Bracelet

* Charm

* Bow

* Hammer

* Staff

* Axe

* CrossBow

* Wand

* Sword
</details>