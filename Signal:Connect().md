# Description
:Connect() - Creates a new _ConnectionLike_ metatable (ref. _ConnectionLike_), appending it to the **TAIL** of the _linked list_.

If the _Signal_ is destroyed, instead will error with the generic message of the _Signal_ being in a destroyed state.
# Arguments
Accepts a function as its first argument. You can specify what arguments will the function accept.

Will autocomplete if the _Signal_ is typed. (Ref. _Signal_)
# Usage
Use this to connect a function to the _Signal_. Pretty simple right?
# Notes
 - Function itself should be O(1).
 - Also check out _:Once()_, _:Wait()_ and _:ConnectPriority()_, as they might suit your use case better.
# Code Example
Note: We assume you already read the *Home* page of the wiki, and know how to create the signal.
Signal variable is a *Signal* instance, Connection variable is a *ConnectionLike** instance.
```lua
Signal:Connect(function(a0:boolean)
  print(a0)
end)

Signal:Fire(true) -- Prints out "true"!
```
# Advanced
Creates a new ConnectionLike instance, if no tail is present, sets the tail and the head, otherwise appends to the tail by shifting it in the linked list.