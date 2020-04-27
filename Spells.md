1.12. only, if anyone wants you can re-do this for 1.15

## The wizard's dream
Spell books are items with an active skill that require mana to cast. After a slight delay, holding right-click will cast the spell stored in the book, dealing elemental damage according to the spell element.

### Extra element damage ![img][pXt] ![img][fXt] ![img][wXt] ![img][lXt]
Increases elemental damage of the caster.  
Cast time = 1s.
1. Provides around 45 seconds of buff duration.
2. Has a base value that is always added to consequent damage.
3. Has a percentage scaling value that increases with the player elemental damage.

### Instant heal ![img][nHe]  
Restores the health of the caster instantly.  
Cast time = 0.5s.
1. The heal amount scales with the casters max health plus a base value.

### Regenerate ![img][nRg]  
Restores the health of the caster over time.  
Cast time = 1s.
1. Buff lasts for 20 seconds.
2. Every 2 seconds heals by a scaling factor of the casters health regeneration rate plus the base value.

### Elemental bolts ![img][pBo] ![img][fBo] ![img][wBo] ![img][lBo]  
Shoots an elemental projectile that damages the first target hit.  
Cast time = 0.5s.
1. Damage is scaled by casters elemental damage plus the base value.

### Elemental nova ![img][pNv] ![img][fNv] ![img][wNv] ![img][lNv]
Deals damage in an area around the caster.  
Cast time = 0.5s.
1. Damages all enemy units in a 5x5 square centered on caster. 
2. Damage is scaled by casters elemental resistance plus the base value.

### Elemental explosion ![img][pEx] ![img][fEx] ![img][wEx] ![img][lEx]
Casts a projectile that explodes on contact.  
Cast time = 0.75s.
1. Damages all units in a 3x3 sphere centered on impact point.
2. damage is scaled by casters elemental damage plus the base value.

### Elemental Bomb projectile ![img][pBm] ![img][fBm] ![img][wBm] ![img][lBm]
Casts a projectile that explodes after some time.  
Cast time = 1s.
1. Damages all units in a 4x4 sphere centered on the projectile.
2. Damage is scaled by casters elemental damage plus the base value.


[pXt]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/extra_venom_dmg.png
[fXt]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/extra_flame_dmg.png
[wXt]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/extra_frost_dmg.png
[lXt]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/extra_lightning_dmg.png

[nHe]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_instantheal.png
[nRg]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_self_regen.png

[pBo]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_acidbolt.png
[fBo]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_firebolt.png
[wBo]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_frostbolt.png
[lBo]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_thunderbolt.png

[pNv]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_poison_nova.png
[fNv]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_fire_nova.png
[wNv]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_frost_nova.png
[lNv]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_thunder_nova.png

[pEx]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_acidexplosion.png
[fEx]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_flameexplosion.png
[wEx]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_frostexplosion.png
[lEx]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_lightningexplosion.png

[pBm]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_acid_bomb.png
[fBm]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_fire_bomb.png
[wBm]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_ice_bomb.png
[lBm]: https://github.com/RobertSkalko/Mine-and-Slash/blob/1.14.4/src/main/resources/assets/mmorpg/textures/items/spells/spell_thunder_bomb.png