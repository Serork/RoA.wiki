# Cross-mod Intergration with the Druid class

## First steps
First of all, you need to set up the **dependency** with Rise of Ages.

To do so, add the following line to your ```build.txt```, if you want to make a mod that will not work without Rise of Ages enabled:
```
modReference = RoA
```
or, if you want to make a mod that will work by itself, but will have additional content when players use Rise of Ages with it:
```
sortAfter = ClickerClass
```
If you used the second one, override ```IsLoadingEnabled``` hook for added content, and return true/false depending on if ```RoACompat.IsRoAEnabled``` is null.

## Example

