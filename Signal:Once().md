# Description
Same as _:Connect()_ (ref. _Signal:Connect()_), but disconnects itself first time it is dispatched.
# Usage
Use this if you need to use _:Connect()_ but need it needs to fire only once.
# Notes
 - Function is a _:Connect()_ function call, disconnects itself first time it is dispatched.
 - Because of that inherits the same O(1) time complexity.