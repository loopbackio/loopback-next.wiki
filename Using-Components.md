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

`Provider` in LoopBack can be AuthenticationProvider. 

```js
    strategy = new MockStrategy();
    strategy.setMockUser(mockUser);
    provider = new AuthenticationProvider(strategy);
``` 
