# VNyan Settings

## Tracking Layers
VNyan has many layers of animation that are blended and added to your model. From the initial base layer, there are separate layers for each type of tracking (Web Camera, ARKit, Leap Motion, and four VMC layers), the pose system, the animation system, the PoseLayer (used by the Expressive Body Tilt and other plugins), and the Additive Bone Rotation nodes. 

Unless otherwise specified, you should assume that all tracking layers are blended after the base layer. Some exceptions to this are the PoseLayer which applies between tracking and the Additive Bone Rotation nodes, and the Pose and Animation systems which can be set to apply the Leap Motion tracking afterwards.

### Base Layer
Allows you to apply a default Arm Angle onto the base layer of your model to position your arms out of T-Pose. Root Rotation will turn the root of your model if you need to adjust your model's default angle.

### Web Camera Tracking

### ARKit Tracking
Takes in tracking from either VTube Studio, MeowFace or iFacialMocap

### Leap Motion Tracking
- Hand Speed sliders apply a smoothing transition between when tracking is lost and found.
- Mirror Hands reverses the tracking between your left and right arms. Note that this will not be reflected in the Leap Motion nodes nor the builtin hand gesture parameters.

### VMC Layers
VNyan can take in four simultaneous VMC layers that you can use to bring in tracking from external sources.

#### VMC Tracker Mapping
Allows you to bind tracker names received through VMC-protocol to 32 different VNyan Tracker slots. The tracker slots can then be used with Props.

To use this feature your tracker needs to be able to send Tracker transforms through VMC-protocol. The VMC-addresses used are:
- `/VMC/Ext/Tra/Pos`
- `/VMC/Ext/Con/Pos`
- `/VMC/Ext/Hmd/Pos`

To see a list of your tracker names, load up your avatar and connect VMC-tracking. Then open the Monitor-window and scroll to the bottom to find the VMC Tracker list.

## Tracking Effects

### Expressive Body Tilt
Based on graph originally developed by Nile.
Contains three sliders for Rotating, Tilting, and Lifting your model's body based on your head-tracking. 


### Breathing Motion
Based on graph originally developed by Lunazera.
Contains sliders for multipliers applied to the breathing Speed, Rotation, model Lift, and Scale of the Upper Chest bones and child bones connected to that. Also included is a toggle to link breathing rate to the built-in heart-rate parameter driven by a Pulsoid connection.

### Arm Sway
Based on graph originally developed by Hebi.
Contains sliders for the amount of sway produced by X or Y movement and the Breathing effect, and sliders for the amount of sway added onto the Shoulder bone, Upper and Lower Arm bones, Hand bone, and finger bones.


## Graphics
Various settings for VNyan display and performance

### Window Size
Sets the width and height of VNyan's window. This can also be set with the Set Resolution node.

### Graphics Settings
Allows you to set Anti-aliasing, SMAA, and limit the FPS. Some timing within VNyan can depend on the FPS you set, and setting an FPS too high can reduce performance in other games and programs, so it's recommended you set the FPS to 60 here.

### UI Settings
UI Scale multiplier, colour themes, and a toggle for showing the hotkey help at the bottom left of the screen. You can also create and load your own custom themes to use with VNyan by saving them under `vnyan/Themes`. Refer to the included theme JSON files as a reference.

### Spout2 Sender
VNyan supports sending a clean and resource-light Spout2 feed that can be captured in other programs like OBS

### NDI Sender
VNyan supports NDI and tools or programs based on the NDI protocol (like MultiV)

### Virtual Web Camera
VNyan can be used as a web camera to be picked up by other Windows programs. You can load a background image that will be applied behind your model.

## Audio
Volume sliders for the program as a whole, the built-in Bonk effect, and the built-in Confetti effect.

### AudioLink Input
Audio device to use for AudioLink components

### Lip Sync Input
Audio device to use for lip syncing, with Gain and Smoothing sliders. VNyan supports the base viseme blendshapes for `A`, `I`, `U`, `E`, and `O`, as well as the expanded visemes for `SIL`, `CH`,`DD`,`FF`,`KK`,`NN`,`PP`,`RR`,`SS`, and `TH`.

## Misc
### Camera Settings
### Position Settings
### Springbone Wind Settings
### Websockets
### OSC Receiver Port
### Additional Settings
- Accumulate Blendshapes with Add instead of Max
- Don't update avatar meshes when off screen
- Allow 3rd party Mods/Plugins
- Cache VSFAvatars for fast reload
- Hide NSFW Integrations

## Services
### Twitch
### Youtube
### Kick
### Chaturbate
### Lovense

# Other Menu Settings

## Colliders

## Effects

## Lights

## Load Avatar

## Load World

## Monitor

## Help