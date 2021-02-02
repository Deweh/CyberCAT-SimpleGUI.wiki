# How to Edit Stats

1.) Load a save and navigate to the Inventory tab.

![](https://i.imgur.com/N1qEItW.png)

2.) Double-click on the item you'd like to edit and navigate to the Stats tab.

![](https://i.imgur.com/XXaHtCj.png)

3.) To add a new stat, click on "New Constant". Set the Modifier to 'Additive', set the Stat to whichever stat you'd like to edit (for example: 'BaseDamage'), and set the Value to however much you'd like to add to that stat (for example: if a weapon has 57 base damage, adding a 'BaseDamage' stat of 100 will give it a total base damage of 157.) You can also use negative numbers to subtract from the stat.

![](https://i.imgur.com/HL7r3hr.png)

4.) Click 'Apply and Close'.

![](https://i.imgur.com/5zpjRlo.png)


<br/><br/>
Note: Your character's stats (such as Health, Armor, etc.) can also be edited by navigating to the Player Stats tab and clicking 'Edit Additional Stats'.

# Confirmed Stats

### Health

**Comment:** Player health.<br/>
**Confirmed working on:** Player

### Armor

**Comment:** Player armor.<br/>
**Confirmed working on:** Clothes, Player

### MaxSpeed

**Comment:** Player movement speed.<br/>
**Confirmed working on:** Player

### BaseDamage

**Comment:** Weapon base damage.<br/>
**Confirmed working on:** Weapons

### CycleTime

**Comment:** Cooldown between shots. (aka fire rate)<br/>
**Confirmed working on:** Weapons<br/>
**Recommended usage:** Modifier - Multiplier, Value - a decimal (for example: 0.5 for 50% faster) 

### NumShotsToFire

**Comment:** Number of bullets to remove from the magazine per trigger pull. Setting this to 0 will grant infinite ammo.<br/>
**Confirmed working on:** Weapons