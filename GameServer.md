## 3. GameServer

### 3.1 Client

To begin using the GameServer make sure the Client is connected to your Nitrado account. This should be declared once
and before any of the examples below is implemented.

```python
from nitrado_api import NitradoAPI
NitradoAPI.initialize_client("https://api.nitrado.net/", "your-api-key")
```

### Using GameServer

Once connected to the client, you should have access to any of the API calls in these examples.

### 3.2 GameServer Attributes

Each game server has the following public attributes with example data.

```
status = 'started'
last_status_change = 1643553581
must_be_started = True
websocket_token = 'kfjaslkdjklasjlfkjsdalkjflksdajlfkjaljflasjl'
hostsystems = {'linux': {'hostname': 'usmi004.nitrado.net', 'servername': 'usmi004', 'status': 'online'}, 'windows': {'hostname': 'usmi153.nitrado.net', 'servername': 'usmi153', 'status': 'online'}}
username = 'ni11111_1'
user_id = 1111111
service_id = 1111123
location_id = 7
minecraft_mode = False
ip = '111.111.111.111'
ipv6 = None
port = 9996
query_port = 9996
rcon_port = 15311
label = 'ni'
type = 'Gameserver'
memory = 'Standard'
memory_mb = 1024
game = 'arkxb'
game_human = ARK: Survival Evolved (Xbox One)
game_specific = {'path': '/games/ni11111_1/noftp/arkxb/', 'update_status': 'up_to_date', 'last_update': '2022-01-30T05:22:02', 'path_available': True, 'features': {'has_backups': True, 'has_world_backups': False, 'has_rcon': False, 'has_application_server': False, 'has_container_websocket': False, 'has_file_browser': False, 'has_ftp': False, 'has_expert_mode': False, 'has_packages': False, 'has_plugin_system': False, 'has_restart_message_support': True, 'has_database': False, 'has_playermanagement_feature': True}, 'log_files': ['arkxb/ShooterGame/Saved/Logs/ShooterGame.log', 'arkxb/ShooterGame/Saved/Logs/ShooterGame_Last.log'], 'config_files': []}
modpacks = {}
slots = 70
location = 'US'
credentials = {'ftp': None, 'mysql': None}
settings = {'config': {'server-name': '[API] API-Testing', 'admin-password': 'arkadminpass', 'server-password': '', 'player-on-map': 'false', 'disable-pvp': 'false', 'hardcore': 'false', 'crosshair': 'true', 'no-hud': 'false', 'voice-chat': 'false', 'near-chat-only': 'false', '3rd-person': 'false', 'leave-messages': 'false', 'join-messages': 'true', 'message-of-the-day': 'This ARK is hosted by nitrado.net', 'difficulty-offset': '0.5', 'motd-duration': '20', 'disable-structure-decay-pve': 'false', 'allow-flyer-carry-pve': 'false', 'max-structures-in-range': '1300', 'enable-pvp-gamma': 'true', 'no-tribute-downloads': 'False', 'DayCycleSpeedScale': '1', 'NightTimeSpeedScale': '1', 'DayTimeSpeedScale': '1', 'DinoDamageMultiplier': '1.0', 'PlayerDamageMultiplier': '1.0', 'StructureDamageMultiplier': '1.0', 'PlayerResistanceMultiplier': '1.0', 'DinoResistanceMultiplier': '1.0', 'StructureResistanceMultiplier': '1.0', 'XPMultiplier': '1.0', 'TamingSpeedMultiplier': '1.0', 'HarvestAmountMultiplier': '1.0', 'HarvestHealthMultiplier': '1.0', 'PlayerCharacterWaterDrainMultiplier': '1.0', 'PlayerCharacterFoodDrainMultiplier': '1.0', 'DinoCharacterFoodDrainMultiplier': '1.0', 'PlayerCharacterStaminaDrainMultiplier': '1.0', 'DinoCharacterStaminaDrainMultiplier': '1.0', 'PlayerCharacterHealthRecoveryMultiplier': '1.0', 'DinoCharacterHealthRecoveryMultiplier': '1.0', 'DinoCountMultiplier': '1.0', 'PvEStructureDecayPeriodMultiplier': '1.0', 'ResourcesRespawnPeriodMultiplier': '1.0', 'ClampResourceHarvestDamage': 'true', 'map': 'preinstalled,12,LostIsland', 'restart-countdown-seconds': '200', 'active-mods': '', 'start-with-backup': '', 'players-join-no-check-list': '', 'ban-list': '', 'prevent-download-survivors': 'false', 'prevent-download-items': 'false', 'prevent-download-dinos': 'false', 'admin-list': '', 'default-map': 'true', 'map-mod-id': '', 'active-total-conversion': '', 'DisableDeathSpectator': 'false', 'OnlyAdminRejoinAsSpectator': 'false', 'BattleNumOfTribesToStartGame': '15', 'TimeToCollapseROD': '9000', 'BattleAutoStartGameInterval': '60.000000', 'BattleAutoRestartGameInterval': '45.000000', 'BattleSuddenDeathInterval': '300.000000', 'StructureDestructionTag': 'false', 'ForceRespawnDinos': 'false', 'BanListURL': '', 'AutoSavePeriodMinutes': '15.000000', 'activateAdminLogs': 'true', 'gameLogBuffer': '600', 'map-expert': '', 'DisableDinoDecayPvE': 'false', 'PvEDinoDecayPeriodMultiplier': '1.0', 'DisablePvEGamma': 'false', 'exlusivejoin': 'false', 'PlayersExclusiveJoinList': '', 'ForceAllStructureLocking': 'false', 'AutoDestroyOldStructuresMultiplier': '1.0', 'bJoinNotifications': 'false', 'bShowStatusNotificationMessages': 'true', 'PerPlatformMaxStructuresMultiplier': '1.0', 'SpectatorPassword': 'rRwErhtatfgDAPvsyBXhF1', 'AllowCaveBuildingPvE': 'false', 'nofishloot': 'false', 'DisableDinoRiding': 'false', 'DisableDinoTaming': 'false', 'MaxPersonalTamedDinos': '500', 'OnlyDecayUnsnappedCoreStructures': 'true', 'TributeItemExpirationSeconds': '86400', 'TributeDinoExpirationSeconds': '86400', 'TributeCharacterExpirationSeconds': '86400', 'current-admin-password': 'gsgframework', 'activateAdminTribeLogs': 'true', 'TribeNameChangeCooldown': '0', 'AllowHideDamageSourceFromLogs': 'true', 'RandomSupplyCratePoints': 'false', 'DisableWeatherFog': 'true', 'AdminLogging': 'true', 'bForceCanRideFliers': 'true', 'AllowTekSuitPowersInGenesis': 'true', 'EnableCryoSicknessPVE': 'True', 'CryopodNerfDuration': '1', 'CryopodNerfDamageMult': '1', 'ItemStackSizeMultiplier': '1.0', 'AllowCaveBuildingPvP': 'true'}, 'gameini': {'DinoSpawnWeightMultipliers': '', 'OverrideEngramEntries': '', 'LevelExperienceRampOverrides': 'LevelExperienceRampOverrides=\r\nLevelExperienceRampOverrides=\r\n', 'OverridePlayerLevelEngramPoints': '', 'TamedDinoClassDamageMultipliers': '', 'TamedDinoClassResistanceMultipliers': '', 'ExcludeItemIndices': '', 'HarvestResourceItemAmountClassMultipliers': '', 'OverrideNamedEngramEntries': '', 'bOnlyAllowSpecifiedEngrams': 'bOnlyAllowSpecifiedEngrams=false', 'GlobalSpoilingTimeMultiplier': 'GlobalSpoilingTimeMultiplier=0', 'GlobalItemDecompositionTimeMultiplier': 'GlobalItemDecompositionTimeMultiplier=0', 'GlobalCorpseDecompositionTimeMultiplier': 'GlobalCorpseDecompositionTimeMultiplier=0', 'OverrideMaxExperiencePointsPlayer': '', 'OverrideMaxExperiencePointsDino': '', 'PvPZoneStructureDamageMultiplier': 'PvPZoneStructureDamageMultiplier=6.0', 'bPvEDisableFriendlyFire': 'bPvEDisableFriendlyFire=false', 'ResourceNoReplenishRadiusPlayers': 'ResourceNoReplenishRadiusPlayers=1', 'ResourceNoReplenishRadiusStructures': 'ResourceNoReplenishRadiusStructures=1', 'bAutoPvETimer': 'bAutoPvETimer=false', 'bAutoPvEUseSystemTime': 'bAutoPvEUseSystemTime=true', 'AutoPvEStartTimeSeconds': 'AutoPvEStartTimeSeconds=0', 'AutoPvEStopTimeSeconds': 'AutoPvEStopTimeSeconds=0', 'LayEggIntervalMultiplier': 'LayEggIntervalMultiplier=1.0', 'DinoTurretDamageMultiplier': 'DinoTurretDamageMultiplier=1.0', 'bDisableLootCrates': 'bDisableLootCrates=false', 'DinoHarvestingDamageMultiplier': 'DinoHarvestingDamageMultiplier=3.0', 'bDisableFriendlyFire': 'bDisableFriendlyFire=true', 'CustomRecipeEffectivenessMultiplier': 'CustomRecipeEffectivenessMultiplier=1.0', 'CustomRecipeSkillMultiplier': 'CustomRecipeSkillMultiplier=1.0', 'MatingIntervalMultiplier': 'MatingIntervalMultiplier=1.0', 'EggHatchSpeedMultiplier': 'EggHatchSpeedMultiplier=1.0', 'BabyMatureSpeedMultiplier': 'BabyMatureSpeedMultiplier=1.0', 'bPassiveDefensesDamageRiderlessDinos': 'bPassiveDefensesDamageRiderlessDinos=false', 'KillXPMultiplier': 'KillXPMultiplier=1.0', 'HarvestXPMultiplier': 'HarvestXPMultiplier=1.0', 'CraftXPMultiplier': 'CraftXPMultiplier=1.0', 'GenericXPMultiplier': 'GenericXPMultiplier=1.0', 'SpecialXPMultiplier': 'SpecialXPMultiplier=1.0', 'PGMapName': 'PGMapName=PGMap', 'PGTerrainPropertiesString': 'PGTerrainPropertiesString=', 'ConfigOverrideSupplyCrateItems': '', 'bDisableDinoRiding': 'bDisableDinoRiding=false', 'bDisableDinoTaming': 'bDisableDinoTaming=false', 'bUseCorpseLocator': 'bUseCorpseLocator=false', 'bDisableStructurePlacementCollision': 'bDisableStructurePlacementCollision=false', 'FastDecayInterval': 'FastDecayInterval=43200', 'bUseSingleplayerSettings': 'bUseSingleplayerSettings=false', 'bAllowUnlimitedRespecs': 'bAllowUnlimitedRespecs=false', 'SupplyCrateLootQualityMultiplier': 'SupplyCrateLootQualityMultiplier=1.0', 'FishingLootQualityMultiplier': 'FishingLootQualityMultiplier=1.0', 'PerLevelStatsMultiplier': '', 'BabyCuddleIntervalMultiplier': 'BabyCuddleIntervalMultiplier=1.0', 'BabyCuddleGracePeriodMultiplier': 'BabyCuddleGracePeriodMultiplier=1.0', 'BabyCuddleLoseImprintQualitySpeedMultiplier': 'BabyCuddleLoseImprintQualitySpeedMultiplier=1.0', 'BabyImprintingStatScaleMultiplier': 'BabyImprintingStatScaleMultiplier=1.0', 'PlayerHarvestingDamageMultiplier': 'PlayerHarvestingDamageMultiplier=1.0', 'CropGrowthSpeedMultiplier': 'CropGrowthSpeedMultiplier=1.0', 'BabyFoodConsumptionSpeedMultiplier': 'BabyFoodConsumptionSpeedMultiplier=1.0', 'DinoClassDamageMultipliers': '', 'bPvEAllowTribeWar': 'bPvEAllowTribeWar=true', 'bPvEAllowTribeWarCancel': 'bPvEAllowTribeWarCancel=false', 'CropDecaySpeedMultiplier': 'CropDecaySpeedMultiplier=1.0', 'HairGrowthSpeedMultiplier': 'HairGrowthSpeedMultiplier=1.0', 'FuelConsumptionIntervalMultiplier': 'FuelConsumptionIntervalMultiplier=1.313000', 'KickIdlePlayersPeriod': 'KickIdlePlayersPeriod=3600', 'MaxNumberOfPlayersInTribe': 'MaxNumberOfPlayersInTribe=0', 'UseCorpseLifeSpanMultiplier': 'UseCorpseLifeSpanMultiplier=1', 'GlobalPoweredBatteryDurabilityDecreasePerSecond': 'GlobalPoweredBatteryDurabilityDecreasePerSecond=4', 'bLimitTurretsInRange': 'bLimitTurretsInRange=true', 'LimitTurretsRange': 'LimitTurretsRange=10000', 'LimitTurretsNum': 'LimitTurretsNum=100', 'bHardLimitTurretsInRange': 'bHardLimitTurretsInRange=false', 'bShowCreativeMode': 'bShowCreativeMode=false', 'PreventOfflinePvPConnectionInvincibleInterval': 'PreventOfflinePvPConnectionInvincibleInterval=5', 'TamedDinoCharacterFoodDrainMultiplier': 'TamedDinoCharacterFoodDrainMultiplier=1', 'WildDinoCharacterFoodDrainMultiplier': 'WildDinoCharacterFoodDrainMultiplier=1', 'WildDinoTorporDrainMultiplier': 'WildDinoTorporDrainMultiplier=1', 'PassiveTameIntervalMultiplier': 'PassiveTameIntervalMultiplier=1', 'TamedDinoTorporDrainMultiplier': 'TamedDinoTorporDrainMultiplier=1', 'bIgnoreStructuresPreventionVolumes': 'bIgnoreStructuresPreventionVolumes=True', 'bGenesisUseStructuresPreventionVolumes': 'False', 'bDisableGenesisMissions': 'false', 'BabyImprintAmountMultiplier': 'BabyImprintAmountMultiplier=1.0', 'HexagonRewardMultiplier': 'HexagonRewardMultiplier=1', 'bAllowFlyerSpeedLeveling': 'bAllowFlyerSpeedLeveling=false', 'PreventTransferForClassNames': ''}, 'features': {'engine-settings': 'false'}, 'append': {'gameini': ''}, 'general': {'expertMode': 'true', 'battleye': 'true', 'server-language': 'en', 'vday': 'false', 'mod-update-list': '[]', 'mod-status-list': '{}', 'gameplay-log': 'true', 'force-allow-cave-flyers': 'true', 'vac': 'true', 'gamesettings_saved_utc_timestamp_hidden': '1643244825', 'automatic-update-mechanism': 'AUTOMATIC_UPDATE_ON_RESTART', 'clusterid': '', 'enablecluster': 'false', 'PrimitivePlus': 'false', 'enable-idle-player-kick': 'true', 'no-anti-speed-hack': 'false', 'no-biome-walls': 'false', 'notify-admin-commands-in-chat': 'false', 'metrics': 'true', 'CrossPlay': 'true', 'ActiveEvent': 'currentofficial', 'structurememopts': 'true', 'noundermeshchecking': 'false', 'noundermeshkilling': 'false', 'NewYearEvent': 'true', 'useitemdupecheck': 'true'}, 'start-param': {'PvPStructureDecay': 'true', 'PreventOfflinePvP': 'false', 'PreventOfflinePvPInterval': '800', 'ShowFloatingDamageText': 'false', 'DisableImprintDinoBuff': 'false', 'AllowAnyoneBabyImprintCuddle': 'true', 'OverideStructurePlatformPrevention': 'true', 'EnableExtraStructurePreventionVolumes': 'true', 'NonPermanentDiseases': 'true', 'PreventDiseases': 'false', 'OverrideStructurePlatformPrevention': 'true', 'PreventTribeAlliances': 'true', 'AllowRaidDinoFeeding': 'true', 'AllowHitMarkers': 'true', 'FastDecayUnsnappedCoreStructures': 'true', 'TribeLogDestroyedEnemyStructures': 'true', 'OverrideOfficialDifficulty': '5', 'PreventDownloadSurvivors': 'false', 'PreventDownloadItems': 'false', 'PreventDownloadDinos': 'false', 'PreventUploadSurvivors': 'false', 'PreventUploadItems': 'false', 'PreventUploadDinos': 'false', 'ForceFlyerExplosives': 'true', 'DestroyUnconnectedWaterPipes': 'true', 'PvPDinoDecay': 'false', 'PvEAllowStructuresAtSupplyDrops': 'true', 'AllowCrateSpawnsOnTopOfStructures': 'true', 'UseOptimizedHarvestingHealth': 'true', 'ClampItemSpoilingTimes': 'true', 'AutoDestroyDecayedDinos': 'false', 'AllowFlyingStaminaRecovery': 'false', 'AllowMultipleAttachedC4': 'true', 'bAllowPlatformSaddleMultiFloors': 'false', 'PreventSpawnAnimations': 'true', 'AutoDestroyStructures': 'false', 'MinimumDinoReuploadInterval': '0', 'OnlyAutoDestroyCoreStructures': 'true', 'OxygenSwimSpeedStatMultiplier': '8', 'ServerAutoForceRespawnWildDinosInterval': '10800', 'CrossARKAllowForeignDinoDownloads': 'true', 'ClampItemStats': 'false', 'EnableCryopodNerf': 'true', 'NewYear1UTC': '1609477200', 'NewYear2UTC': '1609497200'}}
quota = None
query = {'server_name': '[API] API-Testing', 'connect_ip': '111.111.11.111:9996', 'map': 'LostIsland', 'version': '943.10', 'player_current': 0, 'player_max': 70, 'players': []}
```

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
print(game_server.status) # => 'active'
print(game_server.id) # => '10431117'
```

### 3.3 Getting all GameServers

There are two ways to get all game servers. From the default API which already fetches all or manually.

```python
from nitrado_api import NitradoAPI
api = NitradoAPI("https://api.nitrado.net/", "your-api-key")
all_game_servers = api.game_server # From the default api

