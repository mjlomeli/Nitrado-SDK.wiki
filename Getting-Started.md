
# Interface

## 1. NitradoAPI
### 1.1 Connect To Client
To begin using the API the Client must first be connected to your Nitrado account.

```python
from nitrado_api import NitradoAPI

NitradoAPI.initialize_client("https://api.nitrado.net/", "your-api-key")
api = NitradoAPI()
```

**or**

```python
from nitrado_api import NitradoAPI

api = NitradoAPI("https://api.nitrado.net/", "your-api-key")
```

### Using the API
Once connected to the client, you should have access to any of the API calls in these examples.
These two examples show how to get the service and game server data.

### 1.2 Services
```python
from nitrado_api import NitradoAPI

api = NitradoAPI("https://api.nitrado.net/", "your-api-key")

services = api.services
print(services)
```
```python
[
    <Service(id=1011111, username='ni11111_1', details={'address': '111.111.111.111:9996', 'name': '[API] My-Server-1', 'game': 'ARK: Survival Evolved (Xbox One)', 'portlist_short': 'arkxb', 'folder_short': 'arkxb', 'slots': 70})>,
    <Service(id=1011112, username='ni11111_1', details={'address': '111.111.111.112:9996', 'name': '[API] My-Server-2', 'game': 'ARK: Survival Evolved (Xbox One)', 'portlist_short': 'arkxb', 'folder_short': 'arkxb', 'slots': 70})>,
    <Service(id=1011113, username='ni11111_1', details={'address': '111.111.111.113:9996', 'name': '[API] My-Server-3', 'game': 'ARK: Survival Evolved (Xbox One)', 'portlist_short': 'arkxb', 'folder_short': 'arkxb', 'slots': 70})>
]
``` 

### 1.3 GameServer
```python
from nitrado_api import NitradoAPI

api = NitradoAPI("https://api.nitrado.net/", "your-api-key")

gameserver = api.game_servers
print(gameserver)
```
```python
[
    <GameServer(service_id=11111111, status='started', query={'server_name': '[API] My-Server-1', 'connect_ip': '111.111.111.111:9996', 'map': 'LostIsland', 'version': '943.10', 'player_current': 0, 'player_max': 70, 'players': []})>,
    <GameServer(service_id=11111112, status='started', query={'server_name': '[API] My-Server-2', 'connect_ip': '111.111.111.112:9996', 'map': 'Ragnarok', 'version': '943.10', 'player_current': 0, 'player_max': 70, 'players': []})>,
    <GameServer(service_id=11111113, status='started', query={'server_name': '[API] My-Server-3', 'connect_ip': '111.111.111.113:9996', 'map': 'TheIsland', 'version': '943.10', 'player_current': 0, 'player_max': 70, 'players': []})>
]
```




### 1.4 Unofficial Server List
Gets a list of all the servers currently online on unofficial.
```python
unofficial = NitradoAPI.unofficial_server_list()
print(unofficial)
```
```json
[
   {
      "AllowDownloadChars": 1,
      "AllowDownloadItems": 1,
      "BuildId": 943,
      "ClusterId": "abcdefghijklmnop",
      "DayTime": "272",
      "GameMode": "TestGameMode_C",
      "IP": "111.111.111.111",
      "LastUpdated": 1643577372835,
      "LatencyPort": 10066,
      "MapName": "LostIsland",
      "MaxPlayers": 70,
      "MinorBuildId": 70,
      "Name": "[API] Nitrado API",
      "NumPlayers": 0,
      "Port": 10062,
      "Sandbox": "RETAIL",
      "SearchHandle": "0f8133e9-9cfd-4020-b215-0a82ddc0483a",
      "SearchTags": [
         "crossplayallowxbox",
         "crossplayallowuwp"
      ],
      "Service": "https://5-62-66-3.arkdedicated.com:121",
      "SessionIsPve": 0
   },
   ...
]
```

### 1.5 Official Server List
Gets a list of all the servers currently online on official.
```python
official = NitradoAPI.official_server_list()
print(official)
```
```json
[
   {
      "AllowDownloadChars": 1,
      "AllowDownloadItems": 1,
      "BuildId": 943,
      "ClusterId": "NewXboxPVP",
      "DayTime": "33050",
      "GameMode": "TestGameMode_C",
      "IP": "111.111.111.111",
      "LastUpdated": 1643577623344,
      "LatencyPort": 9999,
      "MapName": "TheCenter",
      "MaxPlayers": 70,
      "MinorBuildId": 10,
      "Name": "NA-PVP-XboxOfficial-TheCenter1",
      "NumPlayers": 50,
      "Port": 9995,
      "Sandbox": "RETAIL",
      "SearchHandle": "3bdff17a-611e-4667-8279-1ef2dfb3eaab",
      "SearchTags": [
         "crossplayallowxbox"
      ],
      "Service": "https://xboxnitradouswest89.arkdedicated.com:120",
      "SessionIsPve": 0
   },
   ...
]
```

### 1.6 Ark Banned List
Gets a list of all the Xbox Player id's banned from Ark.
```python
banned = NitradoAPI.banned_list()
print(banned)
```

```json
[
  '2814645366418000', 
  '2533274932298458', 
  '2533275016810541',
  '2533274897716187', 
  ...
]
```

### 1.7 Health Check
Checks the health of your connection with the API.
```python
api = NitradoAPI("https://api.nitrado.net/", "your-api-key")
print(api.health_check())
```
> 'All systems operate as expected.'


### 1.8 Maintenance Status
Gives you the status of your cloud, dns, domain, and pmacct.
```python
api = NitradoAPI("https://api.nitrado.net/", "your-api-key")
print(api.maintenance_status())
```


```json
{
  "maintenance": {
    "cloud_backend": false,
    "dns_backend": false,
    "domain_backend": false,
    "pmacct_backend": false
  }
}
```




### 1.9 API Version
Gets the API Version
```python
api = NitradoAPI("https://api.nitrado.net/", "your-api-key")
print(api.version())
```

> 'nitrapi-794'