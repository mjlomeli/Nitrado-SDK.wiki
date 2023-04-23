## Particular Games
I'd like to welcome anyone who wants to continue developing this section for additional games.


## Ark Survival

### Get all Ark Survival servers
```python
from nitrado.games import ArkSurvival

arks = ArkSurvival.all()
print(arks)

[
   <ArkSurvival(service_id=11111111, server_name='[US] SERVER 1', player_current=0, status='started', ...)>,
   <ArkSurvival(service_id=22222222, server_name='[UK] SERVER 2', player_current=0, status='started', ...)>, 
]
```

### Find an Ark Survival server by id

```python
from nitrado.games import ArkSurvival

ark = ArkSurvival.find_by_id(123456)
print(ark)

<ArkSurvival(service_id=11111111, server_name='[US] SERVER 1', player_current=0, status='started', ...)>,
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

[
   <Players(name='PlayerGamerTag_1', online=True)>, 
   <Players(name='PlayerGamerTag_2', online=True)>, 
   <Players(name='PlayerGamerTag_3', online=False)>
]

```


### Ark Cluster ID
```python
from nitrado.games import ArkSurvival

ark = ArkSurvival.find_by_id(123456)
ark.cluster_id()

"abcdefghijklmnop123456789"
```