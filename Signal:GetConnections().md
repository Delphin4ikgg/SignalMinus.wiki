# Description
:GetConnections() - Returns an array of **ALIVE** _ConnectionLike_'s.

**Alive** meaning that the _ConnectionLike_ is currently connected, and can be traversed.

If the _Signal_ is destroyed, instead will error with the generic message of the _Signal_ being in a destroyed state.

Accepts no arguments.
# Usage
Use this to get a **SNAPSHOT** of the **ALIVE** (i.e. traversable by a _:Fire()_ call) _ConnectionLike_'s
# Notes
 - Function itself should be O(n).
 - The returned array should be used for **Debugging**. You can utilize it for anything other than that, but the function is mainly for **Debugging** purposes
 - May have some edge cases related to repeated _:Reconnect()_'s and _:Disconnect()_'s as it inherits the same traversal code as _:Fire()_ -- **TODO: Prove that. If so, fix it.**
# Code Example
Note: We assume you already read the *Home* page of the wiki, and know how to create the signal.
Signal variable is a *Signal* instance, Connection variable is a *ConnectionLike** instance.
```lua
for _, i in Signal:GetConnections() do
  print(i)
end
```
# Advanced
Returns a **SNAPSHOT** of the _ConnectionLike_'s, again a **SNAPSHOT**. Setting a key to nil in that array will change nothing in reality.

Use this for whatever you want.