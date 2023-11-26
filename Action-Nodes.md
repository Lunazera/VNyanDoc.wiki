# Action Triggers
Nodes that perform same action on every execution
## Throw Item
Throw item at avatar
### Node Fields
**Items**
> List of items. Loaded from items\throwables-directory

**Amount of throw**
> Amount of items to throw or parameter

**Destroy after seconds**
> Seconds after which item will be removed. Can also take parameter

**Flinch Power**
> Amount of head flinch to apply on hit. 0 = none, 1 = max

**Volume**
> Volume multiplier applied to all audio sources in thrown items

**Item Tag**
> Item tag for Collision-node's filtering. Empty = not in use

**Scale**
> Scale multiplier to apply to the items

**Throw Direction**
> Specify direction where items are thrown from

**Throw Target**
> Throw target avatar bone

**Throw Height**
> Height added to throw target

**Force**
> Force applied to throwable

## Food
Spawn food item
### Node Fields
**Position**
> Point where to spawn the food

**Items**
> List of items. Loaded from items\edibles-directory

**Item Tag**
> Item tag for Collision-node's filtering. Empty = not in use

## Drop Item
Drop item on avatar
### Node Fields
**Item**
> List of items. Loaded from items\droppables-directory

**Destroy after seconds**
> Seconds after which item will be removed. Can also take parameter

**Amount**
> Amount of items to drop or parameter

**Random Spawn**
> Randomize spawning instead of directly dropping on avatar

**Volume**
> Volume multiplier applied to all audio sources in thrown items

**Override Mass**
> Override mass specified in droppable's rigidbody

**Override Drag**
> Override drag specified in droppable's rigidbody

**Item Tag**
> Item tag for Collision-node's filtering. Empty = not in use

**Scale**
> Scale multiplier for items

## Confetti
Blast confetti
## Bonk
Bonk avatar with baseball bat
## Headpat
Headpat avatar
## Yeet
Yeet avatar
### Node Fields
**Yeet Power**
> Amount of power to apply to the yeet

**Seconds to respawn**
> Seconds to wait until respawning

## Play Sound
Play sound effect
### Node Fields
**Sound File**
> Sound file to play (mp3, ogg o*r wav)

**Volume**
> Volume multiplier

**Duration in milliseconds**
> Milliseconds to play of the audio

**Fade Out in milliseconds**
> Fade volume out during milliseconds

## Load Avatar
Load avatar file
### Node Fields
**Avatar File**
> Avatar file to load

## Load World
Load world
### Node Fields
**World File**
> World file to load

## Play MMD motion
Plays VMD motion on avatar and camera
### Node Fields
**VMD File**
> Character motion file

**Camera VMD File**
> Camera motion file. Requires Character motion to work

**Music File**
> Music to play during motion

**Volume**
> Volume multiplier for music

**Lipsync from motion**
> Apply lipsync blendshapes from motion

**Head Stiffness**
> How much the head moves according to motion

**Camera Y-adjust**
> Multiplier to move camera along Y-axis

**Distance multiplier**
> Multiplier for camera distance

## Stop MMD motion
Stops currently playing MMD motion

## Camera
Swap active camera


## Start Timer
Starts a timer with the given name for specified duration of time. Once the timer ends  it'll trigger a [[Timer|Callback-Nodes#Timer]] callback node.
- **Timer Name** - Timer to set.
- **Milliseconds to Trigger** - Milliseconds to wait to trigger named timer nodes. Can also take *[parameters]*.

**Notes**

Generally works by checking every frame if **Milliseconds to Trigger** has elapsed. This means that there is a lower limit for how short you can make timers based on framerate. For example, 60fps means that each frame runs every 16.667ms, making this the fastest the timer can run. However, setting the timer to be smaller than this limit reduced variance.

Setting the timer to 0ms will ensure that the timer will trigger every frame. For graphs that you want to have running constantly and don't want skipping to occur, for instance if you are animating bone rotations on your avatar, best practice is to set the timer for 0ms.


## Call Trigger
Execute trigger either in-place or next frame
## Websocket Message
Send websocket-message to specified server
## Bone Reset
Reset a humanoid bone
## Object Reset
Reset avatar's child object by name
## Blendshape Tracking
Set blendshape tracking status

# Toggles
Props that can be turned on/off by triggering the same node multiple times
## Toggle Prop
Set prop visibility
## Spinner
Spin avatar around
## Water
Turn on water
## Slime
Turn on slime
## Blendshape
Set blendshape override value
## Wind
Turn on VRM springbone wind
## Bone Rotation
Set bone's rotation, overriding tracking and animations.
- **Bone to Rotate** - Avatar bone to rotate
- **Space** - Space in which bone should be rotated (World or Local)
- **Rotation X/Y/Z** - Rotation's X/Y/Z-component in Euler-angles
- **Smooth Time** - Time to smooth the rotation in milliseconds. Can also take a *[parameter]*
- **Is Toggle** - Should this node be treated as a toggle?

## Additive Bone Rotation
Adds rotation to bone after tracking and animations.
- **Bone to Rotate** - Avatar bone to rotate
- **Space** - Space in which bone should be rotated (World or Local)
- **Rotation X/Y/Z** - Rotation's X/Y/Z-component in Euler-angles
- **Smooth Time** - Time to smooth the rotation in milliseconds. Can also take a *[parameter]*

**Note**
These nodes do not stack or add with each other. If you have multiple Additive Bone Rotation nodes targeting the same bone, only one will apply for the final result, overwriting the others.


## Bone Scale
Set humanoid bone scale
## Object Position
Set Avatar's child object's position
## Object Rotation
Set Avatar's child object's rotation
## Object Scale
Set Avatar's child object's scale
## Time Scale
Adjust physics time scale
## Object Visibility
Set Avatar's child object's visibility
## Emote Dropper
Adjust Twitch emote dropper settings

# Effects
Post-processing etc effects
## Digital Glitch
## Analog Glitch
## Binary
## Bloom
## Chromatic Aberration
## Rainbow
## Pixelation
## Lens Distorion
## Color Grading
## Direct Light
Adjust directional light settings
## Ambient Light
Adjust ambient light settings

# Parameters
Nodes for controlling parameters
## Set Param
Set parameter value
## Param Operation
Simple parameter math operations
## Param Math
## Volume to Param
Read volume level to parameter
## Blendshape to Param
Read blendshape value to parameter
## Randomize Param
Randomize parameter value
## Transform to Param
Read object's transform to parameters
## Lerp Vector
Lerp position or angle vectors
## DateTime to Param
Read date or time component to parameter

# Array Operations
Nodes for managing arrays
## Enqueue Array
Enqueue decimal value to array
## Dequeue Array
Dequeue array value to parameter
## Reset Array
Clear array
## Count Array
Return amount of items in array to parameter