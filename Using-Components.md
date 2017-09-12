## DO NOT EDIT: Moved to [loopback.io](http://loopback.io/doc/en/lb4) as of 12 Sept 2017

Components are an important part of LoopBack Next. We are keeping the core small and easy to extend, making it easy for independent developers to contribute additional features to LoopBack. Components are the vehicle for bringing more goodness to your applications.

A typical LoopBack component is an [npm](https://www.npmjs.com/) package exporting a Component class which can be added to your application.

```js
import {Application} from '@loopback/core';
import {AuthenticationComponent} from '@loopback/authentication';

const app = new Application();
app.component(AuthenticationComponent);
```

Alternatively, you can register a component through application config object.

```js
const app = new Application({
  components: [AuthenticationComponent],
});
```

In general, components can contribute the following items:

 - [Controllers](https://github.com/strongloop/loopback-next/wiki/Controllers)
 - Providers of additional [Context values](https://github.com/strongloop/loopback-next/wiki/Context)

In the future (before the GA release), components will be able to contribute additional items:

 - Models
 - [Repositories](https://github.com/strongloop/loopback-next/wiki/Repositories)
