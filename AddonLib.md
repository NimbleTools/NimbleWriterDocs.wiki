Provides user information such as Steam ID and Steam persona name.

# Functions
* `user:steamid()` Returns a string of the hexadecimal SteamID64 of the currently logged in Steam user, for example: `0110000101d98630`
* `user:steamname()` Returns the persona name of the currently logged in Steam user, for example: `Scratch~`

# Permissions
This library requires the `USERINFO` permission.

# Example
```Lua
print('Hello, ' .. user:steamname())
```