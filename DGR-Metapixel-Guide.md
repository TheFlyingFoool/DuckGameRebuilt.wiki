# Metapixels
Hats in Duck Game can have special Metadata that alters the hat's behaviour in some ways. This metadata is inscribed unto hats via Metapixels.

## Usage
* The most amount of metapixels you can have in a single hat is 224 (4 columns * 56 rows)
  * The Y metapixel range is Y=0 to Y=55
  * The X metapixel range is X=97 to x=100

Metapixels work in Types and Indexes. Every Metapixel has a unique ID, or index, which tells the game what special behaviour the hat should have. In pixels, the Red value of a Metapixel is its index, and the Green and Blue values set the parameters for the Metapixel. The meaning of the Green and Blue parameters changes depending on the Type of the Metapixel, and they are sometimes not even needed.

### Types
The Type of a Metapixel determines what the Green and Blue values mean.

| Type | Description | Green | Blue |
| --- | --- | --- | --- |
| Bool | Activates the Metapixel | - | - |
| Float | Represents a percentage, by default from 0% to 100% | The value of the percentage, from 0(0%) to 255(100%) | - |
| Int | An integer number bound by a varable range. Can be negative depending on the Metapixel, where 127 marks 0 | The value from 0 to the specified MAX | - |
| IntPair | A pair of integers bound by a variable range. Can be negative depending on the Metapixel, where 127 marks 0 | The value from 0 to the specified MAX | The value from 0 to the specified MAX |
| Vec2 | A 2D position relative to the hat bound by a variable range. Can be negative depending on the Metapixel, where 127 marks 0 | The X coordinate of the value, that goes from 0(0/-MAX) to 255(+MAX) | The Y coordinate of the value, that goes from 0(0/-MAX) to 255(+MAX) |
| Vec2Normalized | A 2D percentage which works like Vec2 but represents a percentage. Can be negative depending on the Metapixel, where 127 marks 0 | The X percentage from 0(0%/-100%) to 255(100%) | The Y percentage from 0(0%/-100%) to 255(100%) |
| Randomizer | A special type for the randomizer Metapixls | - | - |

## Info for nerds
* The colors `(r255, g0, b255, a*)` and `(r0, g0, b0, a0)` are ignored for metapixels 
* Having a hat width over 100 causes all metapixels to be ignored
* Although the Alpha value of a Metapixel can also act as a parameter in code, no actual metapixels use it

