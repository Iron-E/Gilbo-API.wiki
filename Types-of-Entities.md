Before creating an entity, you have to decide what kind of entity you want to create. There are many different classes of entities that branch off of each other, and each one is more specific than the last. These are the distinctions of entities:

## Entity
`entity(ABC)` is an abstract class, and therefore cannot be directly instantiated. This class defines the methods, fields, and properties that will be universally used by all entities. 

```
class entity(ABC):
    def __init__(self, name, location, x, y):
```

All entities require a name, location (more on that later), and an X/Y coordinate within that location. 

> #### Coordinates in Gilbo
> Although python uses example_matrix[Y, X] to index values, all of the methods in Gilbo have been written to allow example_matrix[X, Y], in order to make it easier on the brain.

From there, you can call the name of a character with `entity.name`, and set it with using that property. The only other property for _all_ entities is `entity.location`, which will return a list comprised of the location and coordinates that the player. 

> #### Entity Location Enums
> Although it isn't required to reference this list yourself, as everything for the average user has been pre-written, you can find the items in the list very easily using enumerators. 
> The class `Locate_Entity` has four enums which can be referenced. `mapid` returns the location that you have set, `coordinates` returns a list of the coordinates that the entity is on, and `x_cord` and `y_cord` return the x-coordinate and y-coordinate respectively.
> For example, to return the coordinates of entity "john", you would enter 
> ```
> john.location[Locate_Entity.coordinates]
> ```

## NPC
`NPC(entity)` is your average non-player character. They have no inventory, no money, and no capability to be battled. Any appearance of inventory, wealth, or battle is fabricated based on the story of the game that you create. These will be the majority of the entities that you create in Gilbo. 

```
class NPC(entity):
    def __init__(self, name, location, x, y):
        super().__init__(name, location, x, y)
        self.dialogue_dict = {}

    def add_dialogue(self, diag_name, diag_content):
        self.dialogue_dict.update({diag_name: diag_content})

    def say(self, diag_name):
        for i in range(len(self.dialogue_dict[diag_name])):
            write(self.dialogue_dict[diag_name][i])
```

### Dialogue
The only differences between `entity(ABC)` and `NPC(entity)` are the two methods relating to dialogue management, `add_dialogue` and `type_dialogue`. You can add dialogue to an NPC for them to say later by giving that line of dialogue a name, and then defining what the line is. For example, to add a line of dialogue, you can type:
```
NPC.add_dialogue('give_quest', 'I need your help!')
```
That will add a line of dialogue for this NPC called `give_quest`, and when told to say it, the the console will type out "I need your help!".

> #### Multiple Lines of Dialogue
> You can also pass a list of things to say in a row, and the write() function will still be able to understand it. That way, you can make long paragraphs with spaces in-between without having to define a million lines of dialogue. that looks like this: 
> ```
> NPC.add_dialogue('give_quest', ['I need your help!', 'Somebody stole my wallet!'])
> ```

To write a piece of dialogue (for example, the `give_quest` we just created), you write:
```
NPC.say('give_quest')
```
This will type out "I need your help!" into the console.

NPCs are an easy way to begin to work in Gilbo, seeing as they don't require the creation of other classes in order to instantiate. 

## Vendor
Vendors in and of themselves don't have all of the code to be a vendor in-game. For that, they need a vendor's inventory (`vendor_collection`— more on that later). However, they contain just enough code to be able to perform their duties given that type of inventory. 
```
class vendor(entity):
    def __init__(self, name, location, x, y, inv, coin):
        super().__init__(name, location, x, y)
        self.entity_dict['inventory'] = inv
        self.entity_dict['currency'] = coin
``` 
`vendor(entity)` contains two new objects which will be present for all other entities: an inventory (see [Section 4](https://github.com/ajzett/Gilbo-API/wiki/Types-of-Inventories)) and money (noted here as "coin", and then "currency"). Coin is used to exchange goods (more on that in [Section 5](https://github.com/ajzett/Gilbo-API/wiki/Types-of-Items)).

`vendor(entity)` has three properties: two getters, and one setter.

The two getters are:
```
@property
    def coin(self):
        return self.entity_dict['currency']

@property
    def collection(self):
        return self.entity_dict['inventory']
```
So, `vendor.coin` will return how much money the particular vendor you specify has, and `vendor.collection` will return the vendor's inventory object. This allows you to easily perform functions on a specific entity's inventory without having to remember whose inventory is whose, just the name of the entity you want to manipulate.

The setter is for `coin`:
```
@coin.setter
    def coin(self, value):
        self.entity_dict['currency'] += value
```
For example, to add 5 to the vendor's currency amount, one would type:
```
vendor.coin = 5
```

> #### Subtracting Money
> The easiest way to subtract money is to just set the number to be negative. The line,
> ```
> vendor.coin = -5
> ```
> will remove 5 currency from the vendor.

## Battler
The battler is the first entity class down the line that has combat capabilities. 
```
class battler(vendor):
    def __init__(self, name, location, x, y, inv, coin, stats):
        super().__init__(name, location, x, y, inv, coin)
        self.entity_dict['stats'] = stats
```
The new object that allows the battler to take part in combat is `stats`, which is a list of attributes for a character (more on that in [Section 3](https://github.com/ajzett/Gilbo-API/wiki/Intro-to-Stats)). However, when instantiating a battler, because you must use `battler_collection` as its inventory, or else it will throw exceptions.

The battler has two properties. `battler.stats` will return the stat object you specified during the instantiation, and `battler.attacks` will return a list of attacks linked to the battler's equipped weapon (more on this in [Section 4](https://github.com/ajzett/Gilbo-API/wiki/Types-of-Inventories)).

## Player
The only difference between `player(battler)` and `battler(vendor)` is an event handler, which sends the player's location to `location_manager`. This is for the purpose of identifying the player on the map, which will be covered further in [Section 7](https://github.com/ajzett/Gilbo-API/wiki/Using-the-location_manager). The handler looks like this:
```
def sub_chk_pos(self, sender, **kwargs):
        sender.player_pos = self.location
```
> #### Multiple Players
> There should only ever be **one** `player(battler)` object in your code. Any more than that, and there may be unforeseen errors. 