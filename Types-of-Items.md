Items are the bread and butter of every RPG. And, they are responsible for progression in Gilbo. Items can either be random pieces of junk worth money, something to deliver for a quest, or items to be equipped and boost your stats. The only one type of item can be equipped at a time, although the types of items you can equip are easily expanded for whatever project you might be working on.

## Basic Items
```
class item:
    def __init__(self, name, dscrpt, val):
        self.item_dict = {'type': Item_Types.basic_item}
        self.item_dict['name'] = name
        self.item_dict['description'] = dscrpt
        self.item_dict['value'] = val
```
The basic item doesn't have much in the way of function, but it serves as the base template for all items underneath it. `name` gives the object its name, `dscrpt` gives it the description, and `val` gives the item its value (which is used in trading with vendors, as covered in [Section 4](https://github.com/ajzett/Gilbo-API/wiki/Types-of-Inventories).

Along with that, the `item_dict` contains a `type` entry, where the type of object is marked. This is used to determine whether or not the object should be equipped, and what items need to be unequipped if so. This field is what needs to be changed when creating new item classes, especially when creating new `equippable(item)` classes. More on that later.

The basic `item` class has four properties: `type`, `value`, `name`, and `dscrpt`, which return the values provided during initialization.

## Equippable Items

### Basic Equipables
Items that inherit this class are able to be equipped. While they don't *require* any stat changes to be defined, it is highly encouraged. Why else equip an item?
```
class equippable(item):
    def __init__(self, name, dscrpt, val, hp=0, stren=0, armr=0, agil=0, pwr=0):
        super().__init__(name, dscrpt, val)
        self.item_dict['type'] = Item_Types.basic_equippable
        self.item_dict['stat_change'] = [hp, stren, armr, agil, pwr]
```
These stats are the same as defined in [Section 3](https://github.com/ajzett/Gilbo-API/wiki/Intro-to-Stats). 

`equippable.stat_changes` will return a list of the changes being made to stats while the item is equipped.

> #### Locating stats
> The class `stat_sheet` allows you to look through an instance of `equippable(item)`'s `stat_change` field. For example, `equippable.stat_changes[Stat_Sheet.health]` will return the health buff of an item.

> #### Creativity
> Potentially, one could create a subclass of `equippable(item)` and define a special effect for it, outside of just stat changes. 
> The use of events would allow the entity object it is attached to to be updated to use this effect.

### Weapon
```
def __init__(self, name, dscrpt, val, dmg, linked_attacks, hp=0, stren=0, armr=0, agil=0, pwr=0):
        super().__init__(name, dscrpt, val, hp, stren, armr, agil, pwr)
        self.item_dict['type'] = Item_Types.weapon
        self.item_dict['linked_attack_list'] = linked_attacks
```
The only difference between a `weapon(equippable)` and `equippable(item)` is a list of attacks that a weapon has the capacity to use. These are used primarily in the `battle_manager`. 

Attacks will be covered more in-depth in [Section 9](https://github.com/ajzett/Gilbo-API/wiki/Attacks-and-Ammo).

### Armor
Armor is exactly the same as `equippable(item)`, except it exists to determine if there is something on the equipped list that should be unequipped. This was covered in [Section 4](https://github.com/ajzett/Gilbo-API/wiki/Types-of-Inventories).

> #### Creativity
> It is possible to create a new class of item to allow the equipping of more gear. For example, to create a `shield` class, we might write the following:
> ```
> class shield(weapon):
>    def __init__(self, name, dscrpt, val, dmg, linked_attacks, hp=0, stren=0, armr=0, agil=0, pwr=0):
>        super().__init__(name, dscrpt, val, hp, stren, armr, agil, pwr)
>        self.item_dict['type'] = Item_Types.shield
>        self.item_dict['linked_attack_list'] = linked_attacks
> ```