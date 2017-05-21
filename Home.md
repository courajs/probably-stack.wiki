# How do CardStack even?
Since CardStack is early and is really light on documentation, here are some notes I've been taking.

## [Edward Faulkner introduces CardStack at EmberConf 2017](https://youtu.be/9DsBHKj90EY)

## [[Creating a CardStack app]]
## [[Future of Cardstack]]

## Concepts
- [[Hub]]
- [[Authentication]]
- [[Content Types]]
- [[Fields]]
- [[Seeds]]
- [[Routing]]
- [[Queries]]


## Things
### [[TODO|Cardstack Todo]]

### [Demo Cardstack App][demo-app]
### Pointing at elasticsearch
You need to specify the `ELASTICSEARCH` environment variable to `ember serve`:
```
$ ELASTICSEARCH="http://localhost:9200" ember serve
```

### `cardstack` folder
I know you can have `seeds/development.json`. I was seeding `content-types` there, but turns out you
can also have a `schema` folder, like [in Ed's demo app][demo-schema].

### Authentication
[`@cardstack/authentication`](https://github.com/cardstack/cardstack/tree/master/packages/authentication) is:
- A hub plugin that add endpoints
  - It looks for authenticator plugins
  - Adds endpoints for creating and verifying session tokens
- An `ember-simple-auth` authenticator for the added endpoints


## Issues
- [Missing dag-map](https://github.com/cardstack/cardstack/issues/3)

### Models & fields
- Specifying mobiledoc fields:
<img width="463" alt="screen shot 2017-04-22 at 2 25 17 pm" src="https://cloud.githubusercontent.com/assets/1588273/25308375/a8bf4486-2767-11e7-9e4f-45edd60e0552.png">


## Deploying a CardStack app

[demo-schema]: https://github.com/ef4/emberconf-2017-demo/tree/76a736d3b4fb07a08dd0484f9b660f70017abbae/cardstack/schema
[demo-app]: https://github.com/ef4/emberconf-2017-demo