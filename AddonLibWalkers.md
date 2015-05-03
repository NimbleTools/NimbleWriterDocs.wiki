Provides document Markdown formatting walkers.

# Functions
* `walkers:html(callback<string, HTMLWalker>, currentChapter = false)` Walks along the document, creating HTML tags from the Markdown formatting codes, then for each chapter, calls the callback function with the resulting HTML.

# Permissions
This library does not require any permissions.

# Example
```Lua
-- export the current chapter to html
walkers:html(function(html, walker)
  -- now we do something with html
  print(html)
end, true)
```