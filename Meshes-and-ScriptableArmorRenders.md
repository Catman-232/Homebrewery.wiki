<sup>This page is semi-up to date as of version 4.8.40 but missing images!</sup>\
This page has all the meshes, ScriptArmorRenders, and other important information. But lacks documentation for other parts of the game and Homebrewery, I advise using the Homebrewery Reference Pack which is better maintained and has more information than I could add: [**HB Reference Items Pack | Thunderstore**](https://thunderstore.io/c/atlyss/p/Catman232/HB_Reference_Items_Pack/)\
-Zeina

Please note that as of version 72025.a3, many of these have changed name or been removed entirely, and I am pretty swamped with life and fixing the mod being broken or otherwise non-functional in key areas to be able to go through this documentation just yet. Sorry!\
-Catman
- [**Meshes**](#meshes)
  - [_helmOverrideMesh](#_helmoverridemesh)
  - [Collars](#collars)
  - [Shoulderpads](#shoulderpads)
  - [Capes](#capes)
  - [Shields](#Shields)
- [**ScriptableArmorRender**](#scriptablearmorrenders)
  - [Helms](#helm)
  - [Chestrenders](#chestrenders)
  - [Robeskirts](#robeskirt)
  - [Armcuffs](#armcuffs)
  - [Legpieces](#legpieces)
  - [Hipmeshes](#hipmeshes)
# Meshes
These parts are all **Mesh** type, they will work in **any field that requires a Mesh**. They **will not** work where a **ScriptableArmorRender** is expected.
## _helmOverrideMesh
Previously just "Halos". These meshes are most commonly used in the `_helmOverrideMesh` by Helms that have that have "Halo" as their `_helmRender` property, but Kiseff has started using this for other things like "fullHelm".\
[**Shortcut back to "helmOverrideMesh"**](./Properties-that-only-Helms-have#_helmoverridemesh)
<details><summary><b>(CLICK ME) _helmOverrideMesh</b></summary>

### _helm_glasses01
NEEDS A PICTURE.\
![_helm_glasses01](../raw/main/User%20Manual%20Images/ModelRefs/_helm_glasses01.png)
#
### _helm_glasses02
NEEDS A PICTURE.\
![_helm_glasses02](../raw/main/User%20Manual%20Images/ModelRefs/_helm_glasses02.png)
#
### helm_hood
NEEDS A PICTURE.\
![helm_hood](../raw/main/User%20Manual%20Images/ModelRefs/helm_hood.png)
#
### helm_bunnyEar
NEEDS A PICTURE.\
![helm_bunnyEar](../raw/main/User%20Manual%20Images/ModelRefs/helm_bunnyEar.png)
#
### helm_wizladHood
Items using this should use `"blendHelmValue": 100`. NEEDS A PICTURE.\
![helm_wizladHood](../raw/main/User%20Manual%20Images/ModelRefs/helm_wizladHood.png)
#
### helm_hood_02
Items using this should use `"blendHelmValue": 73.2`. NEEDS A PICTURE.\
![helm_hood_02](../raw/main/User%20Manual%20Images/ModelRefs/helm_hood_02.png)
#
### helm_hood_04
Items using this should use `"blendHelmValue": 73.2`. NEEDS A PICTURE.\
![helm_hood_04](../raw/main/User%20Manual%20Images/ModelRefs/helm_hood_04.png)
#
### helm_nubcap
Items using this should use `"blendHelmValue": 100`. NEEDS A PICTURE.\
![helm_nubcap](../raw/main/User%20Manual%20Images/ModelRefs/helm_nubcap.png)
#
### helm_nubcap_01
Items using this should use `"blendHelmValue": 100`. NEEDS A PICTURE.\
![helm_nubcap_01](../raw/main/User%20Manual%20Images/ModelRefs/helm_nubcap_01.png)
#
### helm_wizardHat
Items using this should use `"blendHelmValue": 44.4`. NEEDS A PICTURE.\
![helm_wizardHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_wizardHat.png)
#
### helm_carbuncleHat
Items using this should use `"blendHelmValue": 44.4`. NEEDS A PICTURE.\
![helm_carbuncleHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_carbuncleHat.png)
#
### helm_fishHat
Items using this should use `"blendHelmValue": 80.4`. NEEDS A PICTURE.\
![helm_fishHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_fishHat.png)
#
### helm_rukoHat
Items using this should use `"blendHelmValue": 80.4`. NEEDS A PICTURE.\
![helm_rukoHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_rukoHat.png)
#
### helm_topHat
Items using this should use `"blendHelmValue": 80.4`. NEEDS A PICTURE.\
![helm_topHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_topHat.png)
#
### helm_bumpHat
Items using this should use `"blendHelmValue": 100`. NEEDS A PICTURE.\
![helm_bumpHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_bumpHat.png)
#
### _helm_00
Items using this should use `"blendHelmValue": 84.5`. NEEDS A PICTURE.\
![_helm_00](../raw/main/User%20Manual%20Images/ModelRefs/_helm_00.png)
#
### _helm_01
Items using this should use `"blendHelmValue": 55.6`. NEEDS A PICTURE.\
![_helm_01](../raw/main/User%20Manual%20Images/ModelRefs/_helm_01.png)
#
### _helm_02
NEEDS A PICTURE.\
![_helm_02](../raw/main/User%20Manual%20Images/ModelRefs/_helm_02.png)
#
### _helm_03
NEEDS A PICTURE.\
![_helm_03](../raw/main/User%20Manual%20Images/ModelRefs/_helm_03.png)
#
### helm_frogkick
NEEDS A PICTURE.\
![helm_frogkick](../raw/main/User%20Manual%20Images/ModelRefs/helm_frogkick.png)
#
### viking_helm
NEEDS A PICTURE.\
![viking_helm](../raw/main/User%20Manual%20Images/ModelRefs/viking_helm.png)
#
### thiefArmor_hat
NEEDS A PICTURE.\
![thiefArmor_hat](../raw/main/User%20Manual%20Images/ModelRefs/thiefArmor_hat.png)
#
### helm_dreamer
NEEDS A PICTURE.\
![helm_dreamer](../raw/main/User%20Manual%20Images/ModelRefs/helm_dreamer.png)
#
### helm_direHelm
NEEDS A PICTURE.\
![helm_direHelm](../raw/main/User%20Manual%20Images/ModelRefs/helm_direHelm.png)
#
### _fullhelm_00
NEEDS A PICTURE.\
![_fullhelm_00](../raw/main/User%20Manual%20Images/ModelRefs/_fullhelm_00.png)
#
### _fullhelm_jackolantern
NEEDS A PICTURE.\
![_fullhelm_jackolantern](../raw/main/User%20Manual%20Images/ModelRefs/_fullhelm_jackolantern.png)
#
### _fullhelm_deathKnightHelm
NEEDS A PICTURE.\
![_fullhelm_deathKnightHelm](../raw/main/User%20Manual%20Images/ModelRefs/_fullhelm_deathKnightHelm.png)
#
### _helm_halo_00
![_helm_halo_00](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_00.png)
#
### _helm_halo_01
![_helm_halo_01](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_01.png)
#
### _helm_halo_02
![_helm_halo_02](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_02.png)
#
### _helm_halo_03
![_helm_halo_03](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_03.png)
#
### _helm_halo_04
![_helm_halo_04](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_04.png)
#
### _helm_halo_04_alt00
![_helm_halo_04_alt00](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_04_alt00.png)
#
### _helm_halo_05
![_helm_halo_05](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_05.png)
#
### _helm_halo_06
![_helm_halo_06](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_06.png)
#
### _helm_halo_07
![_helm_halo_07](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_07.png)
#
### _helm_halo_08
![_helm_halo_08](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_08.png)
#
### _helm_halo_09
![_helm_halo_09](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_09.png)
#
### _helm_halo_10
NEEDS A PICTURE.\
![_helm_halo_10](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_10.png)
</details>

----
## Collars
[**Shortcut back to "neckCollarMesh"**](./Properties-that-only-Chestpieces-have#_neckcollarmesh)
<details><summary><b>(CLICK ME) Collars</b></summary>

### _collar_00
![_collar_00](../raw/main/User%20Manual%20Images/ModelRefs/_collar_00.png)
#
### _collar_01
![_collar_01](../raw/main/User%20Manual%20Images/ModelRefs/_collar_01.png)
#
### _collar_ballCollar
![_collar_ballCollar](../raw/main/User%20Manual%20Images/ModelRefs/_collar_ballCollar.png)
#
### thiefArmor_collar
Removed 72025.a4, restored by Homebrewery via AtlyssGLTF thanks to Stoingularity.\
![thiefArmor_collar](../raw/main/User%20Manual%20Images/ModelRefs/thiefArmor_collar.png)
#
### vikingArmor_collar
Removed in 72025.a4, aliased to _collar_00 since they look almost indentical.\
![vikingArmor_collar](../raw/main/User%20Manual%20Images/ModelRefs/vikingArmor_collar.png)
#
### mysticArmor_collar
Removed in 72025.a4, an improved UV unwrap variant is used by Homebrewery via AtlyssGLTF thanks to Stoingularity.\
![mysticArmor_collar](../raw/main/User%20Manual%20Images/ModelRefs/mysticArmor_collar.png)
#
### warlockArmor_collar
Removed in 72025.a4, restored by Homebrewery via AtlyssGLTF thanks to Stoingularity.\
![warlockArmor_collar](../raw/main/User%20Manual%20Images/ModelRefs/warlockArmor_collar.png)
#
### maidArmor_collar
Removed in 72025.a4, restored by Homebrewery via AtlyssGLTF thanks to Stoingularity.\
![maidArmor_collar](../raw/main/User%20Manual%20Images/ModelRefs/maidArmor_collar.png)
</details>

----
## Shoulderpads
[**Shortcut back to "shoulderpadMesh"**](./Properties-that-only-Chestpieces-have#_shoulderpadmesh)
<details><summary><b>(CLICK ME) Shoulderpads</b></summary>

### _shoulderpad_00
![_shoulderpad_00](../raw/main/User%20Manual%20Images/ModelRefs/_shoulderpad_00.png)
#
### _shoulderpad_01
![_shoulderpad_01](../raw/main/User%20Manual%20Images/ModelRefs/_shoulderpad_01.png)
#
### shoulderpad_pad01
![shoulderpad_pad01](../raw/main/User%20Manual%20Images/ModelRefs/shoulderpad_pad01.png)
#
### shoiulderpad_pad02
*Take note of the spelling error in the name.*\
![shoiulderpad_pad02](../raw/main/User%20Manual%20Images/ModelRefs/shoiulderpad_pad02.png)
#
### vikingArmor_shoulderPad
![vikingArmor_shoulderPad](../raw/main/User%20Manual%20Images/ModelRefs/vikingArmor_shoulderPad.png)
</details>

----
## Capes
[**Shortcut back to "capeMesh"**](./Properties-that-only-Capes-have#_capemesh)
<details><summary><b>(CLICK ME) Capes</b></summary>

### cape01
![cape01](../raw/main/User%20Manual%20Images/ModelRefs/cape01.png)
#
### cape02
![cape02](../raw/main/User%20Manual%20Images/ModelRefs/cape02.png)
</details>

----
## Shields
[**Shortcut back to "shieldMesh"**](../How-do-I-make-a-Shield%3F#shieldmesh)
<details><summary><b>(CLICK ME) Shields</b></summary>

### _shield_01
![_shield_01](../raw/main/User%20Manual%20Images/ModelRefs/_shield_01.png)
#
### _shield_02
![_shield_02](../raw/main/User%20Manual%20Images/ModelRefs/_shield_02.png)
#
### _shield_03
![_shield_03](../raw/main/User%20Manual%20Images/ModelRefs/_shield_03.png)
#
### _shield_04
![_shield_04](../raw/main/User%20Manual%20Images/ModelRefs/_shield_04.png)
#
### _shield_05
![_shield_05](../raw/main/User%20Manual%20Images/ModelRefs/_shield_05.png)
#
### _shield_05_alt00
![_shield_05_alt00](../raw/main/User%20Manual%20Images/ModelRefs/_shield_05_alt00.png)
#
### _shield_06
Added in 102025.a1. NEEDS A PICTURE.\
![_shield_06](../raw/main/User%20Manual%20Images/ModelRefs/_shield_06.png)
#
### _shield_07
Added in 102025.a1. NEEDS A PICTURE.\
![_shield_07](../raw/main/User%20Manual%20Images/ModelRefs/_shield_07.png)
#
### _shield_08
Added in 102025.a1. NEEDS A PICTURE.\
![_shield_08](../raw/main/User%20Manual%20Images/ModelRefs/_shield_08.png)
#
### _shield_09
Added in 102025.a1. NEEDS A PICTURE.\
![_shield_09](../raw/main/User%20Manual%20Images/ModelRefs/_shield_09.png)
#
### _shield_10
Added in 102025.a1. NEEDS A PICTURE.\
![_shield_10](../raw/main/User%20Manual%20Images/ModelRefs/_shield_10.png)
#
### _shield_11
Added in 102025.a1. NEEDS A PICTURE.\
![_shield_11](../raw/main/User%20Manual%20Images/ModelRefs/_shield_11.png)
#
### _shield_12
Added in 102025.a1. NEEDS A PICTURE.\
![_shield_12](../raw/main/User%20Manual%20Images/ModelRefs/_shield_12.png)
</details>

----
# ScriptableArmorRenders
These parts are all **ScriptableArmorRender** type, they will work in **any field that requires a ScriptableArmorRender**. They **will not** work where a **Mesh** is expected.
## Helms
[**Shortcut back to "helmRenderDisplay"**](./Properties-that-only-Helms-have#_helmrender)
<details><summary><b>(CLICK ME) Helms</b></summary>

### crown
*Seems to be nothing, maybe unfinished or forgotten?*\
![crown](../raw/main/User%20Manual%20Images/ModelRefs/crown.png)
#
### glasses01
![glasses01](../raw/main/User%20Manual%20Images/ModelRefs/glasses01.png)
#
### hood
Previously `hood01` in Beta 1.6.2b. Items using this should use `"blendHelmValue": 73.2`.\
![hood01](../raw/main/User%20Manual%20Images/ModelRefs/hood01.png)
#
### nubCap
Items using this should use `"blendHelmValue": 100`.\
![nubCap](../raw/main/User%20Manual%20Images/ModelRefs/nubCap.png)
#
### wizardHat01
Items using this should use `"blendHelmValue": 44.4`.\
![wizardHat01](../raw/main/User%20Manual%20Images/ModelRefs/wizardHat01.png)
#
### carbuncleHat
Added in 72025.a4. Items using this should use `"blendHelmValue": 44.4`. NEEDS A PICTURE.\
![carbuncleHat](../raw/main/User%20Manual%20Images/ModelRefs/carbuncleHat.png)
#
### festiveHat
Items using this should use `"blendHelmValue": 80.4`.\
![festiveHat](../raw/main/User%20Manual%20Images/ModelRefs/festiveHat.png)
#
### direHelm
Items using this should use `"blendHelmValue": 80.4`.\
![direHelm](../raw/main/User%20Manual%20Images/ModelRefs/direHelm.png)
#
### fullHelm
Added in 72025.a4. Items using this should use `"blendHelmValue": 100`. NEEDS A PICTURE.\
![fullHelm](../raw/main/User%20Manual%20Images/ModelRefs/fullHelm.png)
#
### halo and halo_01
These two are used by all the Halos, it has no physical appearance by itself, it merely acts as a placement point for the override mesh. Items using this should use `"blendHelmValue": 0`.
</details>

----
## Chestrenders
[**Shortcut back to "chestRenderDisplay"**](./Properties-that-only-Chestpieces-have#_chestrenderdisplay)
<details><summary><b>(CLICK ME) Chestrenders</b></summary>

### chestpads01
Removed in 72025.a4. Homebrewery will be restoring it eventually.\
![chestpads01](../raw/main/User%20Manual%20Images/ModelRefs/chestpads01.png)
#
### chestpiece01
Removed in 72025.a4. Homebrewery will be restoring it eventually.\
![chestpiece01](../raw/main/User%20Manual%20Images/ModelRefs/chestpiece01.png)
#
### chestpiece02
Removed in 72025.a4. Homebrewery will be restoring it eventually.\
![chestpiece02](../raw/main/User%20Manual%20Images/ModelRefs/chestpiece02.png)
#
### chestMesh_00
Previously `chestpiece03` in Beta 1.6.2b.\
![chestpiece03](../raw/main/User%20Manual%20Images/ModelRefs/chestpiece03.png)
#
### chestTabard01
Removed in 72025.a4. Homebrewery will be restoring it eventually.\
![chestTabard01](../raw/main/User%20Manual%20Images/ModelRefs/chestTabard01.png)
#
### chestTabard_00
Previously `chestTabard02` in Beta 1.6.2b.\
![chestTabard_00](../raw/main/User%20Manual%20Images/ModelRefs/chestTabard02.png)
#
### chestTabard_01
Previously `chestTabard03` in 1.6.2b.\
![chestTabard_01](../raw/main/User%20Manual%20Images/ModelRefs/chestTabard03.png)
#
### chestVest01
Removed in 72025.a4. Homebrewery will be restoring it eventually.\
![chestVest01](../raw/main/User%20Manual%20Images/ModelRefs/chestVest01.png)
</details>

----
## Robeskirts
[**Shortcut back to "robeSkirtRender"**](./Properties-that-only-Chestpieces-have#_robeskirtrender)
<details><summary><b>(CLICK ME) Robeskirts</b></summary>

### robeSkirt
Previously `robeSkirt01` in Beta 1.6.2b.\
![robeSkirt](../raw/main/User%20Manual%20Images/ModelRefs/robeSkirt01.png)
</details>

----
## Armcuffs
[**Shortcut back to "armCuffRender"**](./Properties-that-only-Chestpieces-have#_armcuffrender)
<details><summary><b>(CLICK ME) Armcuffs</b></summary>

### armCuffs_00
Previously `armCuff01` in Beta 1.6.2b. UV layout changed in 72025.a4! NEEDS A NEW PICTURE.\
![armCuffs_00](../raw/main/User%20Manual%20Images/ModelRefs/armCuff01.png)
#
### armCuffs_01
Previously `armCuff02` in Beta 1.6.2b. UV layout changed in 72025.a4! NEEDS A NEW PICTURE.\
![armCuffs_01](../raw/main/User%20Manual%20Images/ModelRefs/armCuff02.png)
#
### armCuffs_02
Previously `armCuff03` in Beta 1.6.2b. UV layout changed in 72025.a4! NEEDS A NEW PICTURE.\
![armCuffs_02](../raw/main/User%20Manual%20Images/ModelRefs/armCuff03.png)
</details>

----
## Legpieces
[**Shortcut back to "legPieceRender"**](./Properties-that-only-Leggings-have#_legpiecerender_01)
<details><summary><b>(CLICK ME) Legpieces</b></summary>

### belt_00
Previously `beltSash02` in Beta 1.6.2b.\
![belt_00](../raw/main/User%20Manual%20Images/ModelRefs/beltSash02.png)
#
### beltSash01
Removed in 72025.a4. Homebrewery will be restoring it eventually.\
![beltSash01](../raw/main/User%20Manual%20Images/ModelRefs/beltSash01.png)
#
### legCuffs_00
Previously `legCuffs03` in Beta 1.6.2b.\
![legCuffs_00](../raw/main/User%20Manual%20Images/ModelRefs/legCuffs03.png)
#
### legCuffs01
Removed in 72025.a4. Homebrewery will be restoring it eventually.\
![legCuffs01](../raw/main/User%20Manual%20Images/ModelRefs/legCuffs01.png)
#
### legCuffs_01
Previously `shinPads01` in Beta 1.6.2b. The UV layout was changed in 72025.a4!\
![legCuffs_01](../raw/main/User%20Manual%20Images/ModelRefs/shinPads01.png)
#
### legCuffs02
Removed in 72025.a4. Homebrewery will be restoring it eventually.\
![legCuffs02](../raw/main/User%20Manual%20Images/ModelRefs/legCuffs02.png)
#
### legPads01
Removed in 72025.a4. Homebrewery will be restoring it eventually.\
![legPads01](../raw/main/User%20Manual%20Images/ModelRefs/legPads01.png)
#
### legPads02
Removed in 72025.a4. Homebrewery will be restoring it eventually.\
![legPads02](../raw/main/User%20Manual%20Images/ModelRefs/legPads02.png)
#
### legPads04
Removed in 72025.a4. Homebrewery will be restoring it eventually.\
![legPads04](../raw/main/User%20Manual%20Images/ModelRefs/legPads04.png)
</details>

----
## Hipmeshes
[**Shortcut back to "hipMesh"**](./Properties-that-only-Chestpieces-have#_hipmesh)
<details><summary><b>(CLICK ME) Hipmeshes</b></summary>

### hipMesh_00
Previously `legPads03` in Beta 1.6.2b.\
![hipMesh_00](../raw/main/User%20Manual%20Images/ModelRefs/legPads03.png)
#
### hipMesh_01
Added in 72025.a4. NEEDS A PICTURE.\
![hipMesh_01](../raw/main/User%20Manual%20Images/ModelRefs/hipMesh_01.png)
</details>