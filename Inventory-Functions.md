# WIKI - Inventory 
* GAMEMODE.Inv:PlayerHasItem(player, item, amount)
* GAMEMODE.Inv:GetPlayerItemAmount(player, item) 
* GAMEMODE.Inv:GivePlayerItem(player, item, amount) 
* GAMEMODE.Inv:TakePlayerItem(player, item, amount)
* GAMEMODE.Inv:MakeItemDrop(player_owner, item, amount, bool_no_owner)
* GAMEMODE.Inv:PlayerDropItem(player, item, int amount, bool_no_owner)
* GAMEMODE.Inv:MakeItemBox(owner, vec_pos, angles, tbl_items) 

### Example Code
 ```lua
local items = {
    ["AK-47"] = 15,
    ["Lockpick"] = 10,
}
GAMEMODE.Inv:MakeItemBox(pPlayer, pPlayer:GetPos() +Vector(0, 0, 2), Angle(0, 0, 0), items)
```