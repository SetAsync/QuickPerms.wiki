# General Usage
After you have retrieved the QuickPerms module:
```lua
local QuickPerms = require(10452609332)
QuickPerms = QuickPerms()
```

The QuickPerms variable is now a function which takes the player, then the permission check type, then the permission list.
EG:
```lua
QuickPerms(game.Players.Alexplazz, "All", Permissions)
```
You will need to learn the last two arguments and how to use them:
QuickPerms([Player](https://create.roblox.com/docs/reference/engine/classes/Player), [PermissionCheckTypes](https://github.com/SetAsync/QuickPerms/wiki/PermissionCheckTypes), [PermissionList](https://github.com/SetAsync/QuickPerms/wiki/PermissionList))