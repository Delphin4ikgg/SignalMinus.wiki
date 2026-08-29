# Description
:Len() - Returns a number representing the number (i.e. count) of all the current **ALIVE** _ConnectionLike_'s.

**Alive** meaning that the _ConnectionLike_ is currently connected, and can be traversed.

Doesn't care is the _Signal_ is destroyed. But will return 0 in that case, as both _Signal:Disconnect()_ and _Signal:DisconnectAll()_ set _len (internal variable, thats why the call is O(1)) to 0.

Accepts no arguments.
# Usage
Use this to get the number or count of all the current **ALIVE** _ConnectionLike_'s.
# Notes
 - Function itself should be O(1).
 - Extremely cheap to call. Don't be afraid to call it multiple times.
 - You could also use #_Signal_, it will return the same number as :Len().