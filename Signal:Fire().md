# Description
:Fire() - Dispatches all of the listeners.

If the _Signal_ is destroyed, instead will error with the generic message of the _Signal_ being in a destroyed state.
# Arguments
Accepts any arguments.

Will autocomplete if the _Signal_ is typed. (Ref. _Signal_)
# Usage
Use this to fire all the current listeners of that _Signal_.
# Notes
 - Function itself should be O(n).
 - Also check out _:FireDeferred()_ as it might suit your use case better.
 - May have some edge cases related to repeated _:Reconnect()_'s and _:Disconnect()_'s -- **TODO: Prove that. If so, fix it.**