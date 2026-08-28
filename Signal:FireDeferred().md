# Description
Same as _:Fire()_ (ref. _Signal:Fire()_), but uses task.defer to defer the _:Fire()_ function call.
# Usage
Use this if you need to use _:Fire()_ but need it to be deferred, as this function is safer for that.
# Notes
 - Function is a _:Fire()_ function call wrapped in a task.defer, with an additional checks.
 - Because of that inherits the same O(n) time complexity.