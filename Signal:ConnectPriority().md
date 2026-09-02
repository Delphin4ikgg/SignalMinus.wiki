# Description
Same as _:Connect()_ (ref. _Signal:Connect()_), but appends to the **HEAD** instead.
# Usage
Use this if you need to use _:Connect()_ but need to fire the function first.
Keep in mind this will be overridden by subsequent _Signal:ConnectPriority()_ calls, on the same _Signal_.
# Notes
 - Function is a _:Connect()_ function call, just appends to the start of the _linked list_ instead.
 - Because of that inherits the same O(1) time complexity.
# Code Example
Same as _Signal:Connect()_, except the function name is different
# Advanced
Appends to the head instead. No real additional computational overhead compared to _Signal:Connect()_