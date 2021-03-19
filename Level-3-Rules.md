# Current Rules

* Initial conditions: 3 scouts, 4 shipyards, 0 CP, 7x7 board, player 1 at (3,0) and player 2 at (3,6)

* Loop: movement 1, movement 2, movement 3, combat, economic

* Things you can buy: scouts, attack / defense / movement tech

* Combat: all rules apply except there is no screening (and there is no tactics)

## "Gotchas"

* During combat, you can't attack a colony until all ships have been destroyed

* (Add more gotchas here if you know of any)

# Game State

## Full Game State

```
game_state = {
    'turn': 4,
    'board_size': [7, 7]
    'phase': 'Combat', # Can be 'Movement', 'Economic', or 'Combat'
    'round': None, # if the phase is movement, then round is 1, 2, or 3
    'current_player': 1, # number of player whose turn it is (or whose ship is attacking during battle),
    'winner': None,
    'players': {
        1: {'cp': 9,
            'homeworld': {'coords': (3,0), 'type': 'Homeworld', 'hits_left': 2, 'turn_created': 0},
            'units': [
                {'coords': (5,3), 'type': 'Scout', 'num': 1, 'hits_left': 1, 'turn_created': 0,
                    'technology': {
                        'attack': 1,
                        'defense': 0,
                        'movement': 3
                    }
                },
                {'coords': (5,3), 'type': 'Colony', 'hits_left': 1, 'turn created': 2}
                {'coords': (1,2), 'type': 'Destroyer', 'num': 1, 'hits_left': 1, 'turn_created': 3,
                    'technology': {
                        'attack': 0,
                        'defense': 0,
                        'movement': 2
                    }
                },
            'technology': {'attack': 1, 'defense': 0, 'movement': 3, 'shipsize': 1}
        },
        2: {'cp': 15,
            'homeworld': {'coords': (3,6), 'type': 'Homeworld', 'hits_left': 3, 'turn_created': 0},
            'units': [
                {'coords': (1,2), 'type': 'Scout', 'num': 1, 'hits_left': 1, 'turn_created': 0,
                    'technology': {
                        'attack': 1,
                        'defense': 0,
                        'movement': 1
                    }
                },
                {'coords': (5,3), 'type': 'Scout', 'num': 2, 'hits_left': 1, 'turn_created': 0,
                    'technology': {
                        'attack': 1,
                        'defense': 0,
                        'movement': 1
                    }
                },
                {'coords': (5,3), 'type': 'Colony', 'hits_left': 3,'turn_created': 1},
                {'coords': (1,2), 'type': 'Battlecruiser', 'num': 1, 'hits_left': 1, 'turn_created': 3,
                    'technology': {
                        'attack': 0,
                        'defense': 0,
                        'movement': 1
                    }
                },
            'technology': {'attack': 1, 'defense': 0, 'movement': 1, 'shipsize': 1}
    },
    'planets': [(3,0), (3,6)],
    'unit_data': {
        'Battleship': {'cp_cost': 20, 'hullsize': 3, 'shipsize_needed': 5, 'tactics': 5, 'attack': 5, 'defense': 2, 'maintenance': 3},
        'Battlecruiser': {'cp_cost': 15, 'hullsize': 2, 'shipsize_needed': 4, 'tactics': 4, 'attack': 5, 'defense': 1, 'maintenance': 2},
        'Cruiser': {'cp_cost': 12, 'hullsize': 2, 'shipsize_needed': 3, 'tactics': 3, 'attack': 4, 'defense': 1, 'maintenance': 2},
        'Destroyer': {'cp_cost': 9, 'hullsize': 1, 'shipsize_needed': 2, 'tactics': 2, 'attack': 4, 'defense': 0, 'maintenance': 1},
        'Dreadnaught': {'cp_cost': 24, 'hullsize': 3, 'shipsize_needed': 6, 'tactics': 5, 'attack': 6, 'defense': 3, 'maintenance': 3},
        'Scout': {'cp_cost': 6, 'hullsize': 1, 'shipsize_needed': 1, 'tactics': 1, 'attack': 3, 'defense': 0, 'maintenance': 1},
        'Shipyard': {'cp_cost': 3, 'hullsize': 1, 'shipsize_needed': 1, 'tactics': 3, 'attack': 3, 'defense': 0,, 'maintenance': 0},
        'Decoy': {'cp_cost': 1, 'hullsize': 0, 'shipsize_needed': 1, 'tactics': 0, 'attack': 0, 'defense': 0, 'maintenance': 0},
        'Colonyship': {'cp_cost': 8, 'hullsize': 1, 'shipsize_needed': 1, 'tactics': 0, 'attack': 0, 'defense': 0, 'maintenance': 0},
        'Base': {'cp_cost': 12, 'hullsize': 3, 'shipsize_needed': 2, 'tactics': 5, 'attack': 7, 'defense': 2, 'maintenance': 0},
    },
    'technology_data': {
        # lists containing price to purchase the next level level
        'shipsize': [0, 10, 15, 20, 25, 30],
        'attack': [20, 30, 40],
        'defense': [20, 30, 40],
        'movement': [0, 20, 30, 40, 40, 40],
        'shipyard': [0, 20, 30]
    }
}
```
## Hidden Game States

