## OnGameModeInit
**Description:**<br>
This callback is triggered when the gamemode starts.<br>
**Parameters:**<br>
This callback has no parameters.<br>
**Return Values:**<br>
This callback has no return values.<br>
**Example Usage:**
```lua
function onGamemodeInit()
  print("Hello from your gamemode!")
end
```
## OnPlayerConnect
**Description:**<br>
This callback is called when a player connects to the server.<br>
**Parameters:**<br>
`playerid` The ID of the player that connected.<br>
**Return Values:**<br>
This callback has no return values.<br>
**Example Usage:**
```lua
function onPlayerConnect(playerid)
  Players:sendMessageAll(Players:getName(playerid) .. '{FFFFFF} joined the game', Players:getColor(playerid))
  Players:showDialog(playerid, 1, 0, 'Welcome to Server!', 'Wish you will like it!', 'OK', '')
end
```
## OnPlayerDisconnect
**Description:**<br>
This callback is called when a player disconnects from the server.<br>
**Parameters:**<br>
`playerid` The ID of the player that disconnected.<br>
`reason` The reason for the disconnection.<br>
**Return Values:**<br>
This callback has no return values.<br>
**Example Usage:**
```lua
function onPlayerDisconnect(playerid, reason)
  if reason == 1 then
    Players:sendMessageAll(Players:getName(playerid) .. '{FFFFFF} left the game due to connection lost!', Players:getColor(playerid))
  end
end
```
## OnPlayerChat
**Description:**<br>
Called when a player sends a chat message.<br>
**Parameters:**<br>
`playerid` The ID of the player who sent message.<br>
`text` The player's message text.<br>
**Return Values:**<br>
Returning `false` prevents sending "chat-like" messages.<br>
Returning `true` sends "chat-like" messages to all players.<br>
**Example Usage:**
```lua
function onPlayerChat(playerid, text)
  Players:sendMessageAll(text, 0xFFFFFFFF)
  return false
end
```

## OnPlayerChatCommand
**Description:**<br>
Called when a player sends a chat command.<br>
**Parameters:**<br>
`playerid` The ID of the player who sent message.<br>
`command` The player's message text.<br>
**Example Usage:**
```lua
function onPlayerChatCommand(playerid, command)
  if command:find('help') then
    Players:sendMessage(playerid, 'Hello world!', 0xFFFFFFFF)
    return true
  end
  return false -- set TRUE to prevent "no command" message
end
```