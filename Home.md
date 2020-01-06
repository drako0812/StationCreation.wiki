Currently most of the information is here on one page. Later, the page will be split into separate pages.

## Starting Pod

The *Starting Pod* is the small station that you start with on easier difficulties. On harder difficulties you're
citizens are stuck in their *Space Suit*s with slightly different starting materials floating around in space.

- Citizens x3
- Beds x3
- Basic Freezer x1
  - 1 month's worth of *Microwave Meals*
- Basic Storage Chest x1
  - Basic Space Suit x1
  - Space Grade Aluminum x100
  - Components x25
- Microwave Oven x1
- Basic Battery x1
- Basic Oxygen Generator x1
- Basic Solar Panel x1
- Basic Water Generator x1
- Basic Radiator x1 (Only if **Hardcore Heat** is enabled)
- Basic Docking Port x1
- Basic Airlock x1

Layout of the *Starting Pod*:

~~~.txt
W = wall
D = docking port
A = airlock
. = empty floor
B = bed
F = freezer
C = storage chest
M = microwave
b = battery
O = o2 generator
S = solar panel
w = water generator
R = radiator

  W W W A W W W
  W C . . . . W
  W B . . . w W
S W B . b . M W R
  W B . . . F W
  W . . . . O W
  W W W D W W W
~~~

## Gameplay

Time, at default speed, progresses slower than ***Rimworld***. One real world minute equals one game hour (assuming
100% simulation rate). This means 1 real-world second equals 1 game minute, and 60 real-world milliseconds equals 1
game second.

The time controls allow for the following settings:

- Paused
- 1/60 (1:1)
- 1/4 (15:1)
- 1/2 (30:1)
- 1x (60:1)
- 2x (120:1)
- 4x (240:1)
- 60x (3600:1)

### Other Differences

- Cooking something in the microwave will only take 5 seconds at normal speed, since a typical microwave meal cooks in
  around 5 minutes.
- Cooking a "fresh" meal, on the other hand, might take something more like 30 seconds.

### Concepts

#### Food

Humans typically eat 3 meals a day, which is actually more than in ***Rimword***, but it is more realistic. Some humans
have traits that might increase or decrease this by 1, but in general it should be much easier to calculate how many
meals a Station needs.

Except for *Nutrient Meals* and *Snacks*, cooking in **Station Creation** is a 2-step job instead of a 1-step job like
in ***Rimworld***.

First they must be prepared from raw ingredients into a storable (AKA freezable) form. Then when it's time to eat, they
should be cooked (the cooked form must be eaten within a day or rots).

There are at least 4 categories (possibly qualities) of meals:

- Nutrient Meal
  A scientifically formulated meal that can be generated from non-edible resources.

  Similar to "Nutrient Paste Meals" from ***Rimworld*** but don't cause as severe of a debuff.
- Microwave Meal
  These meals take a significant amount of time to put into storable form, but are very quick to cook.
- Regular Meal
  Meals made from fresh ingredients, don't take very long to make into storable form, but take a bit longer to cook.
- Snacks
  Function as half of a meal, but are fairly quick to make and don't require freezing and secondary preparation

Technically, the "frozen"/"raw" forms of meals may be consumed, but that has a chance of causing illness.

#### Water

Water can be hard to come by in space, so effort must be taken to store, acquire, and recycle water efficiently.

Water is both used for drinking and for other jobs.

You start with a *Water Generator* which only uses power to create water (like magic :wink: ), but it is extremely
expensive to make more, you have to research a fairly late-game tech, and they don't produce a whole lot.

The other sources are primarily *Ice Ore*.

#### Oxygen

Oxygen is also essential to the survival of your people.

You start with an *O2 Generator* which only uses power to create oxygen (like magic :wink: ), but it is extremely
expensive to make more, you have to research a fairly late-game tech, and they don't produce a whole lot.

The other sources are plants/algae and *Water to Oxygen Converter*s.

Oxygen must be stored in tanks, *O2 Generators* come with small tanks builtin.

#### Power

Power is needed for the successful operation of the station itself.

Power must be generated on a station, at the beginning the only option is *Small Solar Panel*s which must be placed on
the exterior of the station.

Power, especially from inconsistent sources, must be stored in batteries. Unlike ***Rimworld*** where wiring has to be
manually run, the entire station already needs power going basically everywhere, thus it is unnecessary.

#### Heat

Heat is only enabled if you enable **Hardcore Heat** when starting a game. It is yet another thing that must be
managed on a station because, even though space is cold, it is difficult to get rid of heat.

Almost all jobs produce at least a little heat.

Early on the only way to deal with excess heat is to build radiators on the exterior of the station. But later certain
jobs can use some of the heat (ie. using some excess heat to sterilize water, thus reducing the amount of electricity
needed for that).
