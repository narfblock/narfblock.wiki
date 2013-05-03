_All tentative, of course_

## World/File Format

### Chunks:
* Cube shaped.
* Size is undecided. ~~4x4x4~~, ~~8x8x8~~, 16x16x16
* 16 bits describing block type
* Some other bits describing orientation + ???
* Maybe have the lightmap, depending on how we’re going to do that
    * Probably lightmap should be stored separately, since it's a cache and can be regenerated from the world data

### World Size
* World Height is undecided, though definitely bigger than mc’s 128 from bottom to top.
* Maximum world Size
    * mc’s positions are stored as a 64 bit float. 4.096*10^5. Allowing for 2 million chunks in every cardinal direction when at spawn.
        * Not all numbers can be represented on the edges of that range, though, so physics will be wonky on the outer edges - restrict to a more reasonable range?
    * 3 bytes each for x and z. 2 bytes for y.
        * Chunk coords, so number of blocks is actually *16?
        * Have a subchunk coord describing more detailed location
            * Combined with chunk coord to get absolute position
        * From spawn there’d be ~8.3mil chunks in x and z directions and ~32k chunks in y direction
    * **Surface area:** ~7.E10 meters. 
    * **Height:** ~ 1 megameter
    * ~141 times more surface area than earth. 4096 times the range vertically
        * Challenger Deep -> Mt Everest: ~18k meters
        * Bottom of oceanic crust -> Kármán line (edge of space): ~800km
    * This is only the max possible. Highly unlikely someone would make it this big
    * "Globe" (wraps in both dimensions). Artificially set world size

### MC World Compatibility
* Import

### Bottom of Map
* Adminium under 100% lava
    * On top of turtles
        * On top of turtles
            * On top of turtles
                * On top of turtles
                    * ...

### Entities
* Stored within chunk
* If chunk becomes too large to fit in current spot:
    * Put it in the smallest open space possible
    * Or put it at end if that fails
    * Mark old spot as empty (zero it too?)
* Entity Description:
    * NBT?
    * Unique entity ID and store the format elsewhere?
        * First 4 bytes of entity describe what type it is

## Physics
* More realistic max speed (limited by artificial drag or something)
* Damage based on acceleration
* Minecarts, boats, other rideable things
* Projectiles
* More realistic sound properties. (Attenuation based on materials)

## License
Undecided

## Unresolved issues
* Determine what chunks the player can see, and thus the ones which need loaded

## Plugins
* ???
* [LuaJIT](http://luajit.org/luajit.html)?
    * Small, fast, cross-platform
    * Already used by many games (WoW, etc)
    * Will be slower than natively compiled, but probably insignificantly. 

## Weather
* ???
* Temperature?
* Rain, snow?

## Player
* Health
* Tiredness? Temperature? Hunger?

## Lightmap
* Similar to mc.
* 16x16x16 array of bytes describing the light level on a block from other

## Network Protocol
* TCP for meta/adminy things.
    * Chat, etc
* UDP for updates
    * Chunks
    * Entities 