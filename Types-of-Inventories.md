The inventory class `item_collection(ABC)` and its subclasses are what we will use in order to keep track of what entities have what objects. Potentially, an inventory could be reused for multiple entities, as long as no items are added to it.

For creation and types of items, see [Section 5](https://github.com/ajzett/Gilbo-API/wiki/Types-of-Items).

## Basic Collection
```
class item_collection(ABC):
    def __init__(self, coin, items=list()):
        self.collect_dict = {'collection': items}

```
`item_collection(ABC)` is an abstract class. It takes two arguments, `coin`, which is the amount of currency present, and `items`, which is a `list()` of items that are in the collection. However, none are required to initialize a collection. 

> #### Infinite Coin
> You can set `coin` to `Enumerators.infinite_coin` in order to skip checks to see if a collection possesses enough money to make a transaction. This is useful for vendors, where you may want them to be able to trade whether or not they have enough money. Example (although the class wouldn't initialize, because it's abstract):
> ```
> test = item_collection(Enumerators.infinite_coin)
> ```

`item_collection(ABC)` has two methods and three properties.
```
def add_item(self, itm, amnt=Enumerators.items_to_modify):
        for i in range(amnt):
            self.items.append(itm)
```
The two arguments for `item_collection.add_item()` are `itm`, and `amnt`. `itm` asks for the item that you would like to add to the inventory, and `amnt` asks for the amount of the item you would like to add. 

`item_collection.rem_item()` has identical syntax, except it removes items from an inventory, instead of adding them.

`item_collection.items` will return the list of items in the collection class.

`item_collection.coin` returns the amount of currency the inventory possesses. 

The setter is for `coin`:
```
@coin.setter
    def coin(self, value):
        if self.coin != Enumerators.infinite_coin:
            self.collect_dict['currency'] += value
```
For example, to add 5 to the vendor's currency amount, one would type:
```
item_collection.coin = 5
```

> #### Subtracting Money
> The easiest way to subtract money is to just set the number to be negative. The line,
> ```
> item_collection.coin = -5
> ```
> will remove 5 currency from the collection.

## Vendor Collection
```
class vendor_collection(item_collection):
    def __init__(self, coin, items=list()):
        super().__init__(coin, items)
        self.collect_dict['Error_No_Exist'] = "That item doesn't exist in this inventory."
```
`vendor_collection(item_collection).__init__()` is exactly the same as `item_collection(ABC).__init__`, except for the addition of one error message: `vendor_collection(item_collection).Error_No_Exist`. If you want the message to say something else, edit the text that `Error_No_Exist` is set to be equal to.

Other than the `__init__()`, the vendor_collection contains one method important for vendors: `swap_item()`. This method defines how to trade an item with another entity for `coin`.
```
def swap_item(self, swapee, itm, count=Enumerators.items_to_modify):
        if itm in self.items:
            for i in range(count):
                if swapee.collection.coin >= (itm.value * count):
                    # Swap items
                    swapee.collection.add_item(itm)
                    self.rem_item(itm)
                    # Swap coin
                    swapee.collection.coin = (itm.value * -1)
                    self.coin = itm.value
                else:
                    print(swapee.name + " ran out of money.")
        else:
            self.collect_dict['Error_No_Exist']
```
The three arguments of the method are `swapee`, `itm`, and `count`. `swapee` asks for the entity you would like to swap with, `itm` asks for the itm you want to trade, and `count` asks for the amount of the item. If the entity you are trying to trade with does not have enough money, the trade will not occur.

> #### Collections and Entities
> Every entity type (that requires a collection) has a corresponding collection. For example, `vendor(entity)` has `vendor_collection(item_collection)`, and `battler(vendor)` has `battler_collection(vendor_collection)`. Make sure to pass the correct inventory to the correct entity type.

## Battler Collection
```
class battler_collection(item_collection):
    def __init__(self, coin, items, equipped=list()):
        super().__init__(coin, items)
        self.collect_dict['on_entity'] = equipped
        self.collect_dict['Errors'] = "Couldn't equip item."
```
`battler_collection(item_collection)` takes the same arguments as `item_collection(ABC)`. 

However, buried in the __init__() is a small method that builds the stats of all entities the class is attached to.
```
if len(self.equipped) > 0:
            self.update_stats(self.item_stats)
```
This doesn't have to be touched, and will work in the background upon initialization.

This class has many methods and properties, which will let it work in battle. 
```
@property
def item_stats(self):
        temp = [0, 0, 0, 0, 0]
        for i in range(len(self.equipped)):
            temp = [temp[j] + self.equipped[i].stat_changes[j] for j in range(len(temp))]

        return temp
```
This property builds the stat changes for all equipped items. This is used to update stats.

```
def update_stats(self, stat_list):
        pub_stat_change.send(sender=self, changes=self.item_stats)
```
This function publishes an event to update the stats of any entity that the collection is attached to.

```
def equip(self, itm):
        try:
            if itm in self.items:
                for i in range(len(self.equipped)):
                    if itm.__class__ == self.equipped[i].__class__:
                        del self.equipped[i]

            self.equipped.append(itm)
            self.update_stats(self.item_stats)

        except AttributeError:
            print(self.collect_dict['Errors'])
```
`battler_collection.equip()` takes one argument, `itm`, which is where you define what item (that exists in your collection) you want to equip. It then checks if you already have an item of that type equipped, and if so, it unequips that item. After that, it updates your stats.

```
def move_item(self, itm, movee):
        if self.rem_item(itm) is True:
            movee.collection.add_item(itm)
```
This function takes two arguments: `itm` and `movee`. `itm` works as it does in `battler_collection.equip`, and `movee` is the variable used to define what entity you would like to move the object to.

This function is intended to be used for looting. The reason `vendor_collection.swap_item()` isn't used is because you don't require currency to loot an enemy.

## Player Collection 
`player_collection(battler_collection, vendor_collection)` inherits from both `vendor_collection(item_collection)` and `battler_collection(item_collection)`, giving it the methods and properties from both. 
```
class player_collection(battler_collection, vendor_collection):
    def __init__(self, coin, items, equipped=list()):
        super().__init__(coin, items, equipped)
```
It takes the same arguments as `battler_collection(item_collection)`. 

The only addition to these classes is one line in `add_item()`.
```
def add_item(self, itm, amnt=Enumerators.items_to_modify):
        for i in range(amnt):
            self.items.append(itm)

        pub_item_obtained.send(sender=self, itms=self.items)
```
`pub_item_obtained.send()` is intended for use with quests, in order to advance them to different stages. However, it could be used with maps as well. 