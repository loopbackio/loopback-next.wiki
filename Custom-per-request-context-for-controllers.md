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
function authenticatedContext(ctx) {
  ctx.bind('accessToken').to(ctx.request.accessToken);
  ctx.bind('currentUser').toDynamicValue(() => User.find(ctx.accessToken.userId);
}
```