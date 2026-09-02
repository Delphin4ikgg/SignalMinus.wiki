# Description
:Len() - Returns a number representing the number (i.e. count) of all the current **ALIVE** _ConnectionLike_'s.

Is an estimation, rather than a true number. Should be true most of the time, but there may be some edge cases.

**Alive** meaning that the _ConnectionLike_ is currently connected, and can be traversed.

Doesn't care if the _Signal_ is destroyed. But will return 0 in that case, as both _Signal:Destroy()_ and _Signal:DisconnectAll()_ set _len (internal variable, that's why the call is O(1)) to 0.

Accepts no arguments.
# Usage
Use this to get the number or count of all the current **ALIVE** _ConnectionLike_'s.
# Notes
 - Function itself should be O(1).
 - Extremely cheap to call. Don't be afraid to call it multiple times.
 - You could also use #_Signal_, it will return the same number as :Len().
# Code Example
Note: We assume you already read the *Home* page of the wiki, and know how to create the signal.
Signal variable is a *Signal* instance, Connection variable is a *ConnectionLike** instance.
```lua
if Signal:Len() == #Signal then
  print("They are equal!")
end
print(Signal:Len()) -- Prints out the estimate of the current number of alive connections
```
# Advanced
You can also use #Signal instead of :Len(). Both work fine. In fact they are 1 to 1.