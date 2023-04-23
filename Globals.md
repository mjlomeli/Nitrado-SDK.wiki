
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

<Global(success=True, data=None, message='nitrapi-1201-nndkm', status='success')>
```


