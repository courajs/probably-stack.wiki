Fields are basically a name+type pair. I guess you can re-use a field across multiple models. Here is the simple `is-built-in` attribute every content type has:
```
{
  "data": {
    "type": "fields",
    "id": "is-built-in",
    "attributes": {
      "field-type": "@cardstack/core-types::boolean"
    }
  }
}
```
They can also have constraints, or default values. You can figure that out, by looking at the content-type for fields!

`GET cardstack/content-types/fields`:
```
{
  "data": {
    "type": "content-types",
    "id": "fields",
    "attributes": {
      "is-built-in": true
    },
    "relationships": {
      "fields": {
        "data": [
          {
            "type": "fields",
            "id": "field-type"
          },
          {
            "type": "fields",
            "id": "constraints"
          },
          {
            "type": "fields",
            "id": "default-at-create"
          },
          {
            "type": "fields",
            "id": "default-at-update"
          }
        ]
      }
    }
  }
}
```