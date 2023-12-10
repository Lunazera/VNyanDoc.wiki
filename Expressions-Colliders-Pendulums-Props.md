# Expressions, Colliders, Pendulums and Props
## Expressions
VNyan's Expression menu allows you to create Blendshape rulesets or conditions to trigger or control other blendshapes. For instance, if you want a "laughter" expression to activate when both your eyes are closed and your mouth is smiling and open, you could set an expression that does this. 

## Colliders
VNyan has a few built-in colliders that are mainly used for interactions within VNyan. Many physics effects like the water and slime nodes, or item interactions like for the drop node or food node rely on these colliders. You can adjust the size and placement of these colliders to your avatar in the Colliders etc menu.

These colliders might impact other elements on your model if they interact with other colliders in the world, such as particle emitters. For particle emitters, if they are set to collide with only the default setting and nothing else, then they will not interact with VNyan's built-in colliders.

There are also settings specific for the placement of food items here.

## Pendulum Chains
VNyan features a Pendulum chain physics system. These can be used to create things like eye wobbles, flowy arm or rig movements, or more!

## Props
VNyan has a system for placing props on your model that you can access from the side menu. 

There are a few types of props you can add: .png images, .gif animated images, vnyan props, Spout2 sources, Text, and browser sources.

### VNyan Prop object
VNyan has it's own package bundle for props that can be made in unity using the VNyan SDK.

#### Prop Parameters
VNyan Prop objects can be linked to different parameters to control or change them. These would be set in Unity when creating the prop object.

For example, you could link animations in the prop to different parameter values. In VNyan, by setting or changing the specified parameter value, this will effect the prop.

### Spout2 prop
You can load Spout2 sources as props, allowing you to bring in any source that can send Spout2. This could be other instances of VNyan, or a Live2D model from VTube Studio.

You could also use the [Spout2 Plugin for OBS](https://github.com/Off-World-Live/obs-spout2-plugin) to send sources in OBS to VNyan. For example, you could add the FugiTech Reactive discord app by first bringing it into OBS, and then sending it to VNyan as a Spout2 prop.

### Text
You can add simple text to your model or environment.

### Browser prop
You can load a website or local html file as a browser prop. This could be used to bring twitch chat or different overlays into your VNyan environment.

There is no support for interacting with the prop, so you will not be able to click or navigate within the website itself. If a website requires login or authentication this won't work either.

## Prop Controls
### Toggle Prop Node
You can toggle the visibility of any prop by using the Toggle Prop node.
