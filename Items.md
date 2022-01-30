# Overview
Items are special objects that can aid the user, or harm other racers in some way. Items have a chance to be given out when a racer passes an even-numbered checkpoint. All items are activated by right-clicking, some will be thrown onto the track, and others will be used directly when activated. 
# List of Items
### Speed Shake
Right-click to get a small burst of speed. The bottle is consumed on usage.
### Splash Poison Mushroom
Right-click to throw a poison mushroom. Will deal poison damage to any racers that touch it.

Throw Distance: {Motion:[-0.8,0.5,0.0]}
### Splash Slowness Mushroom
Right-click to throw a slowness mushroom. Will give any racers that touch it slowness for a bit.
  
Throw Distance: {Motion:[-0.8,0.5,0.0]}
### Damage Lingering Mushroom
Right-click to throw a lingering damage mushroom. Creates a pool of damage particles on the track.

Throw distance: {Motion:[-1.2,0.5,0.0]}
### Slowness Lingering Mushroom
Right-click to throw a lingering damage mushroom. Creates a pool of damage particles on the track.

Throw distance: {Motion:[-1.2,0.5,0.0]}
### Bullet Bill
Right-click to enter a Bullet Bill. The user gets a very long boost of speed.
### Blooper
Right-click to deploy Blooper, who gives all other racers blindness for a bit.
### Lightning
Right-click to strike all other racers with a bolt of lightning. Deals damage and also causes slowness.
### Banana Bunch
Right-click to throw a banana bunch. A 2x2 square of bananas are placed down, slowing down all racers who run over it. Is removed from the track after 1 minute of being placed down.
### Big Banana Bunch
Similar to a banana bunch, but creates a 3x3 square.
### Blue Shell
Right-click to throw a blue shell. The racer in first gets launched into the air, and slows down a bit.
### Boo
Right-click to release Boo, who will steal a random item from the racer in front of them. If there are no other items other than the users, a random item will be given instead (regardless of positioning). Only one Boo may be in play at one time. The Boo also gives invisibility and soulspeed for 10 seconds.

## Item Probability Table

| **Name**  | **From-position** |**To-position**|**Weight**|
| ------------- | ------------- | ------------- | ------------- |
| Speed Shake  | 0.5  | 1  | 3  |
| Splash Poison Mushroom  | 0.3  | 0.5 | 5  |
| Splash Slowness Mushroom  | 0  | 0.3  | 4  |
| Damage Lingering Mushroom  | 0  | 0.4  | 4  |
| Slowness Lingering Mushroom  | 0  | 0.6  | 3  |
| Bullet Bill  | 1  | 1  | 4  |
| Blooper  | 0.6 | 1  | 4  |
| Lightning  | 0.9 | 1  | 5  |
| Banana Bunch  | 0  | 0.5 | 5  |
| Big Banana Bunch  | 0.6  | 1  | 3  |
| Blue Shell | 0.25 | 0.75 | 3 |
| Boo | 0.25 | 0.65 | 3 |

## Sounds

* Item Obtained (Any): /playsound minecraft:block.amethyst_block.place ambient @p ~ ~ ~ 100
* Item Obtained (Blue Shell, Lightning, Bullet Bill, or Big Banana Bunch): /playsound minecraft:block.amethyst_block.chime ambient @p ~ ~ ~ 100 1
* Bullet Bill (Use): /playsound minecraft:item.elytra.flying ambient @p ~ ~ ~ 100 2
* Bullet Bill (Done): /playsound minecraft:item.armor.equip_netherite ambient @p ~ ~ ~ 100 0.7
* Any Throwable (Use): /playsound minecraft:entity.experience_bottle.throw ambient @p ~ ~ ~ 100 1
* Blooper (Use): /playsound minecraft:entity.squid.ambient ambient @p ~ ~ ~ 100 2
* Blooper (Get Blindness): /playsound minecraft:entity.squid.squirt ambient @p ~ ~ ~ 100 2
* Blue Shell (Use): /playsound minecraft:entity.spider.ambient ambient @p ~ ~ ~ 100 0.5
* Boo (Use): /minecraft:playsound minecraft:entity.ghast.scream ambient @p ~ ~ ~ 100 0.5
* Boo (Steal Item): /minecraft:playsound minecraft:entity.ghast.warn ambient @p ~ ~ ~ 100 1.5

