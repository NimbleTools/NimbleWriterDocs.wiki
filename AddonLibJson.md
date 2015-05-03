Encodes or decodes json data.

# Functions
* `json:decode(string)` Decode the given json string to an object.
* `json:encode(object)` Encode the given object to a json string.

# Permissions
This library does not require any permissions.

# Example
```Lua
local obj = json:decode('{"foo":123,"bar":"foobar"}')
print(obj['foo']) -- 123
print(obj['bar']) -- foobar
```