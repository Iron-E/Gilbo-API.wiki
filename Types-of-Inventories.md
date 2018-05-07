The inventory class `item_collection(ABC)` and its subclasses are what we will use in order to keep track of what entities have what objects. Potentially, an inventory could be reused for multiple entities, as long as no items are added to it.

For creation and types of items, see [Section 5](https://github.com/ajzett/Gilbo-API/wiki/Types-of-Items).

## Basic Collection
```
class item_collection(ABC):
    def __init__(self, coin, items=list()):
        self.collect_dict = {'collection': items}

```
`item_collection(ABC)` is an abstract class. It takes two arguments, `coin`, which is the amount of currency present, and `items`, which is a `list()` of items that are in the collection. However, none are required to initialize a collection. 

`item_collection(ABC)` has two methods and three properties.
```
def add_item(self, itm, amnt=1):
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
        self.collect_dict['currency'] += value
```
For example, to add 5 to the vendor's currency amount, one would type:
```
> item_collection.coin = 5
```

> #### Subtracting Money
> The easiest way to subtract money is to just set the number to be negative. The line,
> ```
> item_collection.coin = -5
> ```
> will remove 5 currency from the collection.

## Vendor Collection

## Battler Collection

## Player Collection 