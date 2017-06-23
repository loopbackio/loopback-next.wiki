This page is WIP until the following PRs land:
- https://github.com/strongloop/loopback-next/pull/359
- https://github.com/strongloop/loopback-next/pull/381

A `component` provides LoopBack `Application` a set of `Controllers` and `Providers`.

```js
export interface Component {
  controllers?: Constructor<any>[];
  providers?: {
    [key: string]: Constructor<Provider<any>>;
  };
}
```

User can pass in set of components to an `Application` through Application constructor as AppConfig.

```js
const app = new Application({components: [myComponent]})
```

User can also set a single component using `Application.component()` API .
(TODO this approach is not supported in the PR yet)

```js
const app = new Application();
app.component(myComponent);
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

An example of `Provider` in LoopBack can be AuthenticationProvider. (TODO: below example shows only a sample provider, since there is no end-to-end test case yet in loopback-next showing how end user can use Providers)

```js
      class MyProvider {
        value() { return 'myValue'; }
      }
``` 

Tying it all together by using above Controller and Provider to create a `Component` and use it for the `Application`

```js
      const myComponent: Component = {
        controllers: [MyController],
        Providers: {[example.provider] : MyProvider}
      };
      const myApp = new Application({components: [myComponent]})
```