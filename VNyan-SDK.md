
Recommended Unity version: **[Unity 2020.3.48](https://unity.com/releases/editor/whats-new/2020.3.48)** with **[UniVRM 0.104](https://github.com/vrm-c/UniVRM/releases/tag/v0.104.0)**

### VSeeFace SDK
If you are working with the [VSeeFace SDK](https://github.com/emilianavt/VSeeFaceSDK), then it's recommended to use **Unity 2019.4.31** and **[UniVRM 0.89](https://github.com/vrm-c/UniVRM/releases/tag/v0.89.0)**

If you require any VNyan SDK components to work on a vsfavatar, you can add them to the whitelist export in `AvatarCheck.cs` (found [here in the VSF SDK](https://github.com/emilianavt/VSeeFaceSDK/blob/master/VSF%20SDK/AvatarCheck.cs)). Or disable this check from the vsfavatar export completely. Likely the model will not work in VSeeFace anymore, but should load without issue in VNyan.

## VNyan Components

## AvatarInterface
### PoseLayer

### Anim Param Link
Used to link VNyan parameters to animator float parameters. You can use these to control blendtrees

### Avatar Bone Follower

### Avatar Object Follower

### Avatar Transform Link

### Blendshape Param Link

### Call VNyan Trigger

### Camera Look At

### Droppable Object
Droppable objects can collide with each other, meaning that they can pile up on top of each other over time. When making a droppable object, don't include other conflicting scripts on the object (like the Throwable Object script), otherwise collision with other dropped items might not function properly.

### Edible Item

### Injected Anim

### Orientation Trigger

### Particle Object

### Proximity Trigger

### Set Browser Content

### Set Browser URL

### Set Layer

### Set Parameter

### Set Shader Float From Param

### Set Text Value

### Set Transform From Param

### Throwable Object

### UI Browser

### VNyan Camera

### World

### World Lightmap Settings

## Other Whitelisted Components
- uWindowCapture
- Cinemachine
- Embedded Browser
- VSFavatar