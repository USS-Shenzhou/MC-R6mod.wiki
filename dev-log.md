Start from 2020/8/30

0.1.0.dev1:

Before 2020/8/30:

* Added _Barricade_ item&block, whose HardnessAndResistance is 0.3&0.5, CANNOT be placed to up/down (only N/S/W/E). Auto-varying states (bottom/top,window/door).

* Added _IronBlock_ item&block, for map-making. HardnessAndResistance is 30&6.

2020/8/30:
* Added _Impact Grenade_ item&entity, the original ExplosionRadius of _Impact Grenade_ is 1.3, when impacting a planks enhanced to 1.36 to get a bigger possibility of breaking planks.

* Made separated BarricadeItem.java and added a CD of 50 ticks (2.5s) in survival mode.
    
2020/8/31:
* Added _Nitro Cell_ item&entity, the ExplosionRadius is 2.2, which is not enough for a ceiling kill, **needing advanced special judgement in the future**.

* Added _Nitro Cell Exploder_, the NOKIA (XD), max effective distance is 50m.

2020/9/1:
* _Nitro Cell Exploder_ model improved.

* _Nitro Cell_'s throwing speed reduced from 1.0 to 0.39. It should be heavy!

* Fixed a _Barricade_ bug. now it will not replace the floor incorrectly. XD

2020/9/2-2020/9/4:

* _Impact Grenade_'s planks_breaking ExplosionRadius reduced from 1.36 to 1.32.

* Added _Reinforcement_ item&block&tileentity, which can reinforce a 1x3 or 1x2 wall, depending on if it has been placed on/1m above the ground. Its HardnessAndResistance is (40.0,7.0), and needs 96 ticks to completely deploy. Only can reinforce the block whose Resistance is lower than Terracotta(4.2).

* Added _Black Mirror_ item&block&entity! The FIRST equipment! After click your right mouse buttom, the left-part will be placed, then the whole progress(place the right-part -> push into the wall) will finish automatically. Only can deploy on the block whose Resistance is lower than Terracotta(4.2). Only can be placed if the right-part's position is clear(or a _Reinforcement_).

2020/9/6:

* 0.1.0.dev2 released! Check it on [CurseForge](https://www.curseforge.com/minecraft/mc-mods/rainbow6) !

* Some bug fixed! Now you (probably) can run this mod on a server!

2020/9/9:
* lots of bug fixed! XD

* basic IFF system(server thread) finished!