`hidden_game_state` - has all the information except for planet locations, the opponent's CP, and the type / hits_left / technology of the opponent's units. (The opponent's units are still in array form, and you can see their locations, but that's it -- you don't know anything else about them.)

# Combat State

`combat_state` is a dictionary in the form `coordinates : combat_order`

Here is an example:
 
```
combat_state = {
    (1,2): [{'player': 2, 'type': 'Battlecruiser', 'num': 1, 'hits_left': 1, 'technology': {'attack': 1, 'defense': 1, 'movement': 3}},
            {'player': 1, 'type': 'Scout', 'num': 1, 'hits_left': 1, 'technology': {'attack': 0, 'defense': 0, 'movement': 2}},
            {'player': 2, 'type': 'Scout', 'num': 2, 'hits_left': 1, 'technology': {'attack': 1, 'defense': 0, 'movement': 1},
            {'player': 2, 'type': 'Scout', 'num': 3, 'hits_left': 1, 'technology': {'attack': 1, 'defense': 1, 'movement': 1}}],
    (2,2): [{'player': 1, 'type': 'Battlecruiser', 'num': 2, 'hits_left': 1, 'technology': {'attack': 0, 'defense': 1, 'movement': 1}},
            {'player': 1, 'type': 'Battlecruiser', 'num': 1, 'hits_left': 1, 'technology': {'attack': 0, 'defense': 0, 'movement': 1}},
            {'player': 2, 'type': 'Scout', 'num': 1, 'hits_left': 1, 'technology': {'attack': 0, 'defense': 0, 'movement': 2}},
            {'player': 2, 'type': 'Scout', 'num': 4, 'hits_left': 1, 'technology': {'attack': 0, 'defense': 1, 'movement': 3}}]
}
```

# Strategy Template

```
class StrategyTemplate:

    def __init__(self, player_number):
        self.player_number = player_number

    def decide_ship_movement(self, unit_type, unit_num, hidden_game_state):
        # return a translation: either (0,0), (1,0), (-1,0), (0,1), or (0,-1)

    def decide_which_unit_to_attack(self, combat_state, game_state, coords, attacker_type, attacker_num):

        # return (type, num) of unit to attack

    def decide_purchases(self, game_state):
        # example:
        # return {
        #    'technology': ['shipsize', 'defense'],
        #    'units': [
        #        {'type': 'Scout', 'coords': (3,1)},
        #        {'type': 'Scout', 'coords': (3,1)},
        #        {'type': 'Destroyer', 'coords': (5,7)},
        #    ]
        # note that 'coords' must coincide with the coords of an existing colony

    def decide_removal(self, hidden_game_state):
        # return (type, num) of ship to remove
```