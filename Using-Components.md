(This page is WIP since component PR and Auth PR are WIP)

A `component` provides LoopBack `Application` a set of `Controllers` and `Providers`.

```js
export interface Component {
  controllers?: Constructor<any>[];
  providers?: {
    [key: string]: Constructor<Provider<any>>;
  };
}
```

User can pass in set of components to an `Application` through Application constructor.

```js
const app = new Application({components: [component]})
```

Application `Controller` is a class which defines end-user's API/s.  

```js
@api({
  basePath: '/',
  paths: {
    '/greet': {
      get: {
        'x-operation-name': 'greet',
        responses: {
          '200': {
            type: 'string'
          }
        }
      }
    }
  }
})
class MyController {
  greet(name) {
    return `hello ${name}`;
  }
}
```

An example of `Provider` in LoopBack can be AuthenticationProvider. TODO below example shows only mock strategy, since there is no end-to-end test case yet in loopback-next showing how end user can use Providers.

```js
    let myAuthProvider: Provider<AuthenticateFn>;
    let strategy: MockStrategy;
    strategy = new MockStrategy();
    strategy.setMockUser(mockUser);
    myAuthProvider = new AuthenticationProvider(strategy);
``` 

Tying it all together by using above Controller and Provider to create a `Component' for the `Application`

```js
      const myComponent: Component = {
        controllers: [MyController],
        Providers: {[authentication.provider] : myAuthProvider}
      };
      const myApp = new Application({components: [myComponent]})
```