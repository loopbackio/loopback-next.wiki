*Just a blueprint to show one of possible implementations.*

Usage:

```ts
import {authenticatedContext} from '@loopback/component-auth';
import {extendContextWith} from 'loopback'

// @contextExtension specifies a function to call before injecting dependencies
// in order to enhance the default context with additional values
@extendContextWith(authenticatedContext)
class MyController {
  constructor(@inject('currentUser') private _currentUser) {
  }
}

// A global alternative, where you have to register all context
// extensions in your main server script file server/server.ts
server.on('request-context', ctx => {
  authenticatedContext(ctx);
});
```

Implementation:

```ts
// in @loopback/component-auth
function authenticatedContext(ctx: Bindable) {
  ctx.bind('accessToken').to(ctx.request.accessToken);
  ctx.bind('currentUser').toDynamicValue(() => User.find(ctx.accessToken.userId);
}
```

In core:

```ts
interface Bindable: {
  bind(name: string): Binding
}

function extendContextWith(contextEnhancer) {
  return function(target, key) {
    Reflect.defineMetadata('loopback:context-type', target, key, contextEnhancer);
  };
}

class Context implements Bindable {
  // ...

  resolve(name) {
    const Ctor = this.get(name);
    const contextEnhancer = Reflect.getMetadata('loopback:context-type', Ctor);
    contextEnhancer(ctx);
    return new Ctor(/* resolve arguments using enhanced context */);
  }
}
```