Provides certain types of cryptography and hash functions.

# Functions
* `crypt:md5(string)` Returns an MD5 hash of the given string. For example: `7c846d0303ecd5421d8a8b4dfb76d5db`

# Permissions
This library does not require any permissions.

# Example
```Lua
local hash = crypt:md5('Nimble Writer')
if hash == '7c846d0303ecd5421d8a8b4dfb76d5db' then
  -- the hash is correct!
end
```