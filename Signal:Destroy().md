# Description
:Destroy() - Disconnects all the current listeners, unbinding them, and sets the _Signal_ to a destroyed state.

Will wake waiters if "Wake_Waiters_On_Signal_Destroy" is true, with a message "Signal-: Signal was destroyed."

Accepts no arguments.
# Usage
Use this to disconnect all the current listeners, and disallow subsequent _:Connect()_ calls, and anything related to it. (i.e. _:ConnectPriority()_, _:Wait()_ and _:Once()_ and _:Reconnect()_)
# Note
 - Function itself should be O(n).
# Code Example
Note: We assume you already read the *Home* page of the wiki, and know how to create the signal.
Signal variable is a *Signal* instance, Connection variable is a *ConnectionLike** instance.
```lua
Signal:Destroy() -- Nothing after this can really be done. Consider this a "dead-end" function.
```
# Advanced
Sets the internal _Signal_ not _ConnectionLike_'s destroyed state to true, invalidating and forcing all the functions to error, except :Destroy() itself.

Will instantly unlink the linked list from the _Signal_. Preventing any and all subsequent :Fire() calls, if any somehow occur bypassing the destroyed flag.

Operates similarly to :DisconnectAll() except the instant unlink quirk.