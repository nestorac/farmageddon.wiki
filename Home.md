# Features

* Movement is not limited, there are no cells, you can move an amount of meters.
* We need some luck, but not not too much. The game implements some randomness.
* Units have parameters (strenght, accuracy, etc.).
* Units cost some amount of points.

# Decisions to make

* Which era is represented in the game?

# Before the match starts

1. Choose how many players will participate
1. Choose how many points can you (both) spend
1. Choose what formations you both want, each formation is composed by many units, privately
1. Deploy the units, one unit a time

# Game Play Loop

1. Analyse the current position
  1. Help the players make the best decisions, using some tools
1. Move units
1. Attack
1. End turn