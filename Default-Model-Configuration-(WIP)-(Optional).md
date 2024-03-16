# Default Model Configuration

## Preparation
1. create a `DefaultModels.json` in the `addons/counterstrikesharp/configs/plugins/PlayerModelChanger/` dir.
2. copy the basic structure into it

## Basic structure
```
{
    "DefaultModels": {
        "all": {
        },
        "t": {
        },
        "ct": {
        }
    },
    "WhoCanChangeModel": {
        "all": ["*"]
    }
}
```

## Player Selector

there are 4 types of player selector:
- `*` for all player
- `#permission/group` for all player in a permission group
- `@permission/flag` for all player with a permission flag
- `76561199XXXX` for a certain player with SteamID64
Overwrite priority: steamid > perm flag > perm group > *


## `DefaultModels` configuration
There are three section below it: `all`, `t` and `ct`, all of them are optional, if `t` and `ct` config conflicts with the `all` config, it will overwrite it.
### Content
The key of each row is a Player Selector, and the value is the model index.

example:
```
"all": {
    "*": "model1"
    "#permission/group": "model2"
    "@permission/flag": "model3"
    "76561199XXXX": "model4"
},
"t": {
    "*": "model5" // overwrite "all" config, all players on T side default model will be "model5"
}
```

## `WhoCanChangeModel` configuration
it is a json array, the element in it is a player selector, the selected player can change their model
`t` and `ct` configuration will overwrite `all` configuration
- When it set to `["*"]`, plugin will allow all player to change their model, and this will be a "Default Model" feature
- When it set to `[]`, all player can't change their model, and this will be a "Force Player Model" feature

```
"WhoCanChangeModel": {
    "all": ["*"],
    "ct": []
}
```
In this example, CT side is not allowed to change model but T side can.