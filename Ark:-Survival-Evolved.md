
## Ark Survival

### Get Servers
```python
from nitrado.games import ArkSurvival

arks = ArkSurvival.all()
print(arks)

[
   <ArkSurvival(service_id=11111111, server_name='[US] SERVER 1', player_current=0, status='started', ...)>,
   <ArkSurvival(service_id=22222222, server_name='[UK] SERVER 2', player_current=0, status='started', ...)>, 
]
```

### Find Server By ID

```python
from nitrado.games import ArkSurvival

ark = ArkSurvival.find_by_id(123456)  # the id is formally called a service id
print(ark)

<ArkSurvival(service_id=123456, server_name='[US] SERVER 1', player_current=0, status='started', ...)>,
```

### Start, Restart, Stop A Server

```python
from nitrado.games import ArkSurvival

ark = ArkSurvival.find_by_id(123456)

ark.start()    # starts the server
ark.restart()  # restarts the server
ark.stop()     # stops the server
```

### Server Players
```python
from nitrado.games import ArkSurvival

ark = ArkSurvival.find_by_id(123456)
print(ark.players())   # Lists all player information

[
   <Players(name='PlayerGamerTag_1', online=True)>, 
   <Players(name='PlayerGamerTag_2', online=True)>, 
   <Players(name='PlayerGamerTag_3', online=False)>
]

```


### Cluster ID
```python
from nitrado.games import ArkSurvival

ark = ArkSurvival.find_by_id(123456)
ark.cluster_id()

"abcdefghijklmnop123456789"
```


### Logs
```python
from nitrado.games import ArkSurvival

ark = ArkSurvival.find_by_id(123456)

logs = ark.log_shooter_game()             # string of the logs
last_logs = ark.log_shooter_game_last()   # string of the previous logs
system_logs = ark.log_restart()           # string of the system logs
```

### Unofficial Server List
```python
from nitrado.games import ArkSurvival

unofficial = ArkSurvival.unofficial_server_list()
print(unofficial)

[
   {'IP': '1.212.134.8', 'MaxPlayers': 70, 'MapName': 'LostIsland', 'NumPlayers': 1, 'Name': '[US] Server_1', ...}, 
   {'IP': '2.214.205.45', 'MaxPlayers': 70, 'MapName': 'Fjordur', 'NumPlayers': 3, 'Name': '[Uk] Server 2', ...}, 
]
```

### Official Server List
```python
from nitrado.games import ArkSurvival

official = ArkSurvival.official_server_list()
print(official)

[
   {'IP': '1.214.134.8', 'MaxPlayers': 70, 'MapName': 'LostIsland', 'NumPlayers': 1, 'Name': '[US] Server 1', ...}, 
   {'IP': '2.214.205.45', 'MaxPlayers': 70, 'MapName': 'Fjordur', 'NumPlayers': 3, 'Name': '[UK] Server 2', ...}, 
   {'IP': '3.251.238.210', 'MaxPlayers': 70, 'MapName': 'Gen2', 'NumPlayers': 4, 'Name': '[EU] Server 3', ...}
]

```

#### Banned List
```python
from nitrado.games import ArkSurvival

banned = ArkSurvival.banned_list()   # list of banned players by xuid 
print(banned)

[
   '2535459557465893', 
   '2535433809320924', 
   '2535440029615974'
]
```