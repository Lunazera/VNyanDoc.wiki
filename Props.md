# Props
VNyan has a system for placing props on your model that you can access from the side menu. 

There are a few types of props you can add: .png images, .gif animated images, vnyan props, Spout2 sources, Text, and browser sources.

## VNyan Prop object
VNyan has it's own package bundle for props that can be made in unity using the VNyan SDK.

## Spout2 prop
You can load Spout2 sources as props, allowing you to bring in any source that can send Spout2. This could be other instances of VNyan, or a Live2D model from VTube Studio.

You could also use the [Spout2 Plugin for OBS](https://github.com/Off-World-Live/obs-spout2-plugin) to send sources in OBS to VNyan. For example, you could add the FugiTech Reactive discord app by first bringing it into OBS, and then sending it to VNyan as a Spout2 prop.

## Text
You can add simple text to your model or environment.

## Browser prop
You can load a website or local html file as a browser prop. This could be used to bring twitch chat or different overlays into your VNyan environment.

There is no support for interacting with the prop, so you will not be able to click or navigate within the website itself. If a website requires login or authentication this won't work either.

## Prop Controls
### Toggle Prop Node
You can toggle the visibility of any prop by using the Toggle Prop node.

### Prop Parameters
VNyan Prop objects can be linked to different parameters to control or change them. These would be set in Unity when creating the prop object.

For example, you could link animations in the prop to different parameter values. In VNyan, by setting or changing the specified parameter value, this will effect the prop.
