This plugin allows you to set skins and items from ItemsAdder

So basicly all you have to do to allow player have skin is giving permission to specific item

For example. We want to create a kit with iron sword and diamond chestplate
And we want to give VIP players skins. Here what we can do

1)Create a item list in config.yml in a section called `Single-Item-Groups`
format is `name: <itemID> <amount> <itemSlot> <modeldata>`
For example lets create 2 itemlists in Single-Item-Groups and call them `SwordSkinsForCombatMaster` and `ChestplateSkinsForCombatMaster`
```
Single-Item-Groups:
  SwordSkinsForCombatMaster: #name could be any
    DefaultSword: IRON_SWORD 1 type:0 modeldata:0
    coolLookingSword: IRON_SWORD 1 type:0 modeldata:12345
  ChestplateSkinsForCombatMaster:
    DefaultChestplate: DIAMOND_CHESTPLATE 1 type:38 modeldata:0
    ShinySkin: DIAMOND_CHESTPLATE 1 type:38 modeldata:12345
```
And in each itemlist we have put 2 items called <br /> 
* `DefaultSword and coolLookingSword` for `SwordSkinsForCombatMaster` <br />
* `DefaultChestplate and ShinySkin` for `ChestplateSkinsForCombatMaster`

>We have been created a itemlist. If you set permissions correctly player will obtain only 1 item from list

2) Create a group(kit) in config.yml in a section called `Set-of-items-Groups`
lets say it will be `CombatMaster`
```
Set-of-items-Groups: #whole set of group will be given
  CombatMaster:
    - SwordSkinsForCombatMaster
    - ChestplateSkinsForCombatMaster
```
3)Next step we have to specify permissions for defaultPlayers and VIP's
for player permissions will be:
```
pvpzones.group.CombatMaster
pvpzones.wear.SwordSkinsForCombatMaster.DefaultSword
pvpzones.wear.ChestplateSkinsForCombatMaster.DefaultChestplate
```
for VIP's permissions will be 
```
pvpzones.group.CombatMaster
pvpzones.wear.SwordSkinsForCombatMaster.coolLookingSword
pvpzones.wear.ChestplateSkinsForCombatMaster.ShinySkin
```
You can change player skin not only by permission.
You can use command <br />
`/pvz setitem <player> <itemgroup> <item>` <br />
`/pvz setitem MrDarkiMC SwordSkinsForCombatMaster coolLookingSword`
<br />
That command will take all the permissions starts with `pvpzones.<itemgroup>`
and give permission `pvpzones.<itemgroup>.<item>`