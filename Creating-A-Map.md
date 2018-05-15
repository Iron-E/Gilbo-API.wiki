When making a game, managing locations and an entity's position throughout them is one of the more difficult things to do. Gilbo provides a solution to this issue, with the `location_manager` and `array_map` classes.

## The Array Map
```
class array_map(ABC):
    def __init__(self, name):
        self.map_dict = {'map_id': name}
        self.map_dict['map_layout'] = None
```
`array_map(abc)` is an abstract class, which means it must be used to create subclasses before initialization. This is because of the specificity that is required of each map in order to provide a unique experience.

It has one property, `array_map.layout`, which you will use to set the layout of the map.

Additionally, it has one method, `send_data()`, which is what you will use to write to the player depending on the tile they step on.

> #### Tile Definitions
> Graphical tiles have already been defined for you in the class `Tiles(IntEnum)`. This is what will be used in order to display maps with Unicode graphics. Without using this class, no graphics will be displayed.

### `array_map` Subclass Example
```
class test_matrix_map(G.array_map):
    def __init__(self, name):
        super().__init__(name)

    def send_data(self, tile, plyr=False):
        clr_console()       
        # if til == [0, 1]:
        #     if plyr is True:
        #         print('You walk forward, and see a massive tree. You step closer.')
        #     return True
        # elif til == [0, 2]:
        #     if player is True:
        #         print('A wide river halts your progress down this path.')
        #     return False
```

CONTINUE HERE