# TODO

* We have to state clear that the basic unit in this game is a formation, containing many units.
* We should manipulate the action bar, to modify the order of actions.

# Return to basic

We take out all the unnecessary stuff, we focus on the basic: enjoy a game where we test our strategies. The strategy is an abstract concept, it's not deterministic like in chess. It's not always fair, it's just: strategy. We let the computer do all the boring calculations, we are presented position analysis, movement markers... let's say, the game helps us focus on strategy. AI analysis can help us improve our strategy.

# Features

* Movement is not limited, there are no cells, you can move an amount of meters.
* We need some luck, but not not too much. The game implements some randomness.
* Units have parameters (strenght, accuracy, etc.).
* Units cost some amount of points.
* Movements and actions can be reversed, in the same turn (Ctrl+Z)

# Decisions to make

* Which era is represented in the game?

# Before the match starts

1. Choose how many players will participate
1. Choose how many points can you (both) spend
1. Choose what formations you both want, each formation is composed by many units, privately.
1. The number of units in each formation can be chosen from a fixed number, like 10, 20, 30, but not 13, and we can also choose the shape of the formation, like squared, rectangle, triangle...
1. Deploy the units, one unit a time.

# Game Play Loop

1. Analyse the current position
  1. Help the players make the best decisions, using some tools
1. Play cards
1. Move units
1. Attack
1. End turn