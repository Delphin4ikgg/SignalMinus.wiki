# Description
:Reconnect() - Reconnects the _ConnectionLike_, and appends it like it was connected for the first time (i.e. appends it to the **TAIL**)
Accepts no arguments.
# Usage
Use this to connect the _ConnectionLike_ again to the _Signal_, without needing to use a _Signal:Connect()_ function call, avoiding bugs and oversights that you might have made.
# Notes
 - Function itself should be O(1).
 - Might have an edge case related to repeated _:Disconnect()_'s and _:Reconnect()_'s. (Check out _Signal:Fire()_)