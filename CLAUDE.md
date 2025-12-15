# pyrisk

A Python implementation of a Risk board game variant designed for AI play.

## Project Structure

```
pyrisk/
├── pyrisk.py       # Main entry point, CLI argument parsing
├── game.py         # Game logic, turn management, combat resolution
├── player.py       # Player class with territory/force tracking
├── territory.py    # Territory, Area, and World classes
├── world.py        # Map data: connections, areas, ASCII art display
├── display.py      # Curses-based display and logging
└── ai/
    ├── __init__.py # AI base class with simulation methods
    ├── stupid.py   # StupidAI: random play
    ├── better.py   # BetterAI: continent-priority strategy
    ├── chron.py    # ChronAI: advanced pathfinding/planning
    └── al.py       # AlAI: fixed continent priority order
```

## Dependencies

No external dependencies required. Uses only Python standard library:
- `curses` - ncurses display
- `logging`, `random`, `collections`, `argparse`, `re`, `importlib`, `time`, `copy`

## Running

```bash
# Run a game with curses display
python3 pyrisk.py StupidAI BetterAI

# Multiple instances of same AI
python3 pyrisk.py StupidAI*3

# Run without curses (console mode)
python3 pyrisk.py --nocurses StupidAI StupidAI

# Run multiple games
python3 pyrisk.py -g 10 BetterAI ChronAI

# Set random seed for reproducibility
python3 pyrisk.py -s 42 StupidAI StupidAI

# See all options
python3 pyrisk.py --help
```

## Creating an AI

Create a new file `ai/yourname.py` with a class `YournameAI` extending `AI`:

```python
from ai import AI

class YournameAI(AI):
    def initial_placement(self, empty, remaining):
        # Return a territory from `empty` if not None, else one you own
        pass

    def reinforce(self, available):
        # Return dict of {territory: count} summing to `available`
        pass

    def attack(self):
        # Yield (src, dest, atk_strategy, move_strategy) tuples
        pass

    def freemove(self):
        # Return (src, dest, count) or None
        return None
```

The AI base class provides:
- `self.player` - current player object
- `self.game` - game state
- `self.world` - world map with territories and areas
- `self.simulate(n_atk, n_def)` - returns (win_prob, avg_atk_survive, avg_def_survive)

## Game Rules

- 2-5 players, starting with `35 - 5*players` armies
- Initial placement: claim territories one at a time, then reinforce
- Each turn: `3 + territories/3` reinforcements + continent bonuses
- Combat: attacker up to 3 dice, defender up to 2 dice, highest pairs compared
- One free move at end of turn
- Victory by world domination
