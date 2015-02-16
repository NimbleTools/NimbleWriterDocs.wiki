## print(String strLine)
Prints a line to console.
#### Parameters:
* `String strLine` The line to print.

## Anchor(bool left, bool right, bool up, bool down)
Returns an anchor for `Control.Anchor` properties.
#### Parameters:
* `bool left` Whether to set the `AnchorStyles.Left` flag.
* `bool right` Whether to set the `AnchorStyles.Right` flag.
* `bool up` Whether to set the `AnchorStyles.Up` flag.
* `bool down` Whether to set the `AnchorStyles.Down` flag.
#### Returns:
An enum of type `AnchorStyles` ready for the `Control.Anchor` property.

## InterfaceThemeControl(Control root)
Themes the given control by user settings.
#### Parameters:
* `Control root` The control to modify. Can be a form, too.

## DoFile(String strFilename)
Execute a lua script file. Prefer to use this instead of lua's builtin `dofile`, as this is also able to load scripts from zip packages (useful for Steam Workshop).
#### Parameters:
* `String strFilename` The filename of the lua file to execute.
#### Returns:
Whatever the file returns.