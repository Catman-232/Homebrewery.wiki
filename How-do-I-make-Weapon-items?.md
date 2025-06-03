I'll make a proper guide out of this like the other item types eventually but if you can follow one of those, you should be able to intuit how to work these weapon param files.

This is what the Template item params looks like
```json
{
  "weaponType": "Range Weapon",
  "weaponMesh": "katar_07",
  "_weaponProjectileSet": "bow",
  "_textureColorAdjust": {
    "_hue": 0.0,
    "_saturation": 1.0,
    "_brightness": 0.0,
    "_contrast": 1.0
  },
  "_itemName": "This text is the Weapon's display name",
  "_itemDescription": "This text goes in the space beneath the Weapon's name"
}
```

weaponType values:
- ``Unarmed``
- ``Katars``
- ``Melee``
- ``Heavy Melee``
- ``Polearm``
- ``Range Weapon``
- ``Magic Scepter``
- ``Magic Bell``

If you don't set a _weaponProjectileSet when the weapon is supposed to fire something, it will just shoot nothing!

_weaponProjectileSet values:
- ``bow``
- ``bow(air)``
- ``bow(normal_pierce)``
- ``bow(shadow)``
- ``bow(water)``
- ``scepter(ele_fire)_00``
- ``scepter(ele_fire)_01``
- ``scepter(ele_normal)``
- ``scepter(ele_shadow)``
- ``scepter(ele_shadow)_alt00``
- ``scepter(ele_water)_00``
- ``scepter(ele_water)_01``
- ``slmDiveBaton``
- ``scepter(wizscepter)``
- ``bell_coldgeist``
- ``bell_colossusTone``
- ``bell_normal``
- ``bell_shadow``

And just because I can't leave them out and just go take my break already, here's all the new mesh options for mesh fields on items (in which weaponMesh obviously is one of)
- ``_geistScythe_big``
- ``_heavyWeapon_greatsword01``
- ``_heavyWeapon_greatsword01_alt00``
- ``_axeHammer_01``
- ``_heavyMelee_hammer01``
- ``_axeHammer_02``
- ``_axeHammer_03``
- ``_axeHammer_04``
- ``_axeHammer_04HB`` (It's called _axeHammer_05 in the resources container but the mesh is misnamed with 04, so I had to account for that)
- ``_heavyWeapon_axe01``
- ``_heavyWeapon_axe01HB`` (In the resources, the previous one's container is heavyaxe_01, while this one is heavyaxe_01_player, but the meshes have the same name anyway, so again I had to account for it)
- ``_heavyWeapon_00``
- ``axe_test``
- ``weapon.hammerBasic``
- ``_lightWeapon_mace01``
- ``_mediumMelee_sword01``
- ``_mediumMelee_sword02``
- ``_weapon_blade03_alt00``
- ``_lightWeapon_blade04``
- ``_weapon_blade05``
- ``_weapon_blade05_alt00``
- ``_weapon_blade06``
- ``_weapon_blade07``
- ``sword_test``
- ``_lightMelee_dagger01``
- ``katar_01``
- ``katar_02``
- ``katar_03``
- ``katar_04``
- ``katar_05``
- ``katar_06``
- ``katar_07``
- ``katar_08``
- ``_magicScepter_scepter01``
- ``_scepter02``
- ``_scepter02_alt00``
- ``_scepter03``
- ``_scepter04``
- ``_scepter05``
- ``_scepter06``
- ``_scepter07``
- ``_bell_01``
- ``_bell_02``
- ``_bell_03``
- ``_bell_04``
- ``_bell_05``
- ``_bell_06``
- ``bow_01``
- ``bow_02``
- ``bow_02_alt00``
- ``bow_03``
- ``bow_04``
- ``bow_05``
- ``bow_05_alt00``
- ``bow_06``
- ``polearm_01``
- ``polearm_02_alt00``
- ``polearm_02_alt01``
- ``polearm_02``
- ``polearm_03``
- ``polearm_04_alt00``
- ``polearm_04``
- ``polearm_bardiche``

A means of copying the stats from an existing weapon, as well as being able to have custom sound effects for the draw and swing will be coming next time. But right now I need to rest, this update took three weeks because I overhauled the entire thing to make all this stuff easier on myself to implement going forward but man am I burnt out... Just in time for Mario Kart World coming out. Looking forward to some new go fast go crash action.