## List of all metapixels in DGR
| Name | Index | Type | Variance | Description |
| --- | --- | --- | --- | --- |
| Hat Offset | 001 | Vec2 | Range: 16, Can be negative | Hat offset position in pixels |
| Use Duck Color | 002 | Bool | - | If this metapixel exists, Light(255, 255, 255) and Dark(157, 157, 157) will be recolored to the current duck's colors |
| Hat No-Flip | 003 | Bool | - | If this metapixel exists, the hat will not be flipped with the direction of the duck |
| Cape Offset | 010 | Vec2 | Range: 16, Can be negative | Cape offset position in pixels |
| Cape Is Foreground | 011 | Bool | - | If this metapixel exists, the cape will be drawn over the duck |
| Cape Sway Modifier | 012 | Vec2Normalized | Can be negative | Affects cape length, and left to right sway |
| Cape Wiggle Modifier | 013 | Vec2Normalized | Can be negative | Affects how much the cape wiggles in the wind |
| Cape Taper Start | 014 | Float | - | Affects how narrow the cape/trail is at the top/beginning |
| Cape Taper End | 015 | Float | - | Affects how narrow the cape/trail is at the bottom/end |
| Cape Alpha Start | 016 | Float | - | Affects how transparent the cape/trail is at the top/beginning |
| Cape Alpha End | 017 | Float | - | Affects how transparent the cape/trail is at the bottom/end |
| Cape Is Trail | 020 | Bool | - | If this metapixel exists, the cape will be a trail instead of a cape (think of the rainbow trail left by the TV object) |
| Particle Emitter Offset | 030 | Vec2 | Range: 16, Can be negative | The offset in pixels from the center of the hat where particles will be emitted |
| Particle Default Behavior | 031 | Int | Range: 4 | B defines a particle behavior from a list of presets: 0 = No Behavior, 1 = Spit, 2 = Burst, 3 = Halo, 4 = Exclamation |
| Particle Emit Shape | 032 | IntPair | Range: 2 | G: 0 = Point, 1 = Circle, 2 = Box. B: 0 = Emit Around Shape Border Randomly, 1 = Fill Shape Randomly, 2 = Emit Around Shape Border Uniformly |
| Particle Emit Shape Size | 033 | Vec2 | Range: 32, Can be negative | X and Y size of the particle emitter (in pixels) |
| Particle Count | 034 | Int | Range: 8 | The number of particles to emit |
| Particle Lifespan | 035 | Float | Range: 200% | Life span of the particle, in seconds |
| Particle Velocity | 036 | Vec2Normalized | Range: 2, Can be negative | Initial velocity of the particle |
| Particle Gravity | 037 | Vec2Normalized | Range: 2, Can be negative | Gravity applied to the particle |
| Particle Friction | 038 | Vec2Normalized | Range: 1 | Friction applied to the particle (The value it's velocity is multiplied by every frame) |
| Particle Alpha | 039 | Vec2Normalized | Range: 1 | G = Start alpha, B = End alpha |
| Particle Scale | 040 | Vec2Normalized | Range: 2 | G = Start scale, B = End scale |
| Particle Rotation | 041 | Vec2Normalized | Range: 36 | G = Start rotation, B = End rotation |
| Particle Offset | 042 | Vec2 | Range: 16, Can be negative | Additional X Y offset of particle |
| Particle Background | 043 | Bool | - | If this metapixel exists, particles will be rendered behind the duck |
| Particle Anchor | 044 | Bool | - | If this metapixel exists, particles will stay anchored around the hat position when it's moving |
045|MDBool|Particle Animated|If this metapixel exists, particles will animate through their frames. Otherwise, a frame will be picked randomly.
| Particle Animation Loop | 046 | Bool | - | If this metapixel exists, the particle animation will loop |
| Particle Animation Random Frame | 047 | Bool | - | If this metapixel exists, the particle animation will start on a random frame |
| Particle Animation Speed | 048 | Float | - | How quickly the particle animates |
| Particle Anchor Orientation | 049 | Bool | - | If this metapixel exists, particles will flip and rotate to orient with the hat |
| Quack Delay | 060 | Float | Range: 200% | Amount of time in between pressing the quack button and the quack frame appearing |
| Quack Hold | 061 | Float | Range: 200% | Minimum amount of time to keep the quack frame held, even if the quack button is released |
| Quack Suppress Requack | 062 | Bool | - | If this metapixel exists, a new quack will not be allowed to begin until Quack Delay and Quack Hold are finished |
| Wet Lips | 070 | Bool | - | If this metapixel exists, the hat will have 'wet lips' |
| Mechanical Lips | 071 | Bool | - | If this metapixel exists, the hat will have 'mechanical lips' |
| Sticky Hat | 080 | Bool | - | If this metapixel exists, the hat will not fall off when ragdolling |
| Fade On Death | 081 | Bool | - | If this metapixel exists, the hat will fade when the wearer dies |
| Roll | 082 | Bool | - | If this metapixel exists, the hat will roll when on the ground |
| Cape Length | 090 | Int | Range: 24 | Amount of segments the cape will have from 0 to 20 (Default 10) |
| Bounciness | 091 | Float | - | How bouncy the hat should be from 0 to 1 |
| Randomize Parameter X | 100 | Randomizer | - | If present, the previously defined metapixel value will have it's X value multiplied by a random normalized number between G and B each time it's used. This will generally only work with particles |
| Randomize Parameter Y | 101 | Randomizer | - | If present, the previously defined metapixel value will have it's Y value multiplied by a random normalized number between G and B each time it's used. This will generally only work with particles |
| Randomize Parameter | 102 | Randomizer | - | If present, the previously defined metapixel value will have a random number between G and B applied to its X and Y values each time it's used. This will generally only work with particles |
| Passive particle spawn rate | 110 | Float | Range: 250% | The rate at which particles should passively spawn, minimum 0.1s, maximum 2.5s |
| Passive particle quack toggle | 111 | Bool | - | If present, passive particles will be toggled on and off when quacking |
| Passive particle condition | 112 | Int | Range: 5 | The condition to when particles should spawn in passively, 0 = Always, 1 = Hat is being worn, 2 = Hat is not being worn, 3 = Currently quacking, 4 Currently not quacking, 5 Hat is held |
| Passive particle override quack | 113 | Bool | - | If present, quacking will not generate particles |
