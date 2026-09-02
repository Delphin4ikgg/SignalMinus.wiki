# Description
:DisconnectAll() - Disconnects all the current listeners, unbinding them.

Will wake waiters if "Wake_Waiters_On_Signal_Destroy" is true, with a message "Signal-: Signal was disconnected."

Accepts no arguments.

Will error on a destroyed state, throwing a generic error.
# Usage
Use this to disconnect all the current listeners.
# Note
 - Function itself should be O(n).
# Code Example
Note: We assume you already read the *Home* page of the wiki, and know how to create the signal.
Signal variable is a *Signal* instance, Connection variable is a *ConnectionLike** instance.
```lua
Signal:Connect(function() print("1") end)

Signal:DisconnectAll()

Signal:Fire() -- Outputs nothing, all the listeners are unlinked.
```
# Advanced
Traverses the linked list the same as a :Fire() call