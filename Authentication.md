A _lot_ of [caveats to `@cardstack/github-auth`][github-auth].

- Install `@cardstack/authentication` and `@cardstack/github-auth`
- You can use the [`cardstack-session`][cs-session] and [`github-login`][gh-login] components to create a login/out bar.
- [The authenticator][cs-auth] expects `config.cardstack.apiURL`, so fill that (probably with just `"/cardstack"`)
- The authenticator hits `/cardstack/auth/github` and gets a 404. We have to set up our authentication-source or something.
  - There needs to be an authentication-source for your authenticator to work: [`locateAuthenticationSource`][auth-source]
  - `/cardstack/authentication-source/github` is the "definition" for the auth source.
  - `GET /cardstack/auth/github` is the endpoint for config for an auth source: [Auth Config][auth-config]
    - It is generated from the `params` field of the authentication source
  - `POST /cardstack/auth/github` is the endpoint for invoking the auth source: [Token Issuer][auth-token]
  - We need to specify our OAuth `clientId` in our authentication-source params: [clientId][clientId]
  - Turns out the plugins won't load if there's no plugin-configs seed model for it. Stack:
    - https://github.com/cardstack/cardstack/blob/b45af23f3091303c7e70d1d03786fd370ac687f6/packages/authentication/cardstack/middleware.js#L211
    - https://github.com/cardstack/cardstack/blob/b45af23f3091303c7e70d1d03786fd370ac687f6/packages/authentication/cardstack/middleware.js#L119
    - https://github.com/cardstack/cardstack/blob/b45af23f3091303c7e70d1d03786fd370ac687f6/packages/hub/plugins.js#L87
    - https://github.com/cardstack/cardstack/blob/b45af23f3091303c7e70d1d03786fd370ac687f6/packages/hub/plugins.js#L121
    - https://github.com/cardstack/cardstack/blob/b45af23f3091303c7e70d1d03786fd370ac687f6/packages/hub/plugins.js#L64
    - https://github.com/cardstack/cardstack/blob/8fc22b3fa875caaeff4887e4e9344ec7ac0e3b98/packages/hub/schema.js#L19
    - https://github.com/cardstack/cardstack/blob/7584f849cd1953a49990597a4c062eca64b47352/packages/hub/schema-cache.js#L74

```js
  {
    type: 'plugin-configs',
    id: 4,
    attributes: {
      module: '@cardstack/github-auth'
    }
  },
  {
    type: 'authentication-sources',
    id: 'github',
    attributes: {
      'authenticator-type': '@cardstack/github-auth',
      params: {
        clientId: '62e0edfe75c605efcb60'
      }
    }
  }
```
  - `clientId` isn't making it through to the front end
    - Goddamnit you need to specify it as `client-id` with a dash in the plugin config
  - It also seems like it's loading the torii plugin by the wrong name.
It [configs by `github-oauth2`][torii-config] but [looks up by `github`][torii-lookup]
  - Make sure you set up your callback urls correctly
    - Set up a separate OAuth config for dev, with a localhost callback URL
  - We also need to specify client-secret in plugin params





[cs-session]: https://github.com/cardstack/cardstack/blob/master/packages/authentication/addon/templates/components/cardstack-session.hbs
[gh-login]: https://github.com/cardstack/cardstack/blob/master/packages/github-auth/addon/templates/components/github-login.hbs
[cs-auth]: https://github.com/cardstack/cardstack/blob/master/packages/authentication/addon/cardstack-authenticator.js#L35
[auth-source]: https://github.com/cardstack/cardstack/blob/master/packages/authentication/cardstack/middleware.js#L116
[auth-token]: https://github.com/cardstack/cardstack/blob/master/packages/authentication/cardstack/middleware.js#L186
[auth-config]: https://github.com/cardstack/cardstack/blob/master/packages/authentication/cardstack/middleware.js#L209
[clientId]: https://github.com/cardstack/cardstack/blob/b45af23f3091303c7e70d1d03786fd370ac687f6/packages/github-auth/addon/components/github-login.js#L23
[torii-config]: https://github.com/cardstack/cardstack/blob/8fc22b3fa875caaeff4887e4e9344ec7ac0e3b98/packages/github-auth/addon/components/github-login.js#L22
[torii-lookup]: https://github.com/cardstack/cardstack/blob/8fc22b3fa875caaeff4887e4e9344ec7ac0e3b98/packages/github-auth/addon/components/github-login.js#L35
[github-auth]: https://github.com/cardstack/cardstack/issues/6#issuecomment-296864719