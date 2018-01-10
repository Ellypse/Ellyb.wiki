The GameEvents module makes listening to game events easier.

## registerHandler(event, callback)

Register a new `callback` for the given `event`. It will return a `handlerID` that can be used later for unregistering the callback if necessary.

```lua
local handlerID = Ellyb.GameEvents.registerHandler("PLAYER_ENTERING_BATTLEGROUND", myCallbackFunction)
```

## unregisterHandler(handlerID)

Unregister a callback using its `handlerID`.

```lua
local handlerID = Ellyb.GameEvents.registerHandler("PLAYER_ENTERING_BATTLEGROUND", myCallbackFunction)
Ellyb.GameEvents.unregisterHandler(handlerID)
```

## fireEvent(event, ...)

Will call all callbacks registered for the given `event`, passing through the rest of the arguments.

```lua
Ellyb.GameEvents.fire("PLAYER_FLAGS_CHANGED", "target")
```