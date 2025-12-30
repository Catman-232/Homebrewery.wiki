Please note that as of version 72025.a3, many of these have changed name or been removed entirely, and I am pretty swamped with life and fixing the mod being broken or otherwise non-functional in key areas to be able to go through this documentation just yet. Sorry!

All of these screenshots are of items I made purely for this purpose, and I have turned them into a content pack you can get here: [HB Reference Items Pack | Thunderstore](https://thunderstore.io/c/atlyss/p/Catman232/HB_Reference_Items_Pack/)

Zeina: I am trying to maintain this in place of Catman, it's very WIP and I can't really do pictures, you may notice the page is smaller, that is because I used collapse sections and currently reordering some things to better match the reference pack.

# Meshes
These parts are all **Mesh** type, they will work in **any field that requires a Mesh**. They **will not** work where a **ScriptableArmorRender** is expected.

## _helmOverrideMesh (Previously just "Halos")
These meshes are most commonly used in the _helmOverrideMesh field by Helms that have "halo" as their _helmRender property, but Kiseff has started using this for other things like fullHelm.\
[Shortcut back to helmOverrideMesh](./How-do-I-make-a-Helm%3F#helmoverridemesh)

<details><summary><b>(CLICK ME) _helemOverrideMesh</b></summary>

### _helm_glasses01
![_helm_glasses01](../raw/main/User%20Manual%20Images/ModelRefs/_helm_glasses01.png)

### _helm_glasses02
![_helm_glasses02](../raw/main/User%20Manual%20Images/ModelRefs/_helm_glasses02.png)

### helm_hood
![helm_hood](../raw/main/User%20Manual%20Images/ModelRefs/helm_hood.png)

### helm_bunnyEar
![helm_bunnyEar](../raw/main/User%20Manual%20Images/ModelRefs/helm_bunnyEar.png)

### helm_wizladHood
![helm_wizladHood](../raw/main/User%20Manual%20Images/ModelRefs/helm_wizladHood.png)\
Items using this should have a blendHelmValue of 100

### helm_hood_02
![helm_hood_02](../raw/main/User%20Manual%20Images/ModelRefs/helm_hood_02.png)\
Items using this should have a blendHelmValue of 73.2

### helm_hood_04
![helm_hood_04](../raw/main/User%20Manual%20Images/ModelRefs/helm_hood_04.png)\
Items using this should have a blendHelmValue of 73.2

### helm_nubcap
![helm_nubcap](../raw/main/User%20Manual%20Images/ModelRefs/helm_nubcap.png)\
Items using this should have a blendHelmValue of 100

### helm_nubcap_01
![helm_nubcap_01](../raw/main/User%20Manual%20Images/ModelRefs/helm_nubcap_01.png)\
Items using this should have a blendHelmValue of 100

### helm_wizardHat
![helm_wizardHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_wizardHat.png)\
Items using this should have a blendHelmValue of 44.4

### helm_carbuncleHat
![helm_carbuncleHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_carbuncleHat.png)\
Items using this should have a blendHelmValue of 44.4

### helm_fishHat
![helm_fishHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_fishHat.png)\
Items using this should have a blendHelmValue of 80.4

### helm_rukoHat
![helm_rukoHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_rukoHat.png)\
Items using this should have a blendHelmValue of 80.4

### helm_topHat
![helm_topHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_topHat.png)\
Items using this should have a blendHelmValue of 80.4

### helm_bumpHat
![helm_bumpHat](../raw/main/User%20Manual%20Images/ModelRefs/helm_bumpHat.png)\
Items using this should have a blendHelmValue of 100

### _helm_00
![_helm_00](../raw/main/User%20Manual%20Images/ModelRefs/_helm_00.png)\
Items using this should have a blendHelmValue of 84.5

### _helm_01
![_helm_01](../raw/main/User%20Manual%20Images/ModelRefs/_helm_01.png)\
Items using this should have a blendHelmValue of 55.6

### _helm_02
![_helm_02](../raw/main/User%20Manual%20Images/ModelRefs/_helm_02.png)\

### _helm_03
![_helm_03](../raw/main/User%20Manual%20Images/ModelRefs/_helm_03.png)\

### helm_frogkick
![helm_frogkick](../raw/main/User%20Manual%20Images/ModelRefs/helm_frogkick.png)

### viking_helm
![viking_helm](../raw/main/User%20Manual%20Images/ModelRefs/viking_helm.png)

### thiefArmor_hat
![thiefArmor_hat](../raw/main/User%20Manual%20Images/ModelRefs/thiefArmor_hat.png)

### helm_dreamer
![helm_dreamer](../raw/main/User%20Manual%20Images/ModelRefs/helm_dreamer.png)

### helm_direHelm
![helm_direHelm](../raw/main/User%20Manual%20Images/ModelRefs/helm_direHelm.png)

### _fullhelm_00
![_fullhelm_00](../raw/main/User%20Manual%20Images/ModelRefs/_fullhelm_00.png)

### _fullhelm_jackolantern
![_fullhelm_jackolantern](../raw/main/User%20Manual%20Images/ModelRefs/_fullhelm_jackolantern.png)

### _fullhelm_deathKnightHelm
![_fullhelm_deathKnightHelm](../raw/main/User%20Manual%20Images/ModelRefs/_fullhelm_deathKnightHelm.png)

### _helm_halo_00
![_helm_halo_00](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_00.png)

### _helm_halo_01
![_helm_halo_01](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_01.png)

### _helm_halo_02
![_helm_halo_02](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_02.png)

### _helm_halo_03
![_helm_halo_03](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_03.png)

### _helm_halo_04
![_helm_halo_04](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_04.png)

### _helm_halo_04_alt00
![_helm_halo_04_alt00](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_04_alt00.png)

### _helm_halo_05
![_helm_halo_05](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_05.png)

### _helm_halo_06
![_helm_halo_06](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_06.png)

### _helm_halo_07
![_helm_halo_07](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_07.png)

### _helm_halo_08
![_helm_halo_08](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_08.png)

### _helm_halo_09
![_helm_halo_09](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_09.png)

### _helm_halo_10
![_helm_halo_10](../raw/main/User%20Manual%20Images/ModelRefs/_helm_halo_10.png)
</details>

---
## Collars
[Shortcut back to neckCollarMesh](./How-do-I-make-a-Chestpiece%3F#neckcollarmesh)

<details><summary><b>(CLICK ME) Collars</b></summary>

### _collar_00
![_collar_00](../raw/main/User%20Manual%20Images/ModelRefs/_collar_00.png)

### _collar_01
![_collar_01](../raw/main/User%20Manual%20Images/ModelRefs/_collar_01.png)

### _collar_ballCollar
![_collar_ballCollar](../raw/main/User%20Manual%20Images/ModelRefs/_collar_ballCollar.png)

### vikingArmor_collar
Was removed in 72025.a4, has been aliased to ``_collar_00`` since they look almost identical.\
![vikingArmor_collar](../raw/main/User%20Manual%20Images/ModelRefs/vikingArmor_collar.png)

### vikingArmor_collar
Was removed in 72025.a4, has been aliased to ``_collar_00`` since they look almost identical.\
![vikingArmor_collar](../raw/main/User%20Manual%20Images/ModelRefs/vikingArmor_collar.png)

### mysticArmor_collar
An improved UV unwrap variant is used by Homebrewery via AtlyssGLTF, thanks to Stoingularity.\
![mysticArmor_collar](../raw/main/User%20Manual%20Images/ModelRefs/mysticArmor_collar.png)

### warlockArmor_collar
Was removed in 72025.a4, reimported by Homebrewery via AtlyssGLTF, thanks to Stoingularity.\
![warlockArmor_collar](../raw/main/User%20Manual%20Images/ModelRefs/warlockArmor_collar.png)

### maidArmor_collar
Was removed in 72025.a4, reimported by Homebrewery via AtlyssGLTF, thanks to Stoingularity.\
![maidArmor_collar](../raw/main/User%20Manual%20Images/ModelRefs/maidArmor_collar.png)
</details>

---
## Shoulderpads
[Shortcut back to shoulderpadMesh](./How-do-I-make-a-Chestpiece%3F#shoulderpad)

<details><summary><b>(CLICK ME) Shoulderpads</b></summary>

### _shoulderpad_00
![_shoulderpad_00](../raw/main/User%20Manual%20Images/ModelRefs/_shoulderpad_00.png)

### _shoulderpad_01
![_shoulderpad_01](../raw/main/User%20Manual%20Images/ModelRefs/_shoulderpad_01.png)

### shoulderpad_pad01
![shoulderpad_pad01](../raw/main/User%20Manual%20Images/ModelRefs/shoulderpad_pad01.png)

### shoiulderpad_pad02
*Take note of the spelling error in the name*\
![shoiulderpad_pad02](../raw/main/User%20Manual%20Images/ModelRefs/shoiulderpad_pad02.png)

### vikingArmor_shoulderPad
![vikingArmor_shoulderPad](../raw/main/User%20Manual%20Images/ModelRefs/vikingArmor_shoulderPad.png)
</details>

---
## Capes
[Shortcut back to capeMesh](./How-do-I-make-a-Cape%3F#capemesh)

<details><summary><b>(CLICK ME) Capes</b></summary>

### cape01
![cape01](../raw/main/User%20Manual%20Images/ModelRefs/cape01.png)

### cape02
![cape02](../raw/main/User%20Manual%20Images/ModelRefs/cape02.png)
</details>

---
## Shields
[Shortcut back to shieldMesh](./How-do-I-make-a-Shield%3F#shieldmesh)

<details><summary><b>(CLICK ME) Shields</b></summary>

### _shield_01
![_shield_01](../raw/main/User%20Manual%20Images/ModelRefs/_shield_01.png)

### _shield_02
![_shield_02](../raw/main/User%20Manual%20Images/ModelRefs/_shield_02.png)

### _shield_03
![_shield_03](../raw/main/User%20Manual%20Images/ModelRefs/_shield_03.png)

### _shield_04
![_shield_04](../raw/main/User%20Manual%20Images/ModelRefs/_shield_04.png)

### _shield_05
![_shield_05](../raw/main/User%20Manual%20Images/ModelRefs/_shield_05.png)

### _shield_05_alt00
![_shield_05_alt00](../raw/main/User%20Manual%20Images/ModelRefs/_shield_05_alt00.png)

### _shield_06
![_shield_06](../raw/main/User%20Manual%20Images/ModelRefs/_shield_06.png)

### _shield_07
![_shield_07](../raw/main/User%20Manual%20Images/ModelRefs/_shield_07.png)

### _shield_08
![_shield_08](../raw/main/User%20Manual%20Images/ModelRefs/_shield_08.png)

### _shield_09
![_shield_09](../raw/main/User%20Manual%20Images/ModelRefs/_shield_09.png)

### _shield_10
![_shield_10](../raw/main/User%20Manual%20Images/ModelRefs/_shield_10.png)

### _shield_11
![_shield_11](../raw/main/User%20Manual%20Images/ModelRefs/_shield_11.png)

### _shield_12
![_shield_12](../raw/main/User%20Manual%20Images/ModelRefs/_shield_12.png)
</details>

---
# ScriptableArmorRenders
These parts are all **ScriptableArmorRender** type, they will work in **any field that requires a ScriptableArmorRender**. They **will not** work where a **Mesh** is expected.

## Helms
[Shortcut back to helmRenderDisplay](./How-do-I-make-a-Helm%3F#helmrender)

<details><summary><b>(CLICK ME) Helms</b></summary>

### crown
*Seems to be nothing, maybe unfinished or forgotten?*\
![crown](../raw/main/User%20Manual%20Images/ModelRefs/crown.png)

### glasses01
![glasses01](../raw/main/User%20Manual%20Images/ModelRefs/glasses01.png)

### hood
Was called ``hood01`` in 1.6.2b\
![hood01](../raw/main/User%20Manual%20Images/ModelRefs/hood01.png)\
Items using this should have a blendHelmValue of 73.2

### nubCap
![nubCap](../raw/main/User%20Manual%20Images/ModelRefs/nubCap.png)\
Items using this should have a blendHelmValue of 100.0

### wizardHat01
![wizardHat01](../raw/main/User%20Manual%20Images/ModelRefs/wizardHat01.png)\
Items using this should have a blendHelmValue of 44.4

### carbuncleHat
Added in 72025.a4. NEEDS A PICTURE.\
![carbuncleHat](../raw/main/User%20Manual%20Images/ModelRefs/carbuncleHat.png)\
Items using this should have a blendHelmValue of 44.4

### festiveHat
![festiveHat](../raw/main/User%20Manual%20Images/ModelRefs/festiveHat.png)\
Items using this should have a blendHelmValue of 80.4

### direHelm
![direHelm](../raw/main/User%20Manual%20Images/ModelRefs/direHelm.png)\
Items using this should have a blendHelmValue of 80.4

### fullHelm
Added in 72025.a4. NEEDS A PICTURE.\
![fullHelm](../raw/main/User%20Manual%20Images/ModelRefs/fullHelm.png)\
Items using this should have a blendHelmValue of 100

### halo and halo_01
These two are used by all the Halos, it has no physical appearance by itself, it merely acts as a placement point for the override mesh. Items using them should have a blendHelmValue of 0.
</details>

---
## Chestrenders
[Shortcut back to chestRenderDisplay](./How-do-I-make-a-Chestpiece%3F#chestrender)

<details><summary><b>(CLICK ME) Chestrenders</b></summary>

### chestpads01
Removed in 72025.a4. HB will be reimplementing it eventually.\
![chestpads01](../raw/main/User%20Manual%20Images/ModelRefs/chestpads01.png)

### chestpiece01
Removed in 72025.a4. HB will be reimplementing it eventually.\
![chestpiece01](../raw/main/User%20Manual%20Images/ModelRefs/chestpiece01.png)

### chestpiece02
Removed in 72025.a4. HB will be reimplementing it eventually.\
![chestpiece02](../raw/main/User%20Manual%20Images/ModelRefs/chestpiece02.png)

### chestMesh_00
Was called ``chestpiece03`` in 1.6.2b.\
![chestpiece03](../raw/main/User%20Manual%20Images/ModelRefs/chestpiece03.png)

### chestTabard01
Removed in 72025.a4. HB will be reimplementing it eventually.\
![chestTabard01](../raw/main/User%20Manual%20Images/ModelRefs/chestTabard01.png)

### chestTabard_00
Was called ``chestTabard02`` in 1.6.2b.\
![chestTabard_00](../raw/main/User%20Manual%20Images/ModelRefs/chestTabard02.png)

### chestTabard_01
Was called ``chestTabard03`` in 1.6.2b.\
![chestTabard_01](../raw/main/User%20Manual%20Images/ModelRefs/chestTabard03.png)

### chestVest01
Removed in 72025.a4. HB will be reimplementing it eventually.\
![chestVest01](../raw/main/User%20Manual%20Images/ModelRefs/chestVest01.png)
</details>

---
## Robeskirts
[Shortcut back to robeSkirtRender](./How-do-I-make-a-Chestpiece%3F#robeskirt)

<details><summary><b>(CLICK ME) Robeskirts</b></summary>

### robeSkirt
Was called ``robeSkirt01`` in 1.6.2b.\
![robeSkirt](../raw/main/User%20Manual%20Images/ModelRefs/robeSkirt01.png)
</details>

---
## Armcuffs
[Shortcut back to armCuffRender](./How-do-I-make-a-Chestpiece%3F#armcuff)

<details><summary><b>(CLICK ME) Armcuffs</b></summary>

### armCuffs_00
Was called ``armCuff01`` in 1.6.2b. The UV layout was changed in 72025.a4! NEEDS A NEW PICTURE.\
![armCuffs_00](../raw/main/User%20Manual%20Images/ModelRefs/armCuff01.png)

### armCuffs_01
Was called ``armCuff02`` in 1.6.2b. The UV layout was changed in 72025.a4! NEEDS A NEW PICTURE.\
![armCuffs_01](../raw/main/User%20Manual%20Images/ModelRefs/armCuff02.png)

### armCuffs_02
Was called ``armCuff03`` in 1.6.2b. The UV layout was changed in 72025.a4! NEEDS A NEW PICTURE.\
![armCuffs_02](../raw/main/User%20Manual%20Images/ModelRefs/armCuff03.png)
</details>

---
## Legpieces
[Shortcut back to legPieceRender](./How-do-I-make-Leggings%3F#legpiecerender)

<details><summary><b>(CLICK ME) Legpieces</b></summary>

### belt_00
Was called ``beltSash02`` in 1.6.2b.\
![belt_00](../raw/main/User%20Manual%20Images/ModelRefs/beltSash02.png)

### beltSash01
Removed in 72025.a4. HB will be reimplementing it eventually.\
![beltSash01](../raw/main/User%20Manual%20Images/ModelRefs/beltSash01.png)

### legCuffs_00
Was called ``legCuffs03`` in 1.6.2b.\
![legCuffs_00](../raw/main/User%20Manual%20Images/ModelRefs/legCuffs03.png)

### legCuffs01
Removed in 72025.a4. HB will be reimplementing it eventually.\
![legCuffs01](../raw/main/User%20Manual%20Images/ModelRefs/legCuffs01.png)

### legCuffs_01
Was called ``shinPads01`` in 1.6.2b. The UV layout was changed in 72025.a4!\
![legCuffs_01](../raw/main/User%20Manual%20Images/ModelRefs/shinPads01.png)

### legCuffs02
Removed in 72025.a4. HB will be reimplementing it eventually.\
![legCuffs02](../raw/main/User%20Manual%20Images/ModelRefs/legCuffs02.png)

### legPads01
Removed in 72025.a4. HB will be reimplementing it eventually.\
![legPads01](../raw/main/User%20Manual%20Images/ModelRefs/legPads01.png)

### legPads02
Removed in 72025.a4. HB will be reimplementing it eventually.\
![legPads02](../raw/main/User%20Manual%20Images/ModelRefs/legPads02.png)

### legPads04
Removed in 72025.a4. HB will be reimplementing it eventually.\
![legPads04](../raw/main/User%20Manual%20Images/ModelRefs/legPads04.png)
</details>

---
## Hipmeshes
[Shortcut back to hipMeshDisplay](./How-do-I-make-a-Chestpiece%3F#hipmeshdisplay)

<details><summary><b>(CLICK ME) Hipmeshes</b></summary>

### hipMesh_00
Was called ``legPads03`` in 1.6.2b.\
![hipMesh_00](../raw/main/User%20Manual%20Images/ModelRefs/legPads03.png)

### hipMesh_01
Added in 72025.a4. NEEDS A PICTURE.\
![hipMesh_01](../raw/main/User%20Manual%20Images/ModelRefs/hipMesh_01.png)
</details>