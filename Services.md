## 2. Services
### 2.1 Client
To begin using the Services make sure the Client is connected to your Nitrado account.
This should be declared once and before any of the examples below is implemented. 

```python
from nitrado import NitradoAPI
nitrado = NitradoAPI('your-api-key')
```

### 2.1 Getting all Services
Gets a list of all your Nitrado services.
```python
from nitrado import NitradoAPI

nitrado = NitradoAPI("your-api-key")
nitrado.services()
```

### 2.4 Getting service by service id
You can also fetch a service by providing the service id.
```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
nitrado.find_service_by_id(123456)
```

### 2.5 Convert service to GameServer
A service can be converted to a GameServer.
```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
service = nitrado.find_service_by_id(123456)
game_server = nitrado.find_game_by_service_id(service_id)
```


### 2.6 Logs
Gets the logs of the service. This includes server changes (e.g. restarts/reboots).
```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
service = nitrado.find_service_by_id(123456)
service.logs()
```
```json
[
  {
    "admin": false,
    "category": "settings",
    "created_at": "2022-01-26T06:43:41",
    "message": "The setting 'restart-countdown-seconds' was changed from '6' to '0'.",
    "severity": "info",
    "user": "NitradoAPIUser"
  },
  {
    "admin": false,
    "category": "settings",
    "created_at": "2022-01-26T06:43:41",
    "message": "The setting 'map' was changed from 'preinstalled,1,TheIsland' to 'preinstalled,5,Ragnarok'.",
    "severity": "info",
    "user": "NitradoAPIUser"
  },
   ...
]
```

### 2.7 Notifications
Gets a list of all the notifications
```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
service = nitrado.find_service_by_id(123456)
service.notifications()
```

### 2.8 List Tasks
Gets a list of all the automated tasks (e.g. daily server restarts).
```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
service =nitrado.find_service_by_id(123456)
service.tasks()
```
```json
[
  {
    "action_data": "Server restarting",
    "action_method": "game_server_restart",
    "day": "*",
    "hour": "5",
    "id": 11111,
    "last_run": 0,
    "minute": "6",
    "month": "*",
    "next_run": "2022-01-31T05:06:00",
    "status": "active",
    "timezone": "Europe/Berlin",
    "weekday": "*"
  }
]
```

### 2.9 Create Tasks
Creates an automated tasks (e.g. daily server restarts). The following are the actions methods
available:
 - game_server_restart
 - game_server_start
 - game_server_stop
```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
service = nitrado.find_service_by_id(123456)
task = {
    'minute': '6',
    'hour': '5',
    'day': '*',
    'month': '*',
    'weekday': '*',
    'action_method': 'game_server_restart',
    'action_data': 'Server restarting'
}
service.create_task(**task) # => True if successful else False
```

### 2.10 Update Task
Updates an automated tasks having the task id (e.g. daily server restarts). The following are the actions methods
available:
- game_server_restart
- game_server_start
- game_server_stop
```python
from nitrado import Services
service = Services.find_by_id(111111)
task = {
    'task_id': 123,
    'minute': '6',
    'hour': '5',
    'day': '*',
    'month': '*',
    'weekday': '*',
    'action_method': 'game_server_restart',
    'action_data': 'Server restarting'
}
service.update_task(**task) # => True if successful else False
```

### 2.11 Delete Task
Deletes an automated task having the task id.
```python
from nitrado import NitradoAPI

nitrado = NitradoAPI('your-api-key')
service = nitrado.find_service_by_id(123456)
service.delete_task(21455) # => True if successful else False
```