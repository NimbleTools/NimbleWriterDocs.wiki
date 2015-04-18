The note model for the character note is below:

```JSON
{
  "name": "Character",

  "properties": [
    {
      "key": "name",
      "label": "Name",
      "type": "string",
      "default": ""
    },

    {
      "key": "gender",
      "label": "Gender",
      "type": "string",
      "default": ""
    },

    {
      "key": "age",
      "label": "Age",
      "type": "int",
      "default": 18,
      "min": -999999,
      "max": 999999
    },

    {
      "key": "summary",
      "label": "Summary",
      "type": "string",
      "default": "",
      "multiline": true,
      "size": 400
    },

    {
      "key": "image",
      "label": "Image",
      "type": "resource",
      "filter": "Image files (*.png;*.jpg;*.gif)|*.png;*.jpg;*.gif",
      "resource": "image",
      "size": 400
    }
  ],

  "view": [
    {
      "control": "label",
      "property": "name",
      "font": {
        "settings": true,
        "size": 24
      }
    },

    {
      "control": "label",
      "property": "gender",
      "textwrap": [ "Gender: " ],
      "font": {
        "settings": true,
        "size": 9
      }
    },

    {
      "control": "label",
      "property": "age",
      "textwrap": [ "Age: " ],
      "font": {
        "settings": true,
        "size": 9
      }
    },

    {
      "control": "biglabel",
      "property": "summary",
      "size": 400,
      "border": true,
      "font": {
        "settings": true,
        "size": 10
      }
    },

    {
      "control": "image",
      "property": "image",
      "size": 400,
      "border": true
    }
  ]
}
```