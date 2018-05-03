# Types of Entities
Before creating an entity, you have to decide what kind of entity you want to create. There are many different classes of entities that branch off of each other, and each one is more specific than the last. These are the distinctions of entities:

### Entity
`entity(ABC)` is an abstract class, and therefore cannot be directly instantiated. This class defines the methods, fields, and properties that will be universally used by all entities. 

```
class entity(ABC):
    def __init__(self, name, location, x, y):
```

All entities require a name, location (more on that later), and an X/Y coordinate within that location. 

> Note: Although python uses example_matrix[Y, X] to index values, I have written all of the methods in Gilbo to allow example_matrix[X, Y], to make it easier on the brain.

From there, you can call the name of a character with `entity.name`, and set it with using that property. The only other property for _all_ entities is `entity.location`, which will return a list comprised of the location and coordinates that the player. 

> Although it isn't required to reference this list yourself, as everything for the average user has been pre-written, you can find the items in the list very easily using enumerators. The class `Locate_Entity` has four enums which can be referenced. `mapid` returns the location that you have set, `coordinates` returns a list of the coordinates that the entity is on, and `x_cord` and `y_cord` return the x-coordinate and y-coordinate respectively.

