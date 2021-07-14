## Weapon Sheet

![T2K4E Weapon Sheet](https://i.imgur.com/avUoCcy.png)

1. The quantity of the weapon (usually one unit)
2. The name of the weapon
3. The Modifier tab allows you to write down any additional roll modifiers
4. The weapon's features
5. Attribute and skill used by the weapon
6. The magazine loaded (see below)
7. The weapon's properties:
  - **Two-Handed:** Whether the weapon uses both hands
  - ~~Ammo-Belt~~: *Deprecated*
  - **Mounted:** Whether the weapon can only be used if mounted
  - **Armored:** Whether the weapon is armored (used to calculate vehicle damage)
  - **Disposable:** *(mostly for grenades)* Whether a unit of this item should be discarded after use
  - **Equipped:** *(only in character sheet)* Whether the item is in the character's hands
  - **Stored in the backpack:** *(only in character sheet)* Whether the item is stored in the character's backpack

## How To Load Your Weapon

1. Create an Ammunition item with an `Ammo Identifier`:

![](https://i.imgur.com/RKUKnN7.png)

2. Create a Weapon item with the same Ammo Identifier in the `Ammo` field. Then, in the Magazine drop-down, choose one of the available magazine of the same type.

![](https://i.imgur.com/4Y2qHkD.png)

> :information_source: **Note:** If you choose the weapon's name as the magazine, it will consume it's quantity units instead. One unit is consumed per results on the ammo dice rolled (if any). If you want to consume always and only 1 unit per use, instead you should check the "Disposable" property.