![riseofagesicon](https://github.com/Serork/RoA/blob/main/icon.png)
# Cross-mod Intergration with the Druid class

## First steps
### Compatibility
For easy working with the Druid class, please download [RoACompat.cs](https://github.com/Serork/RoA/blob/main/RoACompat.cs) and place the file into your mod's folder. Then change the namespace from ```RoA``` to your mod's internal name. This file contains everything you will need.

### Dependencies
Second, you need to set up the **dependency** with Rise of Ages.

To do so, add the following line to your ```build.txt```, if you want to make a mod that will not work without Rise of Ages enabled:
```
modReference = RoA
```
or, if you want to make a mod that will work by itself, but will have additional content when players use Rise of Ages with it:
```
sortAfter = ClickerClass
```
If you use the second one, override ```IsLoadingEnabled``` hook for added content, and return true/false depending on if ```RoACompat.IsRoAEnabled``` is null.

## Example
Here is an [example](https://github.com/has2r/Consolaria-2.0/tree/%2336/Content/Crossmod/RoA) of a cross-mod druid content ([Eggplant weapon](https://github.com/has2r/Consolaria-2.0/tree/%2336/Content/Crossmod/RoA/DruidWeapons)) added by [Consolaria](https://github.com/has2r/Consolaria-2.0). Consider checking this out too!