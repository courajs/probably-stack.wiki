[`@cardstack/routing`](https://github.com/cardstack/cardstack/tree/master/packages/routing)

`import { cardstackRoutes } from '@cardstack/routing';`

Any type you want to use the default cardstack routing for [should have a `slug` field][slug-query].

The `default-content` business is just that you can specify a single type that it loads by slug by default without having to put the type in the url. This could be a `post` or a `page` model.

[slug-query]: https://github.com/cardstack/cardstack/blob/5cc5f6cf0a0267cb253e6fbfbf2e8c3ca18d44a9/packages/routing/addon/routes/cardstack/common.js#L33