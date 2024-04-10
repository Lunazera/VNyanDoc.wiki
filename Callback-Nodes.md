# Twitch Callbacks
## Channel Points
Triggers on channel point redeems.
### Parameters
**[message]**
> Contains redeem message converted to number

**&lt;username&gt;**
> Contains user's Twitch display name

**&lt;message&gt;**
> Contains optional message of redeem

### Node Fields
**Redeem Name**
> Case-sensitive name of the channel point redeem

## Bits
Triggers on bits received. Built-in parameter [message] contains amount of bits.
### Parameters
**[message]**
> Contains amount of bits

**&lt;username&gt;**
> Contains user's Twitch display name

**&lt;message&gt;**
> Contains chat message

### Node Fields
**Min Bits**
> Minimum amount of bits to trigger

**Max Bits**
> Maximum amount of bits to trigger

## Subscriptions
Triggers once per subscription.
### Parameters
**&lt;username&gt;**
> Contains user's Twitch display name

## Follows
Triggers on new follow.
### Parameters
**&lt;username&gt;**
> Contains user's Twitch display name

## Raids
Triggers on incoming raids.
### Parameters
**&lt;username&gt;**
> Contains user's Twitch display name

### Node Fields
**Min Raiders**
> Minimum amount of raiders to trigger

**Max Raiders**
> Maximum amount of raiders to trigger

## Hype Train
Triggers on Hype Train status change.

### Node Fields
**Train Status**
> Status of hype train to trigger.

## Commands
Triggers on chat commands starting with !-character.
### Parameters
**&lt;username&gt;**
> Contains user's Twitch display name

### Node Fields
**Command**
> Command to trigger

**Userlevel**
> Userlevel required to trigger

**Allowed username**
> Only allow specific username to trigger

**Excluded username**
> Exclude specific username from triggering

## Chat message
Triggers on every chat message
### Parameters
**&lt;username&gt;**
> Contains user's Twitch display name

**&lt;message&gt;**
> Contains the chat message

### Node Fields
**Userlevel**
> Userlevel required to trigger

**Allowed username**
> Only allow specific username to trigger

**Excluded username**
> Exclude specific username from triggering

# Other Callbacks
## WebSocket
Triggers on websocket commands
### Node Fields
**Command Text**
> Command to trigger

## Hotkey
Triggers on global hotkey press

## Timer
Triggers on timer
### Node Fields
**Timer Name**
> Name of the timer to trigger on

## Trigger
Triggers with Call Trigger-node
### Node Fields
**Trigger Name**
> Trigger Name to trigger on

## Application Start
Triggers on application start
## Avatar Loaded
Triggers after loading avatar
## World Loaded
Triggers after loading world
# Collision
Triggers on collision
### Node Fields
**Collision Type**
> Collision type to trigger on

**Item Tag Filter**
> Filter by item type specified in item spawn-node. Empty will trigger on every item.

## Leap Motion Status
Triggers whenever tracking status of hands change
### Node Fields
**Hand**
> Which hand to react to

**Tracking Status**
> Which status to react to
