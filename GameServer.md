## 3. GameServer

### 3.1 Client

To begin using the GameServer make sure the Client is connected to your Nitrado account.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI("your-api-key")
```

### 3.2 Getting all GameServers

There are two ways to get all game servers. From the default API which already fetches all or manually.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI("your-api-key")
all_game_servers = nitrado.game_servers() 
```

### 3.3 Getting game server by service id

You can also fetch a game server by providing the service id.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI("your-api-key")
game_server = nitrado.find_game_by_service_id(123456)
```

### 3.4 Cluster Id

Gets the cluster id.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api_key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.cluster_id()
```

> '=n12n123j123lj1232312313213'

### 3.5 Download Logs

Downloads the logs into the provided directory path.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.logs_download('path/to/your/folder')
```

### 3.6 Logs Shooter Game

Gets the logs of the shooter game. This includes all extra data if gameplay logging is on.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.logs_shooter_game()
```

```text
[2022.01.30-15.44.16:154][884]2022.01.30_15.44.16: API joined this ARK!
[2022.01.30-15.48.00:661][515]2022.01.30_15.48.00: API - Lvl 74 () was killed!
[2022.01.30-15.48.55:898][127]2022.01.30_15.48.55: API (API): hello
[2022.01.30-15.48.59:154][225]2022.01.30_15.48.59: API (API): how is everyone
[2022.01.30-15.49.03:639][360]2022.01.30_15.49.03: API (API): what am i doing here....
[2022.01.30-15.49.14:631][657]2022.01.30_15.49.14: API (API): i'm all by myself going crazy talking to no one!
[2022.01.30-15.49.20:997][849]2022.01.30_15.49.20: API (API): alright, bye
```

### 3.7 Logs Shooter Game Last

Gets the previously saved logs of the shooter game. This includes all extra data if gameplay logging is on.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.logs_shooter_game_last()
```

```text
[2022.01.30-15.44.16:154][884]2022.01.30_15.44.16: API joined this ARK!
[2022.01.30-15.48.00:661][515]2022.01.30_15.48.00: API - Lvl 74 () was killed!
[2022.01.30-15.48.55:898][127]2022.01.30_15.48.55: API (API): hello
[2022.01.30-15.48.59:154][225]2022.01.30_15.48.59: API (API): Welcome to skynet!
[2022.01.30-15.49.03:639][360]2022.01.30_15.49.03: API (API): what am i doing here....
[2022.01.30-15.49.20:997][849]2022.01.30_15.49.20: API (API): asta la vista, bye
```

### 3.9 Logs Restart

Gets the logs from a restart.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.logs_restart()
```

```text
2022-01-26 05:41:56 Server stop requested (Webinterface)
2022-01-26 05:49:38 Server restart requested (Webinterface)
Wed, 26 Jan 2022 00:49:46 -0500 Server restart requested (WINDOWS)
2022-01-26 05:50:46 Server stop requested (Webinterface)
```

### 3.10 Stop Server

Stops the server.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.stop()
```

### 3.11 Start Server

Starts the server.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.start()
```

### 3.12 Restart Server

Restarts the server.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.restart()
```

### 3.13 Donation Settings

Gets the settings for donations.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.boost_settings()
```

```json
{
    "code": null,
    "enabled": false,
    "message": "",
    "welcome_message": ""
}
```

### 3.14 Update Donation Settings

Updates the settings for donations.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
settings = {
    'enable': True,
    'welcome_message': "Donating helps me maintain these services for you.",
    'message': "Thank you for keeping this alive!"
}
game_server.boost_settings_update(**settings)
```

```json
{
    "code": null,
    "enabled": false,
    "message": "",
    "welcome_message": ""
}
```

### 3.15 List All Players

Gets a list of all users who have been in the server.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.players()
```

```json
[
  {
    "actions": [
      "delete"
    ],
    "id": "djflasjfdkljal2131241232",
    "id_type": "internal",
    "last_online": "2022-01-27T05:31:56",
    "name": "USER_1",
    "online": false
  },
  {
    "actions": [
      "delete"
    ],
    "id": "1fdsadfcb0981fasdfasdfasfdadfaseca",
    "id_type": "internal",
    "last_online": "2022-01-30T16:54:07",
    "name": "USER_2",
    "online": false
  },
  ...
]
```

### 3.16 Setting Sets

Gets the game's settings in different sets. The example is a very small snippet.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.settings_sets()
```

```json
[
  {
    "append": {
      "gameini": ""
    },
    "config": {
      "3rd-person": "false",
      "AdminLogging": "true",
      "AllowCaveBuildingPvE": "false",
      "AllowCaveBuildingPvP": "true",
      "start-with-backup": "",
      "voice-chat": "false"
    },
    "features": {
      "engine-settings": "false"
    },
    "gameini": {
      "AutoPvEStartTimeSeconds": "AutoPvEStartTimeSeconds=0",
      "AutoPvEStopTimeSeconds": "AutoPvEStopTimeSeconds=0",
      "BabyCuddleGracePeriodMultiplier": "BabyCuddleGracePeriodMultiplier=1.0",
      "BabyCuddleIntervalMultiplier": "BabyCuddleIntervalMultiplier=1.0",
      "bShowCreativeMode": "bShowCreativeMode=false",
      "bUseCorpseLocator": "bUseCorpseLocator=false",
      "bUseSingleplayerSettings": "bUseSingleplayerSettings=false"
    },
    "general": {
      "ActiveEvent": "currentofficial",
      "CrossPlay": "true",
      "NewYearEvent": "true",
      "structurememopts": "true",
      "useitemdupecheck": "true",
      "vac": "true",
      "vday": "false"
    }
  }
]

```

### 3.17 Reset Settings

Deletes the settings sets to the default.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
game_server.update_settings()
```

### 3.18 Update Settings

Updates the settings sets.

```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
game_server = nitrado.find_game_by_service_id(123456)
setting = {
    'category': 'gameini', 
    'key': 'AutoPvEStartTimeSeconds',
    'value': 'AutoPvEStartTimeSeconds=0'
}
game_server.update_settings(**setting)
```