The inventory class `item_collection(ABC)` and its subclasses are what we will use in order to keep track of what entities have what objects. Potentially, an inventory could be reused for multiple entities, as long as no items are added to it.

For creation and types of items, see [Section 5](https://github.com/ajzett/Gilbo-API/wiki/Types-of-Items).

## Basic Collection
```
class item_collection(ABC):
    def __init__(self, items=list()):
        self.collect_dict = {'collection': items}
```
`item_collection(ABC)` is an abstract class. It takes one argument, `items`, which is a `list()` of items that are in the collection. However, none are required to initialize a collection. 

`item_collection(ABC)` has two methods and one property.
```
def add_item(self, itm, amnt=1):
        for i in range(amnt):
            self.items.append(itm)
```
The two arguments for `item_collection.add_item()` are `itm`, and `amnt`. `itm` asks for the item that you would like to add to the inventory, and `amnt` asks for the amount of the item you would like to add. 

`item_collection.rem_item()` has identical syntax, except it removes items from an inventory, instead of adding them.

Finally, `item_collection.items` will return the list of items in the collection class.

## Vendor Collection

## Battler Collection

## Player Collection 