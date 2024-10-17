Thats simple explanation. For full-guide please follow [PvPZones-Skins](https://github.com/MrDarkiMCReal/PvPZones/wiki/Skins)

Player will obtain set of items contains in `Set-of-items-Groups` <br />
For example we have 2 groups by default its `pvpOnIronArmor` and `pvpOnMythicItems`
```
Set-of-items-Groups:
  pvpOnIronArmor:
    - MyCustomSwordSkins
    - CustomHats
    - CustomChestPlates
    - CustomLeggings
    - CustomBoots
  pvpOnMythicItems:
    - MythicSwordSkins
    - MythicHats
    - MythicChestPlates
    - MythicLeggings
    - MythicBoots
```
Player can have only 1 group. otherwise player will recieve every item from every group.
You can set player's group using command <br />
`/pvz setgroup <playername> <group>`<br />
`for example /pvz setgroup MrDarkiMC pvpOnIronArmor`<br />
From this moment player will obtain all the items that contains in pvpOnIronArmor group

But you also have to specify witch item of item-list player will obtain using command.<br />
`/pvz setitem <player> <itemgroup> <item>`<br />
`for example /pvz setitem MrDarkiMC MyCustomSwordSkins DefaultSword`<br />

```
Single-Item-Groups:
  MyCustomSwordSkins:
    DefaultSword: IRON_SWORD 1 type:0 modeldata:0
    KatanaSword: IRON_SWORD 1 type:0 modeldata:12345
  CustomHats:
    DefaultHat: AIR 1 type:39
    SamuraiHat: IRON_HELMET 1 type:39 modeldata:12345
```

Enchantments: <br />
You can add enchantments just placing them in line of an item. for example:
```
  MyCustomSwordSkins:
    DefaultSword: IRON_SWORD 1 type:0 modeldata:0 sharpness:5
```
You are able to pick enchantments from spigot WIKI to apply enchantments correctly
https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html