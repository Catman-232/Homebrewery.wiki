<sup>This page was up to date as of version 4.5.13</sup>\
An item's ``param.txthb`` file is a JSON formatted set of properties that HB will try to parse into data. You do not need to have every single property in a file, as any you don't have will be given its default value, which is displayed in each code block below.

The file starts with a left brace: ``{``, property names go in speech marks with a colon afterwards: ``"property": ``, values go after the colon and will have a comma after them: ``10,`` or ``"stringvalue",`` *unless* it is the last one in the file: ``10`` or ``"stringvalue"``, and finally the file ends with a right brace ``}``

---
### _helmRender
```json
"_helmRender": "",
```
*String*\
This property is where you define either a vanilla or custom ArmorRender for the Helm. It must be the name of a ArmorRender, such as the ones here: [Meshes-and-ScriptableArmorRenders#Helms](https://github.com/Catman-232/Homebrewery/wiki/Meshes-and-ScriptableArmorRenders#Helms)

A custom Mesh example would be: ``Catman-Homebrewery-ArmorRender-BunhostEars``

---
### _helmOverrideMesh
```json
"_helmOverrideMesh": "",
```
*String*\
This property is where you define either a vanilla or custom Mesh for the Helm. It must be the name of a Mesh, such as the ones here: [Meshes-and-ScriptableArmorRenders#_helmOverrideMesh](https://github.com/Catman-232/Homebrewery/wiki/Meshes-and-ScriptableArmorRenders#_helmoverridemesh-previously-just-halos)

A custom Mesh example would be: ``Catman-Homebrewery-Mesh-CoolMesh``

---
### _useHelmHairDisplay
```json
"_useHelmHairDisplay": false,
```
*Boolean (true or false, no speechmarks)*\
When True, the helm will cause the character's hair to swap to an alternate vanilla hair mesh that's designed to not clip with helmets. I don't think every race actually has one.

---
### _isFullHelm
```json
"_isFullHelm": false,
```
*Boolean (true or false, no speechmarks)*\
When True, the character's entire head, hair and face will be hidden while wearing the helm.

---
### _hideEars
```json
"_hideEars": false,
```
*Boolean (true or false, no speechmarks)*\
When True, the helm will hide the character's ears.

---
### _hideMisc
```json
"_hideMisc": false,
```
*Boolean (true or false, no speechmarks)*\
When True, the helm will hide the character's misc parts (Like Poon's horns).

---
### _blendHelmValue
```json
"_blendHelmValue": 0,
```
*Float (decimal places allowed)*\
A value from 0 to 100 that does a different thing per race. It overrides the shapekey value of the Byrdle's back of head feather spiky bits, which they have a slider for. 100 is completely flattened. It also kinda does the same thing for Kubolds, the spikes on the back of their head become more blunt the closer the setting is to 100. The meshes and armorrenders list shows the values the game's own items are using with the meshes.

---
### _noFlip
```json
"_noFlip": false,
```
*Boolean (true or false, no speechmarks)*\
When True, this custom property will make HB check if a player wearing the helm has the left handed toggle on (which mirrors the whole character) and then flip the helm to unmirror it.

---
### _hideHair
```json
"_hideHair": false,
```
*Boolean (true or false, no speechmarks)*\
When True, this custom property will make HB disable the hair renderer for the wearer, effectively hiding their hair. This used to be a vanilla property but was removed for some reason, I don't think my implementation has much in common with Kiseff's though.