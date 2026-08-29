# Description
:Destroy() - Disconnects the _ConnectionLike_, and disallows subsequent _:Reconnect()_ function calls.

Also sets the connected state to false, and sets the _ConnectionLike_ to a destroyed state

Accepts no arguments.
# Usage
Use this to disconnect the _ConnectionLike_ but also disallow the usage of _:Reconnect()_ on it, and also sets the connected state to false.
# Note
 - Function itself should be O(1).