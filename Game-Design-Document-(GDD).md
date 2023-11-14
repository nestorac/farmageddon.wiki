# Overview

## Concept

### Pitch the game in 300 characters

Turn based strategy game. The gameplay is based on layers, where the armies interact between them. We have four layers: underground, ground, sky and space. Some units can interact between layers, helping or attacking, for example, some flying units in the sky layer can attack units placed on the ground (layer). It should be fun, not realistic. The game has a cartoon funny aesthetic, a clear and original identity, like Worms.

### What is the genre?

Turn Based Strategy (TBS).

## Style

### What is the visual style?

Cartoon. Cell Shading.

### Is the game going to be 2D or 3D?

3D.

### What is the game flow and feel like?

It's funny, with a simple gameplay.

## Features

### What is the main mechanic?

* There is MAGIC.
* Turn-based.
* Not grid-based, the game accepts all possible positions for each unit.
* Hit, miss, and critical chance.
* Unit formation is fundamental in how combat plays.
* Some randomness.
* Turns and actions can be undone.
* From the beginning, the game tends to be balanced, but, as the game continues, the balance slowly tends to fall to one side. Let's say, the beginning is slow, but the game gets faster, turn by turn.
* We use cards to make the natural balance of the game more unstable with each turn.
  * We start with three cards, then we earn one card each turn.
  * We can use as many cards as we want in each turn, but remember, we only receive one card in each turn.
  * We can discard as many cards as we like.
  * We still need to talk about how discarding cards will work and how many cards. Freddy proposes a maximum of 5 cards in a hand, needing to discard at least two to have three cards.
  * The algorithm will select cards that are useful for each player against the other. We want to increase unbalance as the game goes on.
* There will be random natural disasters like tsunamis, volcanoes, meteors...
* We should be able to choose victory conditions before we start (but they could change somehow, nothing is for sure in this game).
* Sometimes magic potions appear randomly, if we capture them moving a unit above. They have (sometimes unpredictable) effects.
* We should include a timer, like in chess.
* In the map, there are some areas that can be captured. Each turn that the area is captured, your units will get a buff. While the area is captured by a unit, this unit's members are divided by half.

### Victory conditions

* Default victory condition. Destroy the enemy.
* Victory by areas. There are some areas (1-5), if you control them, you win. When yo send some units to defend an area, they lose some members, because they start working to get some benefits.

This game has four factions.

## The Eras

Certainly! Here is the translation of the previous message into English:

The eras of cartoons are typically classified as follows:

(simplify, up to four/five eras)

1. **Silent Era:** Beginnings until the late 1920s. Characterized by silent cartoons, such as the early works of Walt Disney and Max Fleischer.
2. **Golden Age:** 1930s to the mid-1950s. Marked by the popularity of iconic characters like Mickey Mouse, Bugs Bunny, and Popeye, as well as the first animated feature films like "Snow White and the Seven Dwarfs."
3. **Silver Age:** Late 1950s to the 1960s. Characterized by the introduction of new characters and styles, such as Chuck Jones' Looney Tunes and the emergence of animated TV shows.
4. **Bronze Age:** 1970s to early 1980s. A period of experimentation with styles and formats, including the rise of Japanese animation (anime) in the West.
5. **Renaissance Era:** Late 1980s to early 2000s. A resurgence of animated films with successes like "The Little Mermaid," "The Lion King," and "Beauty and the Beast."
6. **Digital Age:** Early 2000s to 2015. Increased use of computer animation and the expansion of animation on online streaming platforms.
7. **Decadence** From 2015 to the present. Politics rule culture, resulting in an era of cultural decadence. Radical feminism, polygamy, multirracism...

# Units

We should define different units, the basics and tags that modify their stats.

For example, chivalry modifies the basic unit so it runs faster.

# Stats

* Speed
* Attack
* Defense

## Stats modifiers

### Permanent modifiers

* Chivalry: double the speed.
* Archers: attack at distance.

### Temporal modifiers

* Confused
* Poisoned

## Terrains

Some terrains give different benefits to the units on them. For example, a hill can give advantage to the archers and be easier to defend. They can also be difficult to surpass.

### What is the theme?

Game identity. Not clear. Beautiful. Gods. Ancient Greece, classic Rome. Coherence.

Animals: pigs, ducks, squirrels, penguins (or dolphins) ... Each faction has it's own characteristics: exclusive units, different . We don't want anthropomorphic animals, but we want to make animals behave like humans, with adapted weapons. It should be fun.

### How large is the scope?

# Goals, victory conditions

We can select one or as more as we like.

* Kill all the enemies. We have infinite turns. (by default)
* Control some areas. We should define a limit of turns.
* Have more points of troops. We can define the limit of turns.