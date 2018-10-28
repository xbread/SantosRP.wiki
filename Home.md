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
   -- now write some awesome codenz in here
end 
```
# Writing a simple script 
This is going to be used on a simple entity. You can see how to make an entity [here](https://www.youtube.com/watch?v=uE5A4AwwIK8)

```lua 
ENT:Use(pPlayer)
  pPlayer:AddMoney(-4000) -- this will take $4000 from the player when they use the entity omg wow so easy 💃 
end
```