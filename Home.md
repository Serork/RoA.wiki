![riseofagesicon](https://github.com/Serork/RoA/blob/main/icon.png)
# Cross-mod Intergration with the Druid class [Work-In-Progress]
## First of all
Please read [this official tModLoader guide](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content) if you are not familiar with cross-mod concepts. 

## Compatibility
For easy working with the Druid class, please download [RoACompat.cs](https://github.com/Serork/RoA/blob/main/RoACompat.cs) and place the file into your mod's folder. Don't forget to change the namespace! This file contains everything you will need.

## Dependencies
Then, you have to set up the **dependency** with Rise of Ages.

To do so, add the following line to your ```build.txt```, if you want to make a mod that will not work without Rise of Ages enabled:
```
modReference = RoA
```
or, if you want to make a mod that will work by itself, but will have additional content when players use Rise of Ages with it:
```
sortAfter = RoA
```
For the second one, you also need to override ```IsLoadingEnabled``` hook for added content (items, for example), and return ```true/false``` depending on if ```RoACompat.IsRoAEnabled``` is ```null```.

## Example
Here is an [example](https://github.com/has2r/Consolaria-2.0/tree/%2336/Content/Crossmod/RoA) of the cross-mod druid content ([Eggplant weapon](https://github.com/has2r/Consolaria-2.0/tree/%2336/Content/Crossmod/RoA/DruidWeapons)) added by [Consolaria](https://github.com/has2r/Consolaria-2.0). Consider checking this out too!

## Methods to work with
Here is all currently available [Mod.Call](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content#call-aka-modcall-intermediate) (names are the same as the methods' ones) functions (no documentation yet). They can be found in [RoACompat.cs](https://github.com/Serork/RoA/blob/main/RoACompat.cs) file.

```csharp
void MakeItemNature(Item item)
void MakeItemDruidicWeapon(Item item)
void SetDruidicWeaponPotentialDamage(Item item, ushort potentialDamage)
void SetDruidicWeaponFillingRate(Item item, float fillingRate)
void SetDruidicWeaponValues(Item item, ushort potentialDamage, float fillingRate)
ushort GetDruidicWeaponBasePotentialDamage(Item item, Player player)
void MakeProjectileDruidicDamageable(Projectile projectile)
void SetDruidicProjectileValues(Projectile projectile, bool shouldChargeWreathOnDamage = true, bool shouldApplyAttachedNatureWeaponCurrentDamage = true, float wreathFillingFine = 0f)
void SetAttachedNatureWeaponToDruidicProjectile(Projectile projectile, Item item)
Item GetAttachedNatureWeaponToDruidicProjectile(Projectile projectile)
```

## Credits
[ClickerClassExampleMod](https://github.com/SamsonAllen13/ClickerClassExampleMod) and its [wiki](https://github.com/SamsonAllen13/ClickerClassExampleMod/wiki).