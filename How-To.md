## How to set up Toggles or Hotkeys
If you want to set different hotkeys or buttons to toggle blendshapes, animations, or anything else, you can do so with either the `Hotkey` node or the `WebSocket` node. 

The [[Hotkey|Callback-Nodes#hotkey]] node can be set to trigger with specific keyboard inputs, but it will not work if the program is in GPU Priority mode or running with admin privileges. 

The [[WebSocket|Callback-Nodes#websocket]] node triggers with specified messages received via WebSocket from other programs, like the StreamDeck or Streamer.bot. To use this node, you will need to activate the WebSockets Receiver under `Settings > Misc > WebSockets`. 

### StreamDeck Buttons
To set up buttons on your StreamDeck that send websocket commands, you will need to install a WebSocket plugin from Elgato's Marketplace. Then make a new WebSocket Message button. Put the VNyan address in URL, and what you want your toggle message to be in Message. This message can be anything, it just needs to match what will be put in the VNyan node.

The VNyan address will be the following, with [PORT] being replaced by your port number:
```
ws://localhost:[PORT]/vnyan
```
Below is an image of what this will look like in StreamDeck:

[[https://github.com/Lunazera/VNyanDoc/blob/37f3d25e751917b1d7d70c2930f8c0465c92c0fb/images/howto/example_websocket_2.png|alt=websocket2]]

In VNyan, make a WebSocket Command node and put the same text that you entered as the Message. Now, anytime that button is pressed, this node will trigger. You can now wire it to what you need. Below is an example of a WebSocket toggle to toggle the Fun blendshape clip:

[[https://github.com/Lunazera/VNyanDoc/blob/37f3d25e751917b1d7d70c2930f8c0465c92c0fb/images/howto/example_websocket_1.png|alt=websocket1]]


Tutorial on using WebSockets to set up VNyan buttons on StreamDeck: https://youtu.be/EEgqxriPWMM?si=9_DEqX30DN6LoTvl

## How to set up Arm Tracking

