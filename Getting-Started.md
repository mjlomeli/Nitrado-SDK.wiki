
# Interface

## 1. NitradoAPI

### 1.1 Unofficial Server List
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

### 1.2 Official Server List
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