# Action Triggers
Nodes that perform same action on every execution
## Throw Item
[[https://github.com/Lunazera/VNyanDoc/blob/9eb4d1883f175d07e96ee3c0f39a46fac0cb9c8d/images/nodes/node_throwitem.png|alt=ThrowItemNode]]

Throw item at avatar

- **Items** - List of items. Loaded from the items\throwables folder
- **Amount of throw** - Amount of items to throw or parameter
- **Destroy after seconds** - Seconds after which item will be removed. Can also take parameter
- **Flinch Power** - Amount of head flinch to apply on hit. 0 = none, 1 = max
- **Volume** - Volume multiplier applied to all audio sources in thrown items
- **Item Tag** - Item tag for Collision-node's filtering. Empty = not in use
- **Scale** - Scale multiplier to apply to the items
- **Throw Direction** - Specify direction where items are thrown from
- **Throw Target** - Throw target avatar bone
- **Throw Height** - Height added to throw target
- **Force** - Force applied to throwable
- **Time between throws** - Cooldown to stagger multiple throws, in milliseconds

## Bubble
Fires 2D images from camera towards Avatar

## Food
Spawns food item in either avatar's hand or floating around the head. Food items are loaded from the items\edibles folder

- **Position** - Point where to spawn the food
- **Items** - List of items. Loaded from items\edibles-directory
- **Item Tag** - Item tag for Collision-node's filtering. Empty = not in use

## Drop Item
Drop item on avatar

- **Item** - List of items. Loaded from items\droppables-directory
- **Destroy after seconds** - Seconds after which item will be removed. Can also take parameter
- **Amount** - Amount of items to drop or parameter
- **Random Spawn** - Randomize spawning instead of directly dropping on avatar
- **Volume** - Volume multiplier applied to all audio sources in thrown items
- **Override Mass** - Override mass specified in droppable's rigidbody
- **Override Drag** - Override drag specified in droppable's rigidbody
- **Item Tag** - Item tag for Collision-node's filtering. Empty = not in use
- **Scale** - Scale multiplier to apply to the items

## Confetti
Blasts a confetti effect at your avatar. 

For custom confetti, it's recommended to use custom Throwable Items instead.

## Bonk
Bonks avatar with baseball bat.

For a custom bonk effect, you could use the [[Props|Props]] system instead.

## Headpat
Does a simple headpat animation

For a custom headpat effect, you could use the [[Props|Props]] system instead.

## Yeet
Yeets the avatar in ragdoll mode.
- **Yeet Power** - Amount of power to apply to the yeet
- **Seconds to respawn** - Seconds to wait until respawning
- **Yeet Direction** - Direction to yeet your avatar (Backwards, Forwards, Left, or Right)

## Flinch
Adds brief flinch effect to your avatar.

## Add Force
Ragdolls avatar based on exact force values
- **Force** Amount of force applied to the axis in world space
- **Torque Force** - Amount of torque applied along the axis in world space
- **Seconds to respawn** - After how many seconds should the avatar resume default position

## Play Sound
Play sound effect
- **Sound File** - Sound file to play (mp3, ogg o*r wav)
- **Volume** - Volume multiplier
- **Duration in milliseconds** - Milliseconds to play of the audio
- **Fade Out in milliseconds** - Fade volume out during milliseconds

# File Loading
## Play Music
[[https://github.com/Lunazera/VNyanDoc/blob/7f6b0008d4f6f555ab9a4d764e06480870f245b2/images/nodes/node_playmusic.png|alt=PlayMusicNode]]

Starts playing an audio file. Only one audio file can play at a time
- **Sound File** - Sound file to play
- **Volume** - Volume to use for the sound
- **Loop** - Should the audio loop

## Stop Music
Stops the currently playing audio

## Load Avatar
Load avatar file
- **Avatar File** - Avatar file to load

## Load World
Load world
- **World File** - World file to load

# Animations
## Set Pose
[[https://github.com/Lunazera/VNyanDoc/blob/c1da39c65cac2ccfb6310cbc4a412820d3a0d0a5/images/nodes/node_pose.png|alt=PoseNode]]

Loads and sets VNyan Pose on Avatar. VNyan Poses are JSON files that can be created with the VNyan SDK.
- **Pose** - Pose JSON file. 
- **Leap Motion after motion** - Toggling this will apply leap motion tracking after position if hands are being tracked
- **Blend Values** - How much of pose is blended to avatar


A tutorial for how to create VNyan Poses can be found here: https://www.youtube.com/watch?v=XWGh7iv9O6Q

## Clear Pose
Clears the loaded VNyan Pose

## Play Animation
[[https://github.com/Lunazera/VNyanDoc/blob/9eb4d1883f175d07e96ee3c0f39a46fac0cb9c8d/images/nodes/node_playanimation.png|alt=PlayAnimationNode]]

Plays VNyan Animation on avatar
- **Animation to Play** - Animation file from Items/Animations directory.
- **Leap Motion after motion** - Toggling this will apply leapmotion tracking after animation playback if hands are being tracked
- **Blend Values** - How much of animation is blended to avatar.

## Set Animation Speed
[[https://github.com/Lunazera/VNyanDoc/blob/9eb4d1883f175d07e96ee3c0f39a46fac0cb9c8d/images/nodes/node_animationspeed.png|alt=AnimationSpeedNode]]

Sets animation injector playback speed
- **Speed** - Speed to set. Can be negative as well.

## Stop Animation
Stops currently playing VNyan motions

## Play MMD motion
[[https://github.com/Lunazera/VNyanDoc/blob/c1da39c65cac2ccfb6310cbc4a412820d3a0d0a5/images/nodes/node_playMMD.png|alt=PlayMMDNode]]

Plays VMD motion on avatar and camera. Note that not all motions play well on Unity humanoid rigs without more precise retargeting. If your motion doesnt work then it might be better to use tools like MMD4Mecanim and then add the motion to vsfavatar.

This node can also add Camera VMD motion. However, Camera motion doesn't work alone.
- **VMD File** - Character motion file
- **Camera VMD File** - Camera motion file. Requires Character motion to work
- **Music File** - Music to play during motion
- **Volume** - Volume multiplier for music
- **Lipsync from motion** - Apply lipsync blendshapes from motion
- **Head Stiffness** - How much the head moves according to motion. Some motions may move the unity humanoid rig head too much, so you can use this to decrease head movement.
- **Camera Y-adjust** - Multiplier to move camera along Y-axis
- **Distance multiplier** - Multiplier for camera distance

## Stop MMD motion
Stops currently playing MMD motion

# Camera Nodes
## Camera
[[https://github.com/Lunazera/VNyanDoc/blob/c1da39c65cac2ccfb6310cbc4a412820d3a0d0a5/images/nodes/node_camera.png|alt=CameraNode]]

Swaps camera to saved camera position. Camera positons can be set in Settings.
- **Camera** - Camera to activate
- **Transition milliseconds** - Milliseconds it takes to move to the camera position.

## Camera Look At
Sets Camera to look at Avatar with specific smoothing
- **Smoothing** - How quickly the camera smooths to target. 0=instant, 1=max smoothing
- **Distance** - Camera's distance/zoom. Takes in value between 0.2 and 15. -1=not in use.

## Camera Smooth
Sets camera's smoothing
- **Smoothing** - How quickly the camera reacts to movement. 0=instant, 1=max smoothing

## Set Focal Length
Sets camera's focal length to given value
- **Focal Length** - Value or *[parameter]* to set as the new focal length. -1=set the camera to the default value.

# Custom Objects
## Spawn CObject
[[https://github.com/Lunazera/VNyanDoc/blob/c1da39c65cac2ccfb6310cbc4a412820d3a0d0a5/images/nodes/node_spawncustomobject.node.png|alt=SpawnCObjectNode]]

Spawns Custom Object to specific coordinates
- **Item** - List of items that can spawn. Item will be picked randomly from the selected in the list.
- **Destroy after seconds** - Amount of seconds until object despawns. Can be value or *[parameter]*. -1=object is not destroyed automatically.
- **Position** - Position value or *[parameter]* along specific axis
- **Rotation** - Rotation value or *[parameter]* along specific axis
- **Scale** - Scale multiplier to make objects bigger/smaller
- **Unique ID** - Value that can be used to identify this instance of the Custom Object.

## CObject Transform

## CObject Force

## Destroy CObject

# Trigger Nodes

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

[[https://github.com/Lunazera/VNyanDoc/blob/535d34b17f0b9f6fba9c98cf2aae002cefcece01/images/nodes/node_websocketmessage.png|alt=WebsocketMessageNode]]

Send websocket-message to specified server. To use this node, you will need to activate the WebSockets Receiver under `Settings > Misc > WebSockets`. 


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


# Lovense Integration
## Lovense Action
[[https://github.com/Lunazera/VNyanDoc/blob/64831e3697d683a60147ba8bb67c10010480d89a/images/nodes/node_lovenseaction.png|alt=LovenseActionNode]]

Sends an action to Lovense toy

- **Action** - Action to send
- **Strength** - Integer value for strength of action. For most actions this is between 0-20. For pump and depth, this is between 0-3. Does not take decimal values and will round down (for example, 2.4 will become 2.)
- **Seconds** - Seconds to perform action. Does not support milliseconds. 0 = indefinite
- **Stop Previous** - Stops currently running actions

**Note**
Although **Seconds** doesn't support millisecond input, you can trigger the node at intervals smaller than a second.

## Lovense Preset
[[https://github.com/Lunazera/VNyanDoc/blob/64831e3697d683a60147ba8bb67c10010480d89a/images/nodes/node_lovensepreset.png|alt=LovensePresetNode]]

Starts a preset on Lovense toy. The presets must be defined in Lovense Remote-app.
- **Preset name** - Name of the preset. Currently only the 4 builtin presets (pulse, wave, firewoorks, earthquake) are supported by Lovense Remote
- **Seconds** - Seconds to perform action. Does not support milliseconds. 0 = indefinite

**Note**
Although **Seconds** doesn't support millisecond input, you can trigger the node at intervals smaller than a second.

# Avatar Settings

## Blendshape Tracking
Set blendshape tracking status

## Reset ARKit

## Reset All Blendshapes

## Bone Reset
Reset a humanoid bone

## Object Reset
Reset avatar's child object by name

## Bone Rotation
[[https://github.com/Lunazera/VNyanDoc/blob/b72e7853f6758b8aff34ade22d032ffac4db72ae/images/nodes/node_bonerotation.png||alt=BoneRotationNode]]
Set bone's rotation, overriding tracking and animations.
- **Bone to Rotate** - Avatar bone to rotate
- **Space** - Space in which bone should be rotated (World or Local)
- **Rotation X/Y/Z** - Rotation's X/Y/Z-component in Euler-angles
- **Smooth Time** - Time to smooth the rotation in milliseconds. Can also take a *[parameter]*
- **Is Toggle** - Should this node be treated as a toggle?

## Additive Bone Rotation
[[https://github.com/Lunazera/VNyanDoc/blob/b72e7853f6758b8aff34ade22d032ffac4db72ae/images/nodes/node_addbonerotation.png|alt=AdditiveBoneRotationNode]]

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
## Object Visibility
Set Avatar's child object's visibility

## Avatar Position

# Various 
## Time Scale
Adjust physics time scale

## Emote Dropper
Adjust Twitch emote dropper settings

## Edit Twitch Redeem

## Take Screenshot

## Set Resolution


# Effects
Post-processing etc effects
## Digital Glitch
## Ambient Occlusion
## Analog Glitch
## Binary
## Grain
## Bloom
## Chromatic Aberration
## Depth of Field
## Motion Blur
## Vignette
## Rainbow
## Pixelation
## Lens Dirt
## Lens Distorion
## Color Grading
## Negative Image
## Direct Light
Adjust directional light settings
## Ambient Light
Adjust ambient light settings
## Skysphere

# Number Parameters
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
## Tracker to Param
[[https://github.com/Lunazera/VNyanDoc/blob/9eb4d1883f175d07e96ee3c0f39a46fac0cb9c8d/images/nodes/node_trackerparam.png|alt=TrackertoParamNode]]

Copies tracker's transform to parameters
- **Tracker to Read** - The target tracker to read
- **Value to Read** - Whether to read the World Rotation or World Position of the tracker.
- **Parameter for value** - Parameter name where to read the x,y, and z component value into


## Lerp Vector
Lerp position or angle vectors
## DateTime to Param
Read date or time component to parameter

# Number Arrays
Nodes for managing arrays
## Enqueue Array
Enqueue decimal value to array
## Dequeue Array
Dequeue array value to parameter
## Reset Array
Clear array
## Count Array
Return amount of items in array to parameter
## Array to File

# Text Parameters
## Set Text Param
## File to Text Param
## Save Text to File
## Split Text Param

# Text Arrays
## Enqueue TArray
## Dequeue TArray
## Reset TArray
## Count TArray
## Find TArray
## Get TArray
## Set TArray
## RemoteAt TArray
## File to TArray
## TArray to File

# Dictionaries
## Set Dictionary Value
## Get Dictionary Value
## Clear Dictionary
## Pack Dictionary
## Unpack Dictionary
## JSON to Dictionary
