# Permission List
A permission list is a list of permissions, each permission should also be a list.
They normally look like this:
```lua
local Perms = {
	{"Player", "Name", "Alexplazz"},
	{"Group", 123123}
}
```

This page will go through each type of permission you can put inside a permission list.

<hr>

### Player
Player checks if the user's property matches your desired value, you can use this to check if a player has a certain UserID.

EG:

`{"Player", "UserId", 10452609332}`

SUMMARY:

`{"Player", PropertyName, PropertyDesiredValue}`
<hr>

### Function
Function is a way to use custom functions and return whether the player passed the permission, you can have as many paramaters if you want in the function however the first one must always be the player, when you are using this function. After you have defined the function you can pass things to it as shown below.

EG:

`{"Function", function(Player, A, B) return (A or B) end, false, true}`

SUMMARY:

`{"Function", function, paramater, paramater, paramater, par...`

The main use of this would be allowing your users to connect an external system without having to remove QuickPerms.
<hr>

### Group
Group checks if a user is in a group, you can also provide minimum and maximum rank IDs, set the minimum and maximum rank ID to the same to allow only one rank ID through the permission check. Set the minimum or maximum rank IDs to false to let the module ignore the value.

EG:

`{"Group", 10136926}`

`{"Group", 10136926, 100}`

`{"Group", 10136926, 255, 255}`


SUMMARY:

`{"Group", GroupID, MinimumRank, MaximumRank}`
<hr>

### Game Creator
Game Creator checks if the user is the [creator of the game.](https://create.roblox.com/docs/reference/engine/classes/DataModel#CreatorId)

EG:

{"GameCreator"}

SUMMARY:

{"GameCreator"}
<hr>

### Friends
Friends checks if the user is friends with the provided user, you can also pass an expected value to say whether you want to only allow users who are friends or only allow users who are not friends.

EG:

{"friends", 3010955430}

{"friends", 3010955430, false} -- Do not allow friends of `3010955430`.

SUMMARY:

{"friends", FriendsWithUserID, ExpectedValue}
<HR>

### Check Permissions
You can give this function another permission list, this is usefull if users must either have one permission or all of the others, here's an example any check where CheckPermissions is useful.

. CHECK PERMISSIONS (ALL)
---Has played for longer than an hour.
---Has over 30,000 cash.
---Is in the group.
. BOUGHT PRO GAMEPASS

EG:

```
local PermissionList = {
	{"Player", "Name", "Alexplazz"},
	{"Team", "MODs"},
	{"checkpermissions", "Any", {
		{"gamecreator"},
		{"friends", 3010955430}
	}}
}
```

SUMMARY:

`{"CheckPermissions", PermissionCheckType, PermissionList}`
<hr>

### HD Admin Rank
Group checks if a users HD rank is above 0, you can also provide a maximum and minimum rank in the same way you do with "GROUP".

EG:

`{"hdadminrank"}`

`{"hdadminrank", 4}`

`{"hdadminrank", 3, 4}`

SUMMARY:

`{"hdadminrank", MinimumRankID, MaximumRankID}`

Do not use without HD Admin installed, HD admin can be glitchy on initial start up so it is not reccomended to use this function on any early events like PlayerAdded.