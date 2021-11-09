## Steps to use with [qb-policejob](https://github.com/qbcore-framework/qb-policejob)
1. Remove `{label = _U('spikestrips'), model = 'p_ld_stinger_s'},` from the [client/main.lua](https://github.com/ZAD4YTV/esx_policejob/blob/main/client/main.lua) file
2. Remove the following code from the [server/main.lua](https://github.com/qbcore-framework/qb-policejob/blob/main/server/main.lua#L113) file
```lua
QBCore.Commands.Add("spikestrip", "Place Spike Strip (Police Only)", {}, false, function(source, args)
    local Player = QBCore.Functions.GetPlayer(source)
    if Player ~= nil then
        if (Player.PlayerData.job.name == "police" and Player.PlayerData.job.onduty) then
            TriggerClientEvent('police:client:SpawnSpikeStrip', source)
        end
    end
end)
```