from game_server import GameServer
all_game_servers = GameServer.all() # manually fetching all game servers
```

### 3.4 Getting game server by service id

You can also fetch a game server by providing the service id.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111) # manually fetching a game server
```

### 3.5 Cluster Id

Gets the cluster id.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
game_server = game_server.cluster_id()
```

> '=fjlsajfdkajsflkjsakljfklasdjlfj12312312313213'

### 3.6 Download Logs

Downloads the logs into the provided directory path.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
game_server.logs_download('path/to/your/folder')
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

### 3.7 Logs Shooter Game

Gets the logs of the shooter game. This includes all extra data if gameplay logging is on.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
print(game_server.logs_shooter_game())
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

### 3.8 Logs Shooter Game Last

Gets the previously saved logs of the shooter game. This includes all extra data if gameplay logging is on.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
print(game_server.logs_shooter_game_last())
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

### 3.9 Logs Restart

Gets the logs from a restart.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
print(game_server.logs_restart())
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
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
game_server.stop()
```

### 3.11 Start Server

Starts the server.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
game_server.start()
```

### 3.12 Restart Server

Restarts the server.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
game_server.restart()
```

### 3.13 Donation Settings

Gets the settings for donations.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
print(game_server.donation_settings())
```

```json
{
  "boosting": {
    "code": null,
    "enabled": false,
    "message": "",
    "welcome_message": ""
  }
}
```

### 3.14 Update Donation Settings

Updates the settings for donations.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
settings = {
    'enable': True,
    'welcome_message': "Donating helps me maintain these services for you.",
    'message': "Thank you for keeping this alive!"
}
game_server.update_donation_settings(**settings)
```

```json
{
  "boosting": {
    "code": null,
    "enabled": false,
    "message": "",
    "welcome_message": ""
  }
}
```

### 3.15 List All Players

Gets a list of all users who have been in the server.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
print(game_server.players())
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
    "name": "API_USER_1",
    "online": false
  },
  {
    "actions": [
      "delete"
    ],
    "id": "1fdsadfcb0981fasdfasdfasfdadfaseca",
    "id_type": "internal",
    "last_online": "2022-01-30T16:54:07",
    "name": "API_USER_2",
    "online": false
  },
  ...
]
```

### 3.16 Setting Sets

Gets the game's settings in different sets. The example is a very small snippet.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
print(game_server.settings_sets())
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
from game_server import GameServer
game_server = GameServer.find_game_server(111111)

game_server.update_settings()
```

### 3.18 Update Settings

Updates the settings sets.

```python
from game_server import GameServer
game_server = GameServer.find_game_server(111111)
setting = {
    'category': 'gameini', 
    'key': 'AutoPvEStartTimeSeconds',
    'value': 'AutoPvEStartTimeSeconds=0'
}
game_server.update_settings(**setting)
```