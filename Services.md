## 2. Services
### 2.1 Client
To begin using the Services make sure the Client is connected to your Nitrado account.
This should be declared once and before any of the examples below is implemented. 

```python
from nitrado_api import NitradoAPI
NitradoAPI.initialize_client("https://api.nitrado.net/", "your-api-key")
```

### Using Services
Once connected to the client, you should have access to any of the API calls in these examples.
These two examples show how to get the service and game server data.

### 2.2 Service Attributes
Each service has the following public attributes with example data.
```
id = 10431117
location_id = 7
status = 'active'
status_code = None
websocket_token = '111111111111111111111111111'
user_id = 1299121
username = 'ni111111_1'
comment = None
auto_extension = False
auto_extension_duration = 720
auto_extension_external = False
type = 'gameserver'
type_human = 'Publicserver 70 Slots'
details = {'address': '111.111.111.111:9996', 'name': '[API] Server-Name', 'game': 'ARK: Survival Evolved (Xbox One)', 'portlist_short': 'arkxb', 'folder_short': 'arkxb', 'slots': 70}
start_date = '2022-01-26T06:29:19'
suspend_date = '2022-02-25T06:44:19'
delete_date = '2022-03-04T06:44:19'
suspending_in = 2191250
deleting_in = 2796050
```
```python
from services import Services
service = Services.find_service(111111)
print(service.status) # => 'active'
print(service.id) # => '10431117'
```


### 2.3 Getting all Services
There are two ways to get all services. From the default API which already fetches all or manually.
```python
from nitrado_api import NitradoAPI
api = NitradoAPI("https://api.nitrado.net/", "your-api-key")
all_services = api.services # From the default api

from services import Services
all_services = Services.all() # manually fetching all services
```

### 2.4 Getting service by service id
You can also fetch a service by providing the service id.
```python
from services import Services
service = Services.find_service(111111) # manually fetching a service
```

### 2.5 Convert service to GameServer
A service can be converted to a GameServer.
```python
from services import Services
service = Services.find_service(111111)
game_server = service.game_server()
```


### 2.6 Logs
Gets the logs of the service. This includes server changes (e.g. restarts/reboots).
```python
from services import Services
service = Services.find_service(111111)
print(service.logs())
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
from services import Services
service = Services.find_service(111111)
print(service.notifications())
```

### 2.8 List Tasks
Gets a list of all the automated tasks (e.g. daily server restarts).
```python
from services import Services
service = Services.find_service(111111)
print(service.tasks())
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
from services import Services
service = Services.find_service(111111)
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
from services import Services
service = Services.find_service(111111)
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
Deletes an automated tasks having the task id.
```python
from services import Services
service = Services.find_service(111111)
service.delete_task(123) # => True if successful else False
```