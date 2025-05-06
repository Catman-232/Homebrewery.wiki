1. First things first, go into Homebrewery's **HomebreweryFiles > Template** folder and Copy the **Template_HelmItem** folder\
![HomebreweryFiles Template folder, highlighting template item folder](../raw/main/User%20Manual%20Images/MakeHelm/01.png)

2. Paste the item folder into **HomebreweryFiles > Helm**\
![HomebreweryFiles Helm folder, highlighting pasted folder](../raw/main/User%20Manual%20Images/MakeHelm/02.png)\
\
Rename the folder to something smart like ``'your username'_Helm_'name of the thing'``\
![Renaming the item folder](../raw/main/User%20Manual%20Images/MakeHelm/03.png)

3. Inside the folder you will see **armor.png**, **icon.png** and **param.txt**
![Inside the item folder, highlighting all the files](../raw/main/User%20Manual%20Images/MakeHelm/04.png)\
**icon.png** is a 32x32px sprite you can use to represent the item however you like, perhaps try to take a screenshot of the item and crop it out to look sort of like the vanilla item icons?\
\
**armor.png** is a 64x64px texture which is displayed on the helm's mesh.\
\
**param.txt** contains the details the game needs in order to define the item and what it contextually does, so in this case the Helm's physical appearance, whether it hides various head features, whether it can be dyed and whether the texture's hue, saturation, brightness and contrast are adjusted when displayed in-game.
```json
{
  "_helmRender": "wizardHat01",
  "_helmOverrideMesh": "",
  "_blendHelmValue": 44.4,
  "_useHelmHairDisplay": true,
  "_hideHair": false,
  "_hideEars": false,
  "_hideMisc": false,
  "_canDyeArmor": false,
  "_colorAdjustParams": {
    "_hue": 0.0,
    "_saturation": 1.0,
    "_brightness": 0.0,
    "_contrast": 1.0
  },
  "_itemName": "This text is the Helm's display name",
  "_itemDescription": "This text goes in the space beneath the Helm's name"
}
```

Edit the text within the speech marks ("") to change the text the item displays in-game.
```json
"_itemName": "Very Cool Helm",
"_itemDescription": "This Helm is Very Cool"
```

**_helmRender** designates what <ins>ScriptableArmorRender</ins> the Helm displays in-game. <a name="helmrender"></a> [Click here to jump to the list of ScriptableArmorRenders.](./Meshes-and-ScriptableArmorRenders#Helms)\
*There is however a special use case here for Halo type helms.*
```json
"_helmRender": "wizardHat01",
```

When you set **_helmRender** to "**halo**" or "**halo_01**", the mod will expect a mesh in **_helmOverrideMesh**, because the game handles all the Halo type Helms that way.

**_helmOverrideMesh** designates what <ins>Mesh</ins> the helm will actually display, which is used by all the Halo type helms as what floats above the character's head. <a name="helmoverridemesh"></a> [Click here to jump to the list of meshes.](./Meshes-and-ScriptableArmorRenders#Halos)
```json
"_helmOverrideMesh": "",
```
*Blank in this case since the template item is not a Halo type helm. If it was, an example would be _helmRender set to "halo" and _helmOverrideMesh set to "_helm_halo_00".*

**_blendHelmValue** does nothing??? I could not tell from testing values or looking at the decompiled source code what this property is actually supposed to affect, it might be something left over from a removed feature or maybe something not actually implemented yet, who knows?
The template item has it set to 44.4, since that is the value that the vanilla item Wizard Hat uses. You might as well just leave it alone.
```json
"_blendHelmValue": 44.4,
```

**_useHelmHairDisplay** is a boolean (true/false) which sets whether the character's hair is swapped to a specific hair mesh designed to fit inside/under Helms with less clipping.
```json
"_useHelmHairDisplay": true,
```

**_hideHair** is a boolean (true/false) which sets whether the hair mesh is completely removed while the Helm is equipped. If your custom Helm uses a mesh which clips with the hair badly, and even clips badly with the helmhair mesh from the previous property then you will probably want to set this to true.
```json
"_hideHair": false,
```

**_hideEars** is a boolean (true/false) that works just like hiding the hair mesh, but for the ears.
```json
"_hideEars": false,
```

**_hideMisc** is a boolean (true/false) that works just like hiding the hair mesh, but for the misc accessories like Horns.
```json
"_hideMisc": false,
```

**_canDyeArmor** is a boolean (true / false) which, well, sets whether the armor is affected by your Dye color or not. You don't dye the items in this game, rather you set your character's dye colour, which is used on any gear that is dyeable. If your texture features a very colour specific design then you might want to keep this as false, however there is some tech to be found with the next property...
```json
"_canDyeArmor": false,
```

**_colorAdjustParams** is a set of four values that you might notice looks exactly the same as the ones that Dyes have, just by a different parent name. This is kinda like a "Pre-Dye" the game will do to the textures before it applies the Dye's settings. *You don't really need to edit these if your gear will not be dyeable anyway.*

The game generally uses green colours for the 0 point of Hue shift, so you can use these values to alter what the gear looks like by default before a Dye is applied.
```json
"_colorAdjustParams": {
  "_hue": 0.0,
  "_saturation": 1.0,
  "_brightness": 0.0,
  "_contrast": 1.0
},
```

The completed item:\
![The item's tooltip in-game](../raw/main/User%20Manual%20Images/MakeHelm/05.png)\
![The drop item visuals](../raw/main/User%20Manual%20Images/MakeHelm/06.png)
![Wearing the item](../raw/main/User%20Manual%20Images/MakeHelm/07.png)