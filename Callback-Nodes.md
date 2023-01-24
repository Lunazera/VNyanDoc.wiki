# Twitch Callbacks
## Channel Points
Triggers on channel point redeems.

### Node Fields
**Redeem Name**
> Case-sensitive name of the channel point redeem

## Bits
Triggers on bits received. Built-in parameter [message] contains amount of bits.
### Parameters
**[message]**
> Contains amount of bits

### Node Fields
**Min Bits**
> Minimum amount of bits to trigger

**Max Bits**
> Maximum amount of bits to trigger

## Subscriptions
Triggers once per subscription.

## Follows
Triggers on new follow.

## Raids
Triggers on incoming raids.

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
### Node Fields
**Command**
> Command to trigger

**Userlevel**
> Userlevel required to trigger

**Allowed username**
> Only allow specific username to trigger

**Excluded username**
> Exclude specific username from triggering

# Other Callbacks
## WebSocket
Triggers on websocket commands
## Hotkey
Triggers on global hotkey press
## Timer
Triggers on timer
## Trigger
Triggers with Call Trigger-node
## Application Start
Triggers on application start
## Avatar Loaded
Triggers after loading avatar
## World Loaded
Triggers after loading world
# Collision
Triggers on collision