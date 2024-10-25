# Overview

## Concept

### Pitch the game in 300 characters

Turn based strategy game. The gameplay is based on layers, where the armies interact between them. We have four layers: underground, ground, sky and space. Some units can interact between layers, helping or attacking, for example, some flying units in the sky layer can attack units placed on the ground (layer). It should be fun, not realistic. The game has a cartoon funny aesthetic, a clear and original identity, like Worms.

We need coherence, respect an internal logic.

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

* Localization: translation.

### What is the main mechanic?

* There is **MAGIC**.
* Turn-based.
* Not grid-based, the game accepts all possible positions for each unit.
* Hit, miss, and critical chance.
* Unit formation is fundamental in how combat plays.
* Some randomness.
* Turns and actions can be undone.
* From the beginning, the game tends to be balanced, but, as the game continues, the balance slowly tends to fall to one side. Let's say, the beginning is slow, but the game gets faster, turn by turn.
* We use **cards** to make the natural balance of the game more unstable with each turn.
  * We start with three cards, then we earn one card each turn.
  * We can use as many cards as we want in each turn, but remember, we only receive one card in each turn.
  * We can discard as many cards as we like.
  * We still need to talk about how discarding cards will work and how many cards. Freddy proposes a maximum of 5 cards in a hand, needing to discard at least two to have three cards.
  * The algorithm will select cards that are useful for each player against the other. We want to increase unbalance as the game goes on.
* There will be random natural disasters like tsunamis, volcanoes, meteors...
* We should be able to choose victory conditions before we start (but they could change somehow, nothing is for sure in this game).
* Sometimes magic potions appear randomly, if we capture them moving a unit above. They have (sometimes unpredictable) effects.
* **We should include a timer, like in chess.**
* In the map, there are some areas that can be captured. Each turn that the area is captured, your units will get a buff. While the area is captured by a unit, this unit's members are divided by half.
* There are some stars in space layer that sometimes fall and leave a useful object on the ground.
* Difficulty can be adjusted with "entropy" parameter.
* "Good" factions build, "bad" factions destroy. As an extreme, when everything is destroyed, the bad ones win. When destruction stops, the good ones win.
* Implement day & night.
* Implement winter & summer.
* Magical objects. They appear randomly. Ex: beer barrel, drunk for 3 hours.
* Nature events. Random: volcano, tsunami...
* Magic spells.
* Opportunity attack: if we move our unit near to some enemy unit, the enemy unit can attack us once "for free".

## Maps

Maps are not flat, there are hills and rivers, etc. When "climbing", we run slower and attack less. When descending, the opposite.
 
### Victory conditions

* Default victory condition. Destroy the enemy.
* Victory by areas. There are some areas (1-5), if you control them, you win. When yo send some units to defend an area, they lose some members, because they start working to get some benefits.

This game has four factions.

## The Eras

Certainly! Here is the translation of the previous message into English:

The eras of cartoons are typically classified as follows:

(remake this)

1. **Early Foundations (1900s-1920s):** This era represents the formative years of animation, marked by the creation of silent animated shorts. Pioneers like Walt Disney and Max Fleischer experimented with the medium, laying the groundwork for the art form. The focus was on developing the basic techniques of animation and exploring the potential for storytelling through moving images.

1. **Classic Era (1930s-1960s):** The Classic Era is characterized by the emergence of iconic characters such as Mickey Mouse, Bugs Bunny, and Popeye. This period saw the transition from silent shorts to synchronized sound and witnessed the production of the first full-length animated feature films like "Snow White and the Seven Dwarfs." Additionally, animated content expanded onto television, becoming a staple in households and introducing new characters and storytelling formats.

1. **Modern Age (1970s-2014):** The Modern Age encompasses a diverse range of developments in animation. The 1970s and early 1980s saw experimentation with different artistic styles, including the influence of Japanese anime. The late 1980s to the early 2000s marked a renaissance in animated filmmaking with critically acclaimed and commercially successful movies. The advent of the digital age in the early 2000s brought about a significant shift, with a widespread adoption of computer animation techniques and the proliferation of animated content on online platforms, revolutionizing the way audiences consume animated media. This period reflects a continuous evolution and adaptation of animation to new technologies and storytelling trends.
1. **Decadence of occidental animation and anime (2015-present):** Politics rule culture, resulting in an era of cultural decadence. Radical feminism, censorship, cancel culture. People start watching japanese anime.

## Technologies

(We should define technologies through the different eras)

### Eras' characteristics

1. **Early foundations:** Gloves, b/w, low fps, no sound...
2. **Classic Era:** Color (worn), TV, sound, long films...
3. **Modern Age:** 3D animation, CGI, complexity...
4. **Anime:** cell shading, fast movement, heroes, big eyes, colourful, young characters...

# Units

We should define different units, the basics and tags that modify their stats.

## Factions

1. Creation (blue) (they win when everything is not ruins)
1. Destruction (red) (they win when everything are ruins)
1. Resurrection (white) (they win when all the units are alive)
1. Death (black) (they win when all the units are dead)

## Unit types

1. Infantry (pigs)
1. Chivalry (penguins)
1. Archers (spiders)
1. Flying (bats)
1. Wizards (ducks)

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

## Actions

Move: to the front quadrant. Attack: to the front quadrant. If not, it's a rotation. Each one consumes an action.
We cannot measure, so if we want to attack, we have to guess the distance, and we can fail.

## Random

We hide things: stats, delivered damage... We give advantage to the worst player, surreptitiously. We don't want a completely random/deterministic game. We want players use intuition and strategy.
Once the campaign is over, we unlock the game to offer full customization to players.

## Terrains

Some terrains give different benefits to the units on them. For example, a hill can give advantage to the archers and be easier to defend. They can also be difficult to surpass. Some random events, like volcanos, asteroids, clouds, rain, sun, ice, hot, cold...

### What is the theme?

Game identity. Not clear. Beautiful. Gods. Ancient Greece, classic Rome. Coherence.

Animals: pigs, ducks, squirrels, penguins (or dolphins) ... Each faction has it's own characteristics: exclusive units, different . We don't want anthropomorphic animals, but we want to make animals behave like humans, with adapted weapons. It should be fun.

### How large is the scope?

# Goals, victory conditions

We can select one or as more as we like.

* Kill all the enemies. We have infinite turns. (by default)
* Control some areas. We should define a limit of turns.
* Have more points of troops. We can define the limit of turns.

# Constraints

* Duration: 20min (the less, the better)

# Turn steps, phases

1. Commands phase (we queue all the commands, first to last)
    * We declare movements.
    * We declare charges.
    * We declare magic attacks.
1. Execution phase (we execute all the commands in the order specified by the player)

# Decisions to make

Unit menu. Is it necessary or convenient?

# Unit's parameters

## Fixed

* Strength (melee)
* Dexterity (bow)
* Intelligence (magic)
* Defense
* Movement

## Status ailment

* Fear level (psychology)
* Fatigue
* Stunt
* Poison

# Misc.

There must be units that can heal other units.