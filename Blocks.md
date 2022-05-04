# Blocks

The game is based on blocks. There are several different types.

## All blocks by ID

 ID | Block  
----|--------
  0 | Air
  1 | Grass
  2 | Dirt
  3 | Sand
  4 | Stone
  5 | Bricks
  6 | Gravel
  7 | Wood
  8 | Leaves
  9 | Cobblestone
 10 | Water
 11 | Tall grass
 12 | Dirt
 13 | Dirt
 14 | Player head
 15 | Player body
255 | Nil block

## All blocks by name

### Air

ID: 0

This block is empty space. It is completely transparent, and the player can walk
through it.

### Grass

ID: 1

A block of dirt with grass on top.

### Dirt

ID: 2

A block of dirt.

### Sand

ID: 3

A block of sand. This block does not currently generate naturally, although it
will when bodies of water are fully implemented.

### Stone

ID: 4

A block of stone.

### Bricks

ID: 5

A brick block. Occurs naturally, arranged in big pyramids.

### Gravel

ID: 6

A block of gravel.

### Wood

ID: 7

A wooden log. Can be harvested from naturally occurring trees.

### Leaves

ID: 8

A block of leaves. Occurs naturally in trees.

### Cobblestone

ID: 9

A block of small stones packed together. This block does not currently generate
naturally, although it will at some point, most likely as part of a structure.

### Water

ID: 10

A block of water. This block currently cannot be swam through, and it does not
occur naturally. At some point, bodies of water will be implemented and water
will occur in them.

### Tall grass

ID: 11

A block of tall grass. This can be walked through, and generates naturally on
top of grass blocks.

### Player head

ID: 14

A player head. This block is unobtainable, and in the future, will be used to
display other players in a multiplayer world.

### Player body

ID: 15

A player body. This block is unobtainable, and in the future, will be used to
display other players in a multiplayer world.

### Nil block

ID: 255

This block should not be deliberately placed anywhere. It is returned by `World_getBlock()` when the block could not be found. This block has no texture but will appear solid red.

## Using blocks IDs in code

When using block IDs in code, do not hard-code block IDs, even if it's just air.
Use the built-in constants in `blocks.h`. Variables containing a block ID should
be of type `Block`.

## Future plans

Future block textures will be created by procedural generation, just as they are
now.
