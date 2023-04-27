
## Maintenance Check

```python
from nitrado import Global

maintenance = Global.maintenance_status()
print(maintenance)

<Maintenance(cloud_backend=False, domain_backend=False, pmacct_backend=False, dns_backend=False)>
```
<br />


## Health Check

```python
from nitrado import Global

health = Global.health_check()
print(health)

<Global(success=True, data=None, message='All systems operate as expected.', status='success')>
```


## Version

```python
from nitrado import Global

version = Global.version()
print(version)

'nitrapi-1201-nndkm'
```


## Full Game List
```python
from nitrado import Global

games = Global.full_game_list()
print(games)

[
   <Game(name='ARK: Survival Evolved (Xbox One)', locations=[DE,US,GB,...])>,
   <Game(name='Arma 2: Operation Arrowhead', locations=[DE,US,GB,...])>,
   <Game(name='Jedi Knight: Jedi Academy', locations=[DE,US,GB,...])>,
   <Game(name='Last Oasis', locations=[DE,US,GB,...])>,
   ...
]

```



## Token Info
```python
from nitrado import Global, initialize

initialize('your-api-key')

info = Global.token_info()
print(info)

<Token(username='API_USERNAME', valid=True, expires_at=2147483646)>
```