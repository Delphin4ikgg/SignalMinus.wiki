# Description
Same as _:Connect()_ (ref. _Signal:Connect()_), but disconnects itself first time it is dispatched.
# Usage
Use this if you need to use _:Connect()_ but it needs to fire only once.
# Notes
 - Function is a _:Connect()_ function call, disconnects itself first time it is dispatched.
 - Because of that inherits the same O(1) time complexity.
# Code Example
Note: We assume you already read the *Home* page of the wiki, and know how to create the signal.
Signal variable is a *Signal* instance, Connection variable is a *ConnectionLike** instance.
```lua
Signal:Once(function() print("Yay!") end)

Signal:Fire() -- "Yay!"
Signal:Fire() -- Nothing, the ConnectionLike disconnected itself.
```
# Advanced
The function wrapper explicitly checks if the ConnectionLike is connected, before running anything. Should prevent any race conditions.