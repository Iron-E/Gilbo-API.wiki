Before creating an entity, you have to decide what kind of entity you want to create. There are many different classes of entities that branch off of each other, and each one is more specific than the last. These are the distinctions of entities:

## Entity
`entity(ABC)` is an abstract class, and therefore cannot be directly instantiated. This class defines the methods, fields, and properties that will be universally used by all entities. 

```
class entity(ABC):
    def __init__(self, name, location, x, y):
```

All entities require a name, location (more on that later), and an X/Y coordinate within that location. 

> #### Coordinates in Gilbo
> Although python uses example_matrix[Y, X] to index values, I have written all of the methods in Gilbo to allow example_matrix[X, Y], to make it easier on the brain.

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

## Battler

## Player