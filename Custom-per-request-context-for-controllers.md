Usage:

```ts
import {authenticatedContext} from '@loopback/component-auth';

@context(authenticatedContext)
class MyController {
  constructor(@inject('currentUser') private _currentUser) {
  }
}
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

class Context implements Bindable {
 // ...
}
```