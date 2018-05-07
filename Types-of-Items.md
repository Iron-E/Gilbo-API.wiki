Items are the bread and butter of every RPG. And, they are responsible for progression in Gilbo. Items can either be random pieces of junk worth money, something to deliver for a quest, or items to be equipped and boost your stats. The only one type of item can be equipped at a time, although the types of items you can equip are easily expanded for whatever project you might be working on.

## Basic Item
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