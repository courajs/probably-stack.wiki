1. Node 7 or above
1. `ember new app-name --yarn --skip-bower`
  - What does --skip-bower do? Seems it just doesn't run `bower install`:  https://github.com/ember-cli/ember-cli/blob/ef31f8fa5d4100655ac76671e8d26d5b18929565/lib/commands/init.js#L92
  - If using yarn, it will say that it fails, but really it works.
  - ember install with yarn doesn't seem to run the default generator. So:
  - `ember generate cardstack-git-seeds`
    - Should probably document seeds a little
2. What you install depends on what you need, but here is the most supported, basic cardstack app:
  - `ember install @cardstack/tools @cardstack/core-types @cardstack/hub @cardstack/git @cardstack/authentication @cardstack/github-auth @cardstack/routing`
3. Other recommended additions:
  - `squishable-container`
  - `@cardstack/mobiledoc`
4. Add your types (28:30 of video)
  - `GET http://localhost:4200/cardstack/content-types`
  - `GET http://localhost:4200/cardstack/fields`
  - `POST http://localhost:4200/cardstack/fields`
```json
{
  "data": {
    "type": "fields",
    "id": "title",
    "attributes": {
      "field-type": "@cardstack/core-types::string"
    }
  }
}
```
  - `POST http://localhost:4200/cardstack/content-types`
```json
{
  "data": {
    "type": "content-types",
    "id": "posts",
    "relationships": {
      "data": [
          { "type": "fields", "id": "title" },
          { "type": "fields", "id": "author-name" },
          { "type": "fields", "id": "body" }
      ]
    }
  }
}
```
5. [[Set up auth|Authentication]]