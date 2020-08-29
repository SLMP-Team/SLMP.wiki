### Отправка сообщения игроку
```lua
sendClientMessage(playerid, message, color)
```
playerid (id игрока), message(текст сообщения), color(цвет сообщения)

### Отправка сообщения всему серверу
```lua
sendClientMessageToAll(message, color)
```
message (текст сообщения), color (цвет сообщения)

### Получение ника игрока
```lua
string nickname = getPlayerName(playerid)
```
playerid (id игрока)

### Создание транспорта на сервере
```lua
int vehicleId = createVehicle(model, posX, posY, posZ, color1, color2)
```
model (модель машины), pos (позиция), color (цвета)

### Уничтожение транспорта с сервера
```lua
destroyVehicle(vehicleid)
```
vehicleId (id машины)

### Получение позиции персонажа
```lua
float x, float y, float z = getPlayerPos(playerid)
```
playerid (id игрока)

### Установить игроку позицию
```lua
setPlayerPos(playerid, posX, posY, posZ)
```
playerid (id игрока), pos (позиция)

### Установить внешность игрока
```lua
setPlayerSkin(playerid, skinid)
```
playerid (id игрока), skinid (id скина)

### Получить внешность игрока
```lua
int skinid = getPlayerSkin(playerid)
```
playerid (id игрока), skinid (id скина)

### Исключить игрока с сервера
```lua
kickPlayer(playerid)
```
playerid (id игрока)

### Проверка подключен ли игрок
```lua
bool result = isPlayerConnected(playerid)
```
result (true/false)