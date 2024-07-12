If you just downloaded the plugin and wants to quickly get started follow next steps:

1)Install plugin by dropping PvPZones.jar in plugins folder and restart server
>make sure you have ItemsAdder and WorldGuard installed (required) <br />

2)Create dedicated PVP world (recommended)
>you can use plugins such an Multiverse-core or just use world_nether `or normal world if you running lobby server` <br />

3)Create PVP area using WorldGuard plugin(select edges and /rg claim pvp-zone). When player enters that region he will obtain kit.<br />
4)Specify permissions for kits<br />
4.1)Add a group permission to a player `pvpzones.group.pvpOnIronArmor` where pvpOnIronArmor is a default kit in section `Set-of-items-Groups` in config.yml<br />
4.2)Add a permission to each item in that kit (Explanation why its work like that will be in Skins Page)<br />
Just add a permissions <br />
```
pvpzones.wear.MyCustomSwordSkins.DefaultSword
pvpzones.wear.CustomHats.CustomHats
pvpzones.wear.CustomChestPlates.DefaultChest
pvpzones.wear.CustomLeggings.DefaultLegs
pvpzones.wear.CustomBoots.DefaultBoots 
```
4.3)
