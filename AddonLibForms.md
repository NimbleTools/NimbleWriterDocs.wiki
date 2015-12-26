Provides functions to create user interfaces. Parameters shown with a value are default values (if you don't supply them).

# Functions
* `forms:form(style = 'sizable')` Create a new form and return its [Form handle](AddonLibForms-FormHandle). Style can be `sizable` for a resizable form, or `fixedsingle` for a fixed sized form.
* `forms:webform(url = 'about:blank', callback<string, string> callback = nil)` Create a new form with a web view on it and return its [WebForm handle](AddonLibForms-WebFormHandle). (This function requires the `NETWORK` permission.)
* `forms:label()` Create a new label control and return its [Label handle](AddonLibForms-LabelHandle).
* `forms:text()` Create a new textbox control and return its [Text handle](AddonLibForms-TextHandle).
* `forms:button()` Create a new button control and return its [Control handle](AddonLibForms-ControlHandle).
* `forms:combo()` Create a new combo control and return its [Combo handle](AddonLibForms-ComboHandle).
* `forms:check()` Create a new checkbox control and return its [Check handle](AddonLibForms-CheckHandle).
* `forms:theme(handle)` Apply the application theme to the given [Form handle](AddonLibForms-FormHandle).

# Permissions
This library does not require any permissions.

# Example
```Lua
count = 0

local form = forms:form()
form.text = 'Example form'
form.width = 500
form.height = 300

label = forms:label()
label.left = 6
label.top = 6
label.text = 'Click the button'
label:addtoform(form)

local button = forms:button()
button.left = 6
button.top = 60
button.text = 'Click me'
button:addhandler('click', function(sender, e)
  count = count + 1
  label.text = 'You clicked the button ' .. count .. ' times'
end)
button:addtoform(form)

forms:theme(form)
form:show()
```