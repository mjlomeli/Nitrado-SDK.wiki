## Particular Games
I'd like to welcome anyone who wants to continue developing this section for additional games.


## Ark Survival

### Get all Ark Survival servers
```python
from nitrado.games import ArkSurvival

arks = ArkSurvival.all()
print(arks)

[
    <GameServer(service_id=11111111, status='started', query={'server_name': '[API] My-Server-1', 'connect_ip': '111.111.111.111:9996', 'map': 'LostIsland', 'version': '943.10', 'player_current': 0, 'player_max': 70, 'players': []})>,
    <GameServer(service_id=11111112, status='started', query={'server_name': '[API] My-Server-2', 'connect_ip': '111.111.111.112:9996', 'map': 'Ragnarok', 'version': '943.10', 'player_current': 0, 'player_max': 70, 'players': []})>,
    <GameServer(service_id=11111113, status='started', query={'server_name': '[API] My-Server-3', 'connect_ip': '111.111.111.113:9996', 'map': 'TheIsland', 'version': '943.10', 'player_current': 0, 'player_max': 70, 'players': []})>
]
```

### Find an Ark Survival server by id

```python
from nitrado.games import ArkSurvival

ark = ArkSurvival.find_by_id(123456)
print(ark)

<GameServer(service_id=11111111, status='started', query={'server_name': '[API] My-Server-1', 'connect_ip': '111.111.111.111:9996', 'map': 'LostIsland', 'version': '943.10', 'player_current': 0, 'player_max': 70, 'players': []})>
```

### Ark Server (start, restart, stop)

```python
from nitrado.games import ArkSurvival

ark = ArkSurvival.find_by_id(123456)

ark.start()    # starts the server
ark.restart()  # restarts the server
ark.stop()     # stops the server
```

### Ark Server Players
```python
from nitrado.games import ArkSurvival

ark = ArkSurvival.find_by_id(123456)

print(ark.players())   # Lists all player information
```