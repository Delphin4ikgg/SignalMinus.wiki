# Description
Same as _:Connect()_ (ref. _Signal:Connect()_), but disconnects itself first time it is dispatched, and resumes the thread that called it after being dispatched.

Will return the arguments passed in the _:Fire()_ function call as the return of the _:Wait()_ function call.

**WILL halt the execution of the thread that it was called in!**

The function stores the thread in an internal variable called "_waitingThread" which will be spawned if "Wake_Waiters_On_Signal_Destroy" is set to true.

Otherwise if "Wake_Waiters_On_Signal_Destroy" is false, it will halt endlessly until it is dispatched.

If "Wake_Waiters_On_Signal_Destroy" is true, and the ConnectionLike is either disconnected by using _Signal:DisconnectAll()_ or _Signal:Destroy()_ the thread that called _:Wait()_ function will resume with the respective message passed as an argument. 

**THE MESSAGE IS A STRING. IT DIFFERS DEPENDING ON WHAT FUNCTION DISCONNECTED IT. WILL NOT RESUME IF THE _ConnectionLike_ ITSELF, NOT THE SIGNAL WAS DESTROYED OR DISCONNECTED.**

If you wish to leave the threads hanging on either a _Signal:DisconnectAll()_ or _Signal:Destroy()_ function call, set "Wake_Waiters_On_Signal_Destroy" to false. It is located at the **TOP** of the module.

The variable is a const, and is **GLOBAL** to all _Signal_'s.
# Usage
Use this if you need to use _:Connect()_ but it needs to fire only once, and need to halt execution until the first dispatch, with the arguments passed as the return of the function.
# Notes
 - Function is a _:Connect()_ function call, disconnects itself first time it is dispatched and resumes the thread that called it.
 - Because of that inherits the same O(1) time complexity.
# Code Example
Note: We assume you already read the *Home* page of the wiki, and know how to create the signal.
Signal variable is a *Signal* instance, Connection variable is a *ConnectionLike** instance.
```lua
Signal:FireDeferred(true)

local bool = Signal:Wait()

print(bool) -- "true".
```
# Advanced
Same as :Once() but, it stores the thread in an internal variable as explained already.