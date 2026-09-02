# Description
:Destroy() - Disconnects the _ConnectionLike_, and disallows subsequent _:Reconnect()_ function calls.

Also sets the connected state to false, and sets the _ConnectionLike_ to a destroyed state

Accepts no arguments.
# Usage
Use this to disconnect the _ConnectionLike_ but also disallow the usage of _:Reconnect()_ on it, and also sets the connected state to false.
# Note
 - Function itself should be O(1).
# Code Example
Note: We assume you already read the *Home* page of the wiki, and know how to create the signal.
Signal variable is a *Signal* instance, Connection variable is a *ConnectionLike** instance.
```lua
Connection:Disconnect()

Connection:Reconnect()

Connection:Destroy() -- Same as :Disconnect() but now you can't reconnect!

Connection:Reconnect() -- Errors now.
```
# Advanced
The function sets the _destroyed internal flag in the ConnectionLike. You may set it back to false, although any issues caused by this are your fault.