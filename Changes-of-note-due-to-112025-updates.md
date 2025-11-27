## a1
Interestingly, Witchlock Robes and Witchwizard Robes have had mysticArmor_collar added to their neckCollarMesh fields.

New Meshes:
- ``_heavyWeapon_axe02``
- ``_heavyWeapon_axe03``

Oh, I guess that's it.
***
## a3
Kiseff has refactored the weapon types (again) and there is no longer a ``_weaponHoldClipIndex`` property, the ``weaponType`` property now directly has all the kinds of weapon covered rather than just being a weapon "class". The ScriptableWeaponTypes are now:
- ``Bow``
- ``Katars``
- ``Shotgun``
- ``Bell``
- ``Scepter``
- ``Unarmed``
- ``Greatblade``
- ``Hammer``
- ``Mace``
- ``Polearm``
- ``Sword``

You don't desperately need to update your weapon param files, since Marioalexsan wrote in some code to translate the weapon classes and indexes into the new weapon type tags, but it is a lot more straightforward and cleaner to just have ``weaponType`` by itself now. What was:
```json
"weaponType": "Strength_Melee_1H",
"_weaponHoldClipIndex": 1,
```
Can now be simply:
```json
"weaponType": "Mace",
```
***