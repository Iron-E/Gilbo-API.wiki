When making a game, managing locations and an entity's position throughout them is one of the more difficult things to do. Gilbo provides a solution to this issue, with the `location_manager` and `array_map` classes.

The `location_manager` is covered in [Section 7](https://github.com/ajzett/Gilbo-API/wiki/Using-the-Location-Manager).

## The Array Map
```
class array_map(ABC):
    def __init__(self, name):
        self.map_dict = {'map_id': name}
        self.map_dict['map_layout'] = None
```
`array_map(abc)` is an abstract class, which means it must be used to create subclasses before initialization. This is because of the specificity that is required of each map in order to provide a unique experience.

It has one property, `array_map.layout`, which you will use to set the layout of the map.

> #### Tile Definitions
> Graphical tiles have already been defined for you in the class `Tiles(IntEnum)`. This is what will be used in order to display maps with Unicode graphics. Without using this class, no graphics will be displayed.

Additionally, it has one method, `send_data()`, which is what you will use to write to the player depending on the tile they step on.

***

### `array_map` Subclass Example
```
class test_array_map(G.array_map):
    def __init__(self, name):
        super().__init__(name)

    def send_data(self, til, plyr=False):
        clr_console()       
        if til == [0, 1]:
            if plyr is True:
                Write('You walk forward, and see a massive tree. You step closer.')
            return True
        elif til == [0, 2]:
            if player is True:
                write('A wide river halts your progress down this path.')
            return False

test1 = test_matrix_map('example map')
```
This is an example of the creation of an `array_map` subclass, and its initialization. The method -- `test_array_map.send_data()` -- has two argument. One is `til`, which is the argument responsible for the tile that is passed to the method (in [x, y] notation). You can use this to determine what happens when something steps on this tile. Returning `True` will let the entity move to the tile, while returning `False` will prevent movement.

The second is `plyr`, which signifies if the player is the entity that is being moved. This allows text to show only when the player is moving, rather than when entities in general move.

After initialization, the only thing left to do is to define its layout.
```
test1.layout = G.np.array([[G.Tiles.Grass, G.Tiles.Grass, G.Tiles.Grass, G.Tiles.Grass], [G.Tiles.Grass, G.Tiles.Building, G.Tiles.Mountain, G.Tiles.Mountain]])
```
From here, we can tell a few things. Firstly, that this is an array with two rows and four columns.

> #### Row and Column Equality
> While the amount of rows and columns do not have to be equal, the amount of columns in each row must be equal. For example, the following grid would generate an error:
>
> | 1 | 1 |
> |---|---|
> | 1 |   |

We can also tell what tiles are where. We can tell (following [x, y]) that on tile [3, 0] there is grass. However, on tile [3, 1] there is a mountain. This will be used to draw the map with the `location_manager`.