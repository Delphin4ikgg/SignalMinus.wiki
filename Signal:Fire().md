# Description
:Fire() - Dispatches all of the listeners.

If the _Signal_ is destroyed, instead will error with the generic message of the _Signal_ being in a destroyed state.
# Arguments
Accepts any arguments.

Will autocomplete if the _Signal_ is typed. (Ref. _Signal_ in the Home page)
# Usage
Use this to fire all the current listeners of that _Signal_.
# Notes
 - Function itself should be O(n).
 - Also check out _:FireDeferred()_ as it might suit your use case better.
 - May have some edge cases related to repeated _:Reconnect()_'s and _:Disconnect()_'s -- **TODO: Prove that. If so, fix it.**
# Code Example
Note: We assume you already read the *Home* page of the wiki, and know how to create the signal.
Signal variable is a *Signal* instance, Connection variable is a *ConnectionLike** instance.
```lua
Signal:Connect(function(a0:string) print(a0) end)

Signal:Fire("Fired!") -- Outputs "Fired!".
```
# Advanced
Walks the linked list, using the ._next internal pointer (i.e. the usual linked list traversal behavior). 

Uses a cached coroutine, if that coroutine yeilds switches to a multi-threaded approach similar to LemonSignal.
Once the cached coroutine frees up, starts using that again.

Will use task.spawn to execute the connected functions.

Snapshots the tail, and after executing the function, if it detects that the current signal is the tail, stops. Checks every traversal step (i.e. per listener).