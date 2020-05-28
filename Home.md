# Money
AddMoney(int amount) 
TakeMoney(int amount)
# Inventory (GAMEMODE.Inv)
* PlayerHasItem(player, item, amount)
* GetPlayerItemAmount(player, item) 
* GivePlayerItem(player, item, amount) 
* TakePlayerItem(player, item, amount)
* MakeItemDrop(player_owner, item, amount, bool_no_owner)
* PlayerDropItem(player, item, int amount, bool_no_owner)
* MakeItemBox(owner, vec_pos, angles, tbl_items) 
## EXAMPLE CODE
 
# MakeItemBox
 ```lua
local items = {
    ["AK-47"] = 15,
    ["Lockpick"] = 10,
}
GAMEMODE.Inv:MakeItemBox(pPlayer, pPlayer:GetPos() +Vector(0, 0, 2), Angle(0, 0, 0), items)
```
# Add & Take Money
```lua
local pPlayer = LocalPlayer()
pPlayer:TakeMoney(5000) 
pPlayer:AddMoney(5000)
```
 
