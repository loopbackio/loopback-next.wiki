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
    '/whoAmI': {
      get: {
        'x-operation-name': 'whoAmI',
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