This page is for the configs in `PlayerModelChanger.json`. **(Except [Models](https://github.com/samyycX/CS2-PlayerModelChanger/wiki/Models-Configuration) part)**

## Basic Structure
```
{
  "Models": { // See Models Configuration Wiki for this part
   },
  "MenuType": "centerhtml",
  "StorageType": "sqlite",
  "MySQL_IP": "",
  "MySQL_Port": "",
  "MySQL_User": "",
  "MySQL_Password": "",
  "MySQL_Database": "",
  "MySQL_Table": "playermodelchanger",
  "DisablePrecache": false,
  "DisableRandomModel": false, 
  "DisableAutoCheck": false,
  "AutoResyncCache": true,
  "ModelForBots": {
    "CT": "model_index",
    "T": "model_index"
  },
  "ConfigVersion": 1
}
```

## Configs
### Models
See Models Configuration Wiki

### `MenuType`
- Value: `"chat"` or `"centerhtml"` or `"interactive"`
- Default: `"centerhtml"`
- Decide the type of menu.
> [!IMPORTANT]
> `interactive` menu needs [WASDMenuAPI](https://github.com/Interesting-exe/WASDMenuAPI) installed

### `StorageType`
- Value: `"sqlite"` or `"mysql"`
- Default: `"sqlite"`
- Decide what database to use. 
- If you choose `sqlite`, the `data.db` is located at your plugins folder.
- If you choose `mysql`, you must fill in MySQL credentials.

### MySQL Credentials
- Optional
- `MySQL_IP`, `MySQL_Port`, `MySQL_User`, `MySQL_Password`, `MySQL_Database`, `MySQL_Table` must be filled if your `StorageType` is set to `mysql`. 

### `DisablePrecache`
- Value: `true` or `false`
- Default: `false`
- If your plugin works good, don't change it.
- Due to the precache problem, you may get a crash when changing the map. There is only a possible solution to fix this, which is set this config to `true` and use ResourcePrecacher plugin V1.0.4.
> [!WARNING]
> This is only a possible solution and V1.0.4 is deprecated. You may not get any help from the author.

### `DisableRandomModel`
- Value: `true` or `false`
- Default: `false`
- If you set this to `true`, then the random model feature will be disabled.

### `DisableAutoCheck`
- Value: `true` or `false`
- Default: `false`
- Don't change it if you don't have any permission problem.
- If you set this to `true`, there won't be a permission check before player respawn.

### `AutoResyncCache`
- Value: `true` or `false`
- Default: `false`
- If you set this to `true`, the cache will be synchronized from database automatically when player respawn.
- Will be useful if you are using a external website or program to modify data in database.
> [!WARNING]
> If you are using a remote database, there might be a severe lag.

### `ModelForBots`
- Structure:
  ```
  "ModelForBots": {
    "CT": "model_index", // for ct bots
    "T": "model_index" // for t bots
  }
  ```
- Set the models for bots. `model_index` is from `Models` configuration.