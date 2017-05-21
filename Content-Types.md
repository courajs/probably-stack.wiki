Cardstack hub is JSON:API all the way down. `GET /cardstack/content-types` returns the list of content-types. They're not that complicated! `GET /cardstack/content-types/content-types` is the schema for content types themselves 😏 
```json
{
  "type": "content-types",
  "id": "content-types",
  "attributes": {
    "is-built-in": true
  },
  "relationships": {
    "fields": {
      "data": [
        {
          "type": "fields",
          "id": "data-source"
        },
        {
          "type": "fields",
          "id": "fields"
        },
        {
          "type": "fields",
          "id": "is-built-in"
        }
      ]
    }
  }
}
```
- `is-built-in` is a boolean attribute
- `data-source` is a to-one relationship. A given content type can come from a given data source. If not specified, they come from the default data source (I assume).
- `fields` is a to-many relationship to the [[fields|Cardstack Fields]] that type has.