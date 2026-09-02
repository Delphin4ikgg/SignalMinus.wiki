# Description
:Disconnect() - Disconnects the _ConnectionLike_, and sets the connected state to false.

Accepts no arguments.
# Usage
Use this to disconnect the _ConnectionLike_, and sets the connected state to false.

You can use _:Reconnect()_ afterwards.
# Note
 - Function itself should be O(1).
# Code Example
Note: We assume you already read the *Home* page of the wiki, and know how to create the signal.
Signal variable is a *Signal* instance, Connection variable is a *ConnectionLike** instance.
```lua
Connection:Disconnect()

Signal:Fire() -- Will not fire that ConnectionLike anymore since it has been disconnected!

Connection:Reconnect() -- The same ConnectionLike can be reconnected, it can fire now.
```
# Advanced
Will not reset the ._next or ._prev pointers to prevent issues. Sets Connected to false.