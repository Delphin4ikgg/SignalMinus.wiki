# Notes
Consider when i say Module, it is not just the module itself, but the return of a require() call that has its first argument set to the path to the ModuleScript containing the SignalMinus instance, which is the module itself, which can either look something like game.ReplicatedStorage.Shared.Signal or "@game/ReplicatedStorage/Shared/Signal".

**Signal- and SignalMinus are the same thing.** Signal- being the original/official name, and SignalMinus being a fallback name.

**Everything in italic, so _like this_, is a reference to a _Signal_ or a _ConnectionLike_ instance and its methods/variables.**

Instance meaning a unique copy, created by using any methods specified in the API section.

So Signal, references any signal, but in this case it references the Module itself.

While _Signal_ references the exact instance of a _Signal_, which was created by either calling the Module/Signal itself, or by using the .new() method.

**You can also use .Wrap() to wrap an existing RBXScriptSignal and turn it into a _Signal_.** (Ref. API section for more info)

This will not however, override that RBXScriptSignal, but merely create an instance of a _Signal_, that listens to that RBXScriptSignal and fires (i.e. dispatches) with the arguments it passed, on the RBXScriptSignal firing.

Bold is used to mark something as important. So if you see something in bold, **pay attention to it**.

This is pretty much my honest thoughts about my Signal Module. So don't expect me boasting about performance and saying that its the best Signal Module.

Also, 
# Description
Signal- is a doubly-linked, yield-safe with a FIFO (First-in, First-Out) dispatch order Signal Module for Roblox, written in pure Luau.

It requires the task library, and support for newproxy(). It is recommended you use this in newer projects.

Signal- recycles a cached thread, but if that thread yeilds, the _Signal_ starts using a thread pool.

Its dispatches snapshot the tail, stopping the traversal if it reaches it, will execute the tail function although, the check is only performed before traversal to the next _ConnectionLike_ node.

The Signal Module was designed to be a generalist, having a somewhat simple API, but still a feature rich one, while not having major drawbacks, and combining 2 different ways of thread reuse, avoiding most of their flaws, but adds new ones sadly.
# API
## Signal Creation
There are multiple ways to create a new _Signal_ instance.

But first you have to require it. And then using the return of the require() call you can...

### First way
Call the table directly. The returned metatable will be a fully working _Signal_ instance.
### Second way
Call the .new() function. It will have the same return as using the first way.
### Third way
Call the .Wrap() function. Functions the same as any other way of creation, but this _Signal_ instance will fire if the wrapped signal fires.

You have to pass a RBXScriptSignal as its first argument. Because of that auto-complete by generics via arguments inside the constructor function is rendered invalid. Use alternative methods for that if you use Wrap, especially since it doesn't pull the function types from the RBXScriptSignal.
### Example:
```lua
local Signal = require(**Path to the Signal Module location**)
local Players = game:GetService("Players")

local New = Signal()
local AltWay = Signal.new()
local Wrapped = Signal.Wrap(Players.PlayerAdded)
```
## Signal Auto-Complete
You can also make those Signal instances auto complete. This can be done by utilizing defaults, typecasts and whatever else you like, or even just passing the variables as an argument inside of the constructor functions! (i.e. either Signal() or Signal.new())
### Example:
```lua
local Signal = require(**Path to the Signal Module location**)

local New = Signal() :: Signal<boolean>
local AltWay: Signal<boolean> = Signal()
local OnlyNew = Signal<<boolean>>()

local OrMaybe = Signal(true)
```
## Signal Instance Usage
Refer to the other pages for the exact function documentations.
### Example:
```lua
... -- The creation of "new" and the require call.

print(#new) -- Returns 0
print(new:Len()) -- Returns 0 too. Same as #new, no performance difference.

local connection = new:Connect(function()
    print("I fired!")
end)

print(#new) -- Returns 1.
print(new:Len()) -- Returns 1 too.

new:Fire() -- "I fired!".

connection:Disconnect()

new:ConnectPriority(function(a0: boolean)
    print(`Im first! Also the bool is: {a0}`)
end)

print(new:GetConnections()) -- "{ConnectionLike, ConnectionLike}" Will not look like that in-game but this is just an abstraction.

new:Fire(true) -- "Im first! Also the bool is: true".

connection:Reconnect()

new:Once(function()
    print("Only once!")
end)

new:Fire() -- "Im first! Also the bool is: nil". "I fired!", "Only once!"

connection:Destroy()
connection:Reconnect() -- Will error! Because the _ConnectionLike_ is destroyed! (Doesn't mean its GC'ed yet tho.)

new:Fire() -- "Im first! Also the bool is: nil"

new:FireDeferred(false)

local isbool = new:Wait()
-- Will halt the thread it was called in. After the _Signal_ is fired will resume returning the arguments that the fire function call provided.
-- Will fire because FireDeferred was called, instead of the regular fire!

print(isbool) -- false

Signal:DisconnectAll() -- Disconnects every listener
Signal:Destroy()
-- Does the same, but renders the Signal useless, making all the functions error on call.
-- Also disconnects the RBXScriptConnection if the Signal instance was created with .Wrap().
```

## Signal Variables

Mainly check out _ConnectionLike.Connected_.

This part covers what "Wake_Waiters_On_Signal_Destroy" does, and what Signal.Is() does.

### Waking Waiters On :Destroy() or :DisconnectAll() function calls
The variable name "Wake_Waiters_On_Signal_Destroy" may suggest that it only wakes waiters on a _Signal:Destroy()_ function call, but it will also wake them on a _Signal:DisconnectAll()_ function call, with their respective messages.

:Destroy() - "Signal-: Signal was destroyed."
:DisconnectAll() - "Signal-: Signal was disconnected."

If it is set to false the :Wait() calls will be left hanging even after calling _Signal:Destroy()_ or _Signal:DisconnectAll()_. On any _ConnectionLike_ method call waiting threads will be left hanging, ignoring the variable.
### Signal.Is()
Returns a variable that determines if the table is **probably** a _Signal_ instance.

It uses a global (Global in terms of that it is shared between all the _Signal_ instances) "_marker" internal variable, which is a reference to the "UNIVERSAL_MARKER", which in itself is a userdata created via newproxy(false) function call. 

**Not foolproof.** But reliable enough to be a valid function. Feel free to change the "_marker" internal variable (i.e. the _marker variable inside of the _Signal_ instance) to anything you like but do note this will make it so that this function will likely return false, even if the _Signal_ instance is a valid _Signal_ instance.

# Why Signal-?
Signal- is somewhat feature rich, but still maintains a clean and concise API.

Signal- could fit pretty much anywhere, supporting all the core features, and adding somewhat new ones like _Signal:ConnectPriority()_ and _Signal:FireDeferred()_.

It was made to be flexible, supporting multiple ways to create a _Signal_ instance and not only that, debug them!

If the project is new, and you are not sure what exactly you will need, or you're just lost, maybe this is the Signal Module for you.

It may not be the fastest for your use case, but it should be generally fast in most applications. (Although it is known that it lacks in non-yielding listeners in terms of speed.)
# FAQ

Q: Where can I get the Signal- Module?

A: Check out releases page on this repo, it should contain the newest rbxm file containing the module. You just need to import it into studio.

Q: Is it named Signal- because its a worse version of Signal+?

A: No, i don't think those 2 Signal Modules are even related. Although I did start the development of Signal- because I was not pleased with Signal+ and wanted to try to make my own implementation.

Q: Did you make up these questions?

A: Yes I did.

# Credits
**JDJDMNNEN (aka. delphin4ik)** - Made the Signal module.

**BlueCritical (aka. bluetact or blue)** - Added the Signal class type generics.