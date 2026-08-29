# Description
:Destroy() - Disconnects all the current listeners, unbinding them, and sets the _Signal_ to a destroyed state.

Will wake waiters if "Wake_Waiters_On_Signal_Destroy" is true, with a message "Signal-: Signal was destroyed."

Accepts no arguments.
# Usage
Use this to disconnect all the current listeners, and disallow subsequent _:Connect()_ calls, and anything related to it. (i.e. _:ConnectPriority()_, _:Wait()_ and _:Once()_ and _:Reconnect()_)
# Note
 - Function itself should be O(n).