If you just downloaded the plugin and wants to quickly get started follow next steps:

1)Install plugin by dropping PvPZones.jar in plugins folder and restart server
>make sure you have ItemsAdder and WorldGuard installed (required) <br />

2)Create dedicated PVP world (recommended)
>you can use plugins such an Multiverse-core or just use world_nether `or normal world if you running lobby server` <br />

3)Create PVP area using WorldGuard plugin(select edges and /rg claim pvp-zone). When player enters that region he will obtain kit.<br />
4)Specify permissions for kits<br />
* Add a group permission to a player `pvpzones.group.pvpOnIronArmor` where pvpOnIronArmor is a default kit in section `Set-of-items-Groups` in config.yml<br />
* You can do it using command
```
/pvz setgroup <player> <group>
/pvz setgroup MrDarkiMC MyCustomSwordSkins pvpOnIronArmor
```
* Add a permission to each item in that kit (Explanation why its work like that will be in Skins Page)<br />

Just add a permissions <br />
```
pvpzones.wear.MyCustomSwordSkins.DefaultSword
pvpzones.wear.CustomHats.CustomHats
pvpzones.wear.CustomChestPlates.DefaultChest
pvpzones.wear.CustomLeggings.DefaultLegs
pvpzones.wear.CustomBoots.DefaultBoots 
```
* You can do it using command
```
/pvz setitem <player> <itemgroup> <item>
/pvz setitem MrDarkiMC MyCustomSwordSkins DefaultSword
```

5)Set respawning point (Actually not nessasary) using command <br />
`/pvz setspawn` <br />
This command set the world x y z yaw pitch location to spawn so when player died he will be instantly respawn to this coordinates

6)Open config.yml and set `WorldGuard regionToEquip: "pvp-arena"` name of your pvp region

From this time you have all done with setups. Players with permissions will obtain items from kits and everything going to work.

Make sure everything is working only in world you set in file config.yml in section Location world
Or in the world where you type command /pvz setspawn

