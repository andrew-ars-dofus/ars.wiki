## Installation Guide

- Download the launcher from discord (you must be member for accessing the private channel)
- Open the launcher.lua with Notepad++
- Configure your SDK

```lua
--[[header]]--

function SDK_Main(sdk)
    -- Define the path of your ankabot script
    local forgeronDungeonScript = "C:/path/to/script.lua"

    -- Or paste it directly here if you prefer
    local rawScript = [[
        function move()
            sdk:println("yea, it works!")
        end
    ]]

    -- Configure your ARS license key and define all accounts + player you wish to login
    local SDK_Config = {
        SDK_License_Key = "you-license-key",
        SDK_Accounts_To_Load = {
            ["pharwell@outlook.com"] = {
                script = rawScript,
                playerName = "pharwell"
            },
            ["Haise@dictature.morroco"] = {
                script = forgeronDungeonScript,
                playerName = "haise"
            },
            --etc
        }
    }

    sdk:start(SDK_Config)
end
```
- Run the controller script by clicking the green arrow
- Run the scripts on each loaded bots (the controller can't start the scripts automatically because it's bugued on Ankabot-Retro)
- /!\ Never stop the controller or the bots will stop working
Enjoy!