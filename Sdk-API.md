## Sdk API

#### Async/Multithreading
> Execute code async after X milliseconds. Note that async calls won't block the current frame of execution
```lua
--@callback(function): function to execute after @milliseconds milliseconds
--@milliseconds(number)(optional default: 0): the number of milliseconds corresponding to the time before the callback is executed
--@uniqueId(string)(optional default: nil): define an unique id for the callback. If defined, it ensures your callback won't be called twice
--@replace(boolean)(optional default false): if @uniqueId is defined, set @replace to true if you want to replace the existing delayed callback with the given id
--@return: callback id
function sdk:async(callback, milliseconds?, uniqueId?, replace?)

--Example
local action = function()
    sdk:moveTo(300)
    sdk:println("Moved to cell 300 after 1 second")
end

local delayedTask = sdk:async(action, 1000)
--cancel the task, the player won't move in 1000 ms
sdk:cancel(delayedTask)

sdk:async(action, 1000, "moveTo300")
--replace existing delayed callback, the action will be called only one time
sdk:async(action, 1000, "moveTo300", true)
--here the call will be ignored because the @replace argument is set to false and "moveTo300" is already pending
sdk:async(action, 1000, "moveTo300", false)

--non-blocking call
sdk:async(
    function()
        sdk:println("called in next frame, not blocking the current frame")
    end
)
```

#### HTTP Get/Post
> POST request to a given URL. Body is directly converted to json
```lua
--@url(string): url to request
--@body(map): map of key,values to encode to json
--@headers(map)(optional default: nil): map of key,values corresponds to the additionnal HTTP headers
--@parseJsonResponse(boolean)(optional: default true): indicate to parse the response as json
function sdk:postRequest(url, body, headers, parseJsonResponse)
function sdk:getRequest(url, headers, parseJsonResponse)

--Example
local body = {
  data = true
  test = "ok"
}

local additionnalheaders = {
   ["secret-api-key"] = "test"
}

local response = sdk:postRequest("http://api.com", body, additionalheaders)
if response ~= nil then
  sdk:println(response.anything)
end
```


#### Println/Error
> Print a message on the ankabot bot console
```lua
--@msg: message to print on the console
function sdk:println(msg)
--@msg: message to print on the console as error
function sdk:error(msg)
```

#### RegisterMonstersToAttack
> Define monsters to attack automatically when found on any map

```lua
--@mobs({array}): define a list of monsters to attack. Can contains monster ids and/or monster names
function sdk:registerMonstersToAttack(mobs)
--@mobs({array}): list of mobs to unregister
function sdk:unregisterMonstersToAttack(mobs)

--Example
--Array can contains monster ids and monster names
local monsters = {"Forgeron Sombre", 514 --[[ id of Maitre Pandawushu ]]--, "Mineur sombre"}
sdk:registerMonstersToAttack(monsters)
sdk:unregisterMonstersToAttack({"Forgeron Sombre"})
```

#### RegisterAllMonstersToAttack
> Define all monsters to attack automatically on any map. Useful in dungeon

```lua
function sdk:registerAllMonstersToAttack()
function sdk:unregisterAllMonstersToAttack()
```

#### MoveTo
> Move to a given position on the map using sdk pathfinder
```lua
--@cellid(number): cell to move to on the current map
--@distance(number)(optional default: 0): distance from the cell to move to. Set to 0 for moving exactly on the given @cellId
--@groupid(negative_number)(optional default nil): groupId of the monsters you wish to fight. Leave this empty if you don't want to force the fight
function sdk:moveTo(cellId, distance, groupId)
```
#### RegisterHandler
> Subscribe to a packet and perform actions when fired

```lua
--@packetHeader(string): packet you wish to subscribe
--@callback(function): function(msg) callback to fire when the packet is received from the server
--@waitScriptRunning(boolean)(optional default false): false if you want the handler to work if your script is paused 
local handler = function sdk:registerHandler(packetHeader, callback, waitScriptRunning?)

--Disable the handler until you enable it again
handler:disable()
--Enable back the handler
handler:enable()

--Example catch player id
local playerLoginHandler = sdk:registerHandler("ASK",
        function(msg)
            local playerId, playerName = msg:match("[^|]+|([^|]+)|([^|]+)")
            sdk:println("Loaded character "..playerName.." - ID: "..playerId)
        end, false
)

--Disable handler
playerLoginHandler:disable()
```

#### Random
> Generate an unique random value between a minimum and maximum number
```lua
--@min(number): minimum number
--@max(number): maximum number
--@return: a random number between @min and @max
function sdk:random(min, max)
```

#### MonsterNameById
> Get the name of a monster by its id (only french names are supported atm)
```lua
--@id: identifier of the monster
--@return the name of the monster associated to this id
function sdk:monsterNameById(id)
```

#### MonsterIdByName
> Get the id of a monster by its name (can be a part of the name and no matter the case, it will find it)
```lua
--@name name of the monster
--@return the id of the monster associated to the given name, or nil if not found
function sdk:monsterIdByName(name)

--Example
local forgeronSombreId = sdk:monsterIdByName("fOrGeRon")
sdk:println(tostring(forgeronSombreId)) --prints 119
```