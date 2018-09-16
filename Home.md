Welcome to the Open-Source-Santos wiki!

# Functions 
-------------------------
Functions used on players
-------------------------
* AddMoney(num amount)
* TakeMoney(num amount) you can also do AddMoney(-amount)
-------------------------
Example code
-------------------------
```lua
local isCool = true 
if isCool == true then 
   LocalPlayer():AddMoney(250 * 10^3)
end
-- or if you're cool
local pPlayer = LocalPlayer()
local giveMoney = pPlayer:AddMoney(250 * 10 ^ 3) 
if isCool == true then 
   giveMoney()
end 
```
# Writing a simple script 
