# Description
:DisconnectAll() - Disconnects all the current listeners, unbinding them.

Will wake waiters if "Wake_Waiters_On_Signal_Destroy" is true, with a message "Signal-: Signal was disconnected."

Accepts no arguments.

Will error on a destroyed state, throwing a generic error.
# Usage
Use this to disconnect all the current listeners.
# Note
 - Function itself should be O(n).