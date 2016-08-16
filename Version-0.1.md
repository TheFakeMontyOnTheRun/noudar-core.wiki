Version 0.1 must provide:
- Support for a world composed of [rooms](Rooms) connected by [[hallways]] with multiple [[doors]] (everything being Rectangular Cuboids - https://en.wikipedia.org/wiki/Cuboid#Rectangular_cuboid )
- Support for [[parties]] of [characters](Characters) with different statistics (no character classes or anything like that)
- Characters must [[eat]], [[drink]] and [[sleep]]. They have a limitation in [weight](Characters) they carry. 
~In fact, their [[movements]] are dependent on their weight.~
- Characters have a central [health](character) that gets decreased. when 0 or less, they [[die]] for good.
- They can only carry one [weapon](Weapons) (range of 1 square meter implied, for now).
- Only melee attacks.
- There is no goal or exit for the single maze (of unlocked doors) they're in.
- no character development for now.

Estimated time for development: 1 month

Must be fully tested and compatible with 32bits processors (both ARM and x86) and 64 bits (ARM64 and x64).

Language employed: C++14

Ideas for the future:
- the more weight you put up and carry around, the more sleep, eat and drink you need.