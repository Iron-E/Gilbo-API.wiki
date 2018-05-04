Unlike the many classes that inherit `entity(ABC)`, there is only one class for stats.

## The Stat Class
```
class battler_stats:
    def __init__(self, hp, stren, armr, agil, pwr):
        self.stat_dict = {}
        self.stat_dict['hp'] = hp
        self.stat_dict['max_hp'] = hp
        self.stat_dict['strength'] = stren
        self.stat_dict['armor'] = armr
        self.stat_dict['agility'] = agil
        self.stat_dict['power'] = pwr
```
`battler_stats` requires 5 arguments: health (HP), strength (stren), armor (armr), agility (agil), and power (pwr).

Additionally, `battler_stats` has properties for each of these fields:
- `battler_stats.health` returns the current health of the entity the stat sheet is attached to.
- `battler_stats.max_health` returns the maximum health of the entity the stat sheet is attached to.
- `battler_stats.stren` returns the strength value specified during initialization.
- `battler_stats.armor` returns the armor value specified during initialization.
- `battler_stats.agility` returns the agility value specified during initialization.
- `battler_stats.power` returns the power value specified during initialization.

## The Use of Stats
**Health** is used to determine whether or not the player is alive in combat.

**Strength** is used in calculating damage during combat.

**Armor** is used in calculating defense in combat.

**Agility** determines two things:
1. Critical hit rate
2. Chance to dodge

**Power** determines how many turns an entity has in combat.

There will be more on individual stat use during combat in [Section 10](https://github.com/ajzett/Gilbo-API/wiki/Combat).