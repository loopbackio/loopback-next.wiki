# Request routing

![](https://raw.githubusercontent.com/strongloop/loopback-next/master/docs/img/request%20routing.png?token=AAcNlE8Eaj2TeAjYAb3OOjVOelophNrRks5Ypy5zwA%3D%3D)


**Design Time**

The design time `APIDefinition` is a super-set of the OpenAPI specification. This allows you to define your APIs using vanilla swagger, and also use additional capabilities provided by LoopBack.

 - `Find` - the name of the `Controller` method to handle the implementation of this operation (endpoint).
 - `Notes` - the response description of the data returned by the operation and how it maps to the `return` of the `Controller` method. Eg. which status code it should respond with.

**Run Time**

Requests are routed using the API definition's `baseUrl` and the operation's `verb` and `path`. In the diagram above, the `baseUrl` is `/the/notes` and the operation verb and path are `GET /`.
 


# New dev stack

For now this is a scratch pad to jot down notes as we are implementing/refactoring 4.x. This will likely evolve into actual documentation. For now its a way to keep track of details, pain points, pros/cons, etc of the new dev stack.

## New Stack

| Name        | Description                                                   |
|-------------|---------------------------------------------------------------|
| TypeScript  | Scalable JavaScript                                           |
| VS Code     | IDE / dev tooling platform                                    |
| Gherkin     | Feature description                                           |
| Mocha       | Test runner for both black/white-box tests                    |
| Chai+friends| Assertion library for both black/white-box tests              |
| Lerna.js    | module development / monorepo management / release tooling    |
| Travis      | Main CI                                                       |
| ts-node     | TypeScript execution environment for node (no build required) |
| typings     | TypeScript Definition Manager                                 |

## Considerations

Candidate|Description
---|---
https://greenkeeper.io/|Keeping packages up to date


### VS Code

 - On MacOS 10.12 (Sierra) VS Code 1.8 crashes on startup for @ritch, had to install 1.9 (dev preview). [details in this issue](https://github.com/Microsoft/vscode/issues/18521)
 - Committing `.vscode/settings.json` and `.vscode/launch.json` means we can share useful editor settings.
 - Extensions to look at:
  - gherkin syntax highlighting
  - gherkin indent (makes writing gherkin much less painful)

### Cucumber

Basic module test structure:

```
/test
  /e2e
    /support
      /world.ts
    /features
     /app-startup
      /listen.feature
    /steps
      /listen.ts
  /integration
   /support
   /features
  /unit
    /application.test.ts # mocha here?
    /support.ts
```

### TypeScript Definitions

```
# just install the @types def package
npm install --save-dev @types/node
```

# Model repository controller

Usage:

```ts
// controlers/TodoController.ts

import {ModelRepositoryController} from 'loopback';
import {TodoRepository} from '../models/todo';

@controller('/todos')
class TodoController: ModelRepositoryController<TodoRepository> {
  constructor(@inject('models.TodoRepository') repo: TodoRepository) {
    super(repo);
  }

  // add custom remote methods here
}
```

Implementation:

```ts
class ModelRepositoryController<Repo> {
  protected constructor(protected readonly _repo: Repo) {
  }

  @endpoint('GET', '/')
  public find(@queryField filter: Filter) {
    return this._repo.find(filter);
  }

  // etc.
}
```

# DI


```js
// Flavor 0
import {Inject, Injectable} from 'iversify';
import {Controller, Collection} from 'loopback';
import {Customer} from 'models/customers';
import {Setting} from 'models/customers/settings';

@Controller
export class CustomerController {
  @Collection
  private customers : Collection<Customer>;

  @Collection
  private settings : Collection<Setting>;

  public async getCustomerProfile(@customerId cid : string) : Customer {
    let customer = new Customer(await this.customers.findById(cid));
    // note: *** => we can call controller methods like a normal method <= ***
    customer.settings = await this.getSettingsForCustomer(cid);
    return customer;
  }

  public async getSettingsForCustomer(@customerId cid : string) {
    return this.settings.find({where: {customerId: cid}});
  }

  public async getAllCustomers(limit : number) : Collection<Customer> {
    return this.customers.limit(limit);
  }
}

function customerId() {
  return (desc) => {
    return inject('customerId')(desc);
  }
}
```


```
// Flavor 1

module.exports = function(ctx) {
  class MyController {
    getCustomers() {
      ctx.get('req.userId');
      ctx.get('repository:Customer').find(...);
    }
  }
  return MyController;
}

// Flavor 2

module.exports = MyController;

class MyController {
  constructor(ctx) {
    this.ctx = ctx;
  }

  getCustomers() {
    this.ctx.get('req.userId');
    this.ctx.get('repository:Customer').find(...);
  }
}

// Flavor 3 (TS with DI)

module.exports = MyController;

@Injectable
class MyController {
  @Repository(Customer)
  private repo;
  
  constructor(public @Inject('req.userId') userId: string) {
  }

  getCustomerProfile(@PathParam('userId') userId: ...) {
    repo.find(...)
  }
}

// Flavor 4 ES6
class MyController {

}

Decorator.decorate(MyController, ...);
Decorator.decorate()
```

# Custom per request context for controllers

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

# Context design

## Current e2e
```
let app = new Context();
let server = new Server();
app.bind('definitions.controllers').to({
 foo: {
   path: './foo.controller.ts',
   name: 'FooController',
   baseUrl: '/foo'
 }
});


app
 .bind(':type.:name')
 .toDynamicValue((type, name) => {
   let ctrls = app.get('definitions.controllers');
   let def = ctrls[name];

   return require(def.path)[def.name];
 })
 .tag(':type');

app.bind('currentController').toDynamicValue(() => {
 let ctx = this;
 let url = this.get('url');
 let baseUrl = url.split('/')[1];

 let controllers = this.get('definitions.controllers');
 for (let key of Object.keys(controllers)) {
   if (controllers[name].baseUrl === baseUrl) {
     let Controller = this.get(`controllers.${name}`);
     return new Controller(ctx);
   }
 }
});

app.bind('currentMethod').toDynamicValue(() => {
 let controller = this.get('currentController');
 let remoteMethod = controller.getMethodForUrl(this.get('url'));
 return remoteMethod;
});


server.on('request', async (req, res) {
 let ctx = new Context();
 ctx.bind('url').to(req.url);
 ctx.bind('req.body').toPromise((reject, resolve) => {
   resolve({}); // parse body...
 });
 ctx.bind('req').to(req);

 let controller = ctx.get('currentController');

 // allow apps to create / customize bindings
 controller.bind();

 ctx.bind('result')
   .toPromise((reject, resolve, ctx) => {
     let method = ctx.get('currentMethod');
     let methodArgs = ctx.get('currentArgs');
     return method.invoke(args);
   })
   .memoize()
   .lock();
 
 res.send(await ctx.get('result'));
});
```

## Prototype

```
let container = new Container();

let subContainer = new Container();
subContainer.inherit(container);


container.bind('key').to()
container.bind('key').toConstantValue()
container.bind('key').toDynamicValue()
container.list('key')
container.listKeys('key')
container.get('key')
container.unbind()


Container.prototype.bind = function(key) {
 // this.bindings = []

 return new Binding(this, {
   key: key,
   target: null
 });
}

function Binding(container, options) {
 this.container = container;
}

Binding.prototype.to = function(target) {
 this.target = target;
 return this;
}

Binding.prototype.toConstantValue = function(target) {
 this.target = target;
 this.type = TYPES.CONST;
 return this;
}

Binding.prototype.toDynamicValue = function(target) {
 this.target = target;
 this.type = TYPES.DYN;
 return this;
}

Container.prototype.get = function(key) {
 let bindings = this.bindings.concat([]);
 for (parentBinding of this.parent.bindings) {
   // what if ??? there is a key collision
   bindings.push(parentBinding);
 }

 for(binding of bindings) {
   switch(binding.type) {
     case TYPES.CONST:
       return binding.target;
     break;
     case TYPES.DYN:
       // TODO try/catch
       return binding.target();
     break;
     default:
       return new binding.target;
     break;
   }
 }
}

Container.prototype.listKeys = function(pattern) {
 let keys = this.parent.listKeys().concat([]);
 for (binding of bindings) {
   keys.push(binding.key);
 }

 return keys.filter(function() {
   return match(pattern);
 });
}


Container.prototype.list = function(pattern) {
 let keys = this.listKeys(pattern);
 let things = keys.map(this.get.bind(this));
}
```