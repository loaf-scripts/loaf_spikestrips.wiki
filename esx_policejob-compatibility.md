## Steps to use with [esx_policejob](https://github.com/ZAD4YTV/esx_policejob)
1. Remove `{label = _U('spikestrips'), model = 'p_ld_stinger_s'},` from the [client/main.lua](https://github.com/ZAD4YTV/esx_policejob/blob/main/client/main.lua) file
2. Remove the following code from the [client/main.lua](https://github.com/ZAD4YTV/esx_policejob/blob/main/client/main.lua) file, it is located in the [`esx_policejob:hasEnteredEntityZone` event](https://github.com/ZAD4YTV/esx_policejob/blob/main/client/main.lua#L1445)
```lua
if GetEntityModel(entity) == GetHashKey('p_ld_stinger_s') then
	local playerPed = PlayerPedId()
	local coords    = GetEntityCoords(playerPed)

	if IsPedInAnyVehicle(playerPed, false) then
		local vehicle = GetVehiclePedIsIn(playerPed)

		for i=0, 7, 1 do
			SetVehicleTyreBurst(vehicle, i, true, 1000)
		end
	end
end
```
3. Remove `'p_ld_stinger_s',` from the `trackedEntities` table located in the [client/main.lua](https://github.com/ZAD4YTV/esx_policejob/blob/main/client/main.lua) file at [line 1824](https://github.com/ZAD4YTV/esx_policejob/blob/main/client/main.lua#L1824)

