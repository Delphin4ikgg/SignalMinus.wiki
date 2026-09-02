# Description
:Reconnect() - Reconnects the _ConnectionLike_, and appends it like it was connected for the first time (i.e. appends it to the **TAIL**)
Accepts no arguments.
# Usage
Use this to connect the _ConnectionLike_ again to the _Signal_, without needing to use a _Signal:Connect()_ function call, avoiding bugs and oversights that you might have made.
# Notes
 - Function itself should be O(1).
 - Might have an edge case related to repeated _:Disconnect()_'s and _:Reconnect()_'s. (Check out _Signal:Fire()_)
# Code Example
Note: We assume you already read the *Home* page of the wiki, and know how to create the signal.
Signal variable is a *Signal* instance, Connection variable is a *ConnectionLike** instance.
```lua
Connection:Reconnect() -- You can't do this since it hasn't been disconected.

Connection:Disconnect()

Connection:Reconnect() -- The ConnectionLike can be fired again!
```
# Advanced
Is actually a "reskin" of _Signal:Connect()_ with additional checks for being connected and not destroyed.