## Installation Guide

- Download the launcher from discord (you must be member for accessing the private channel)
- Open the launcher.lua with your favourite IDE (Intellij + EmmyLua recommended)
- You should see something like this
![image](https://github.com/andrew-ars-dofus/ars/assets/136450948/99148e83-9790-4a1b-8124-adffc839c217)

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
- Open a new controller account on Ankabot and load the SDK_Loader.lua
- Run the script by clicking the green arrow
- Run the scripts on each loaded bots (the controller can't start the scripts automatically because it's bugued on Ankabot-Retro)
- /!\ Never stop the controller or the bots will stop working
Enjoy!