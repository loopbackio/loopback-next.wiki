- [Spike: LoopBack + Native TypeScript](#spike-loopback--native-typescript)
- [Testing your LoopBack app](#testing-your-loopback-app)
- [Routing](#routing)
- [Request routing](#request-routing)
- [New dev stack](#new-dev-stack)
  - [New Stack](#new-stack)
  - [Considerations](#considerations)
    - [VS Code](#vs-code)
    - [Cucumber](#cucumber)
    - [TypeScript Definitions](#typescript-definitions)
- [Model repository controller](#model-repository-controller)
- [DI](#di)
- [Custom per request context for controllers](#custom-per-request-context-for-controllers)
- [Context design](#context-design)
  - [Current e2e](#current-e2e)
  - [Prototype](#prototype)

## Spike: LoopBack + Native TypeScript

This wiki entry documents our findings during the spike to rewrite / introduce TypeScript into LoopBack as a `first class citizen`. We will outline the experience we had doing so below and provide suggestions for next steps.

### **To native or not to native that is the question.**

When adopting TypeScript we have two choices:

 - native - or rewrite LoopBack in TypeScript
 - userland - document and support TypeScript in user apps


#### **Native**

Pros
 - Dog fooding / practice what we preach
 - Easier for everyone to grok source code
 - Forces us to recommend and use the same best practices
 - Prior art for Dependency Injection
 - Documentation improvements with ts doc generation
 - Could still support vanilla JS without much effort
 - Take advantage of new features without compilation (see: `ts-node`)
 - Intellisense everywhere (eg. in all loopback modules and userland apps)
 - Dev time checking everywhere (eg. typeos checked, linting ensured without tooling)
 - `async` and `await` everywhere 
 - annotations


Cons
 - Learning curve for TypeScript and its env's (eg. VS: Code)
 - Introducing large breaking changes
 - New programming model (eg. much more of a focus on OO)
 - Not so common in node.js
 - Major refactor / rewrites required
 - Some tooling is flaky (eg. vs code on mac os sierra)
 - Sooooo many classes / much more Java like (in the bad sense)
 - Missing typings for `dirty-chai` - see https://github.com/prodatakey/dirty-chai/issues/21

Additional concerns from https://github.com/strongloop/loopback-next/issues/6

 - [ ] We want 3rd party packages to be able to contribute models/controllers. How to handle access to base Model/Class from those packages? See https://github.com/strongloop/loopback-next/issues/6#issuecomment-272437653
 - [ ] Are static methods inherited in ES6/TypeScript classes? In the current design, most data-access methods are static, i.e. MyModel.create, and inherited from base PersistedModel.
 - Performance impacts: Promises seems to add 2x runtime overhead to callbacks. Async/await adds 3-5x overhead on top of raw Bluebird promises.

#### **Userland**

Pros
 - Allows us to claim another language
 - Much simpler to implement (mostly documentation and ts def file generation)
 - No major refactor required


Cons
 - The typescript support would only be for the framework, not your app.
 - Users have to be aware that TypeScript isn't natively supported
 - Users need to figure out how to use TypeScript on your own (with help of docs)
 - Users need to figure out a complex build setup
 - Documentation will likely be lacking as we won't be thinking about TS use cases
 - Only surface deep advantages (eg. code completion for loopback methods)
 - No help with building your application / best practices
 - Large manual documentation effort (examples in javascript + typescript)


## Testing your LoopBack app

Goals for testing / DI design:

 - Simple to understand for junior developers
 - No need to understand the inner workings of the DI framework to define / use deps
 - Easily create / generate / write API tests


TODO:

 - Define initial documentation for "how to test loopback next apps"


```ts
// loopback/src/TestClient.ts
export class TestClient {
  constructor(@inject(Application) app : Application) {

  }
}

// Define the fixture app for specific cases
import {Application, Server} from 'loopback';
import {UserController, HealthController} from './controllers';

export class CodeHubApplication extends Application {
  constructor() {
    super();

    const app = this;
    app.controller(UserController);

    app.bind('userId').to(42);

    app.bind('servers.http.enabled').to(true);
    app.bind('servers.https.enabled').to(true);
  }

  private _startTime : Date;

  async start() {
    this._startTime = new Date();
    const server = new Server();
    server.bind('applications.code-hub').to(this);
    return server.start();
  }

  info() {
    return {
      uptime: Date.now() - this._startTime.getTime(),
    };
  }
}


// tests/int/HelloController.test.ts


export class HelloControllerTestSuite {
  constructor(
    @inject(TestClient) public client : TestClient,
  ) {
    const request = this.client.get('/hello');
    describe('HelloController', () => {
      describe('GET /hello', () => {
        const client;
        const app;
        it('should return the right message', () => {
          request.query.msg = 'hello';
          const response = await request.send();
          expect(response.body.msg).to.eql('hello world');
        });
      })
    })
  }
}


// js

const suite = module.exports = function(request) {
  describe('HelloController', () => {
    describe('GET /hello', () => {
      const client;
      const app;
      it('should return the right message', () => {
        request.query.msg = 'hello';
        const response = await request.send();
        expect(response.body.msg).to.eql('hello world');
      });
    })
  })
}
suite.dependencies = [Client];
```

## Routing

For things we want app devs to customize, we should be injecting behaviour/strategy, not re-binding values. That way the code implementing the actual (business) logic can stay decoupled from our IoC container (`ctx.bind`).

For example:
 - In order to customize the operation arguments, the developer should rebind the strategy we use to compute the arguments inside the router. They should not be rebinding getter functions for OPERATION_ARGS bindings.

Miroslav sees two approaches:
 1. customize at individual function level (parse args, lookup operation name, etc.)
 2. customize at more coarse-grained level, e.g. define a Strategy class/interface for customizing Router's behaviour, where the class/interface provides public methods implementing individual strategy functions from above.

~~I think the second option is better, because it makes it easier to inject dependencies via class constructors, cache class instances, etc. If we take the function-level approach, then we have to deal with DI and caching manually, which creates too many levels of inception.~~

---

TODO: clean up the bottom, make the code examples more concise

**Class-based customization**

Raw code - clean me up please!

```ts
    class LoopBackParser extends SwaggerParser {

      constructor(private swagger){}

      parseArgs(req) {
        const args = super.parseArgs(req);
        // massage args
        return args;
      }

      validateArgs(req, args) {
        super.validateArgs(req, args);
        // extra validation - call 3rd party postal address validation service
      }
    }


    // THIS IS WHAT WE WANT TO BIND
    app.bind('RequestParser').to(LoopBackParser);

    // SOMEWHERE IN APP/SERVER
    app.bind('LoopBackRouter').to(LoopBackRouter);
    app.bind('routerInstance').to(() => { app.createInstance('LoopBackRouter'); });

    // INSIDE CONTEXT 
    Context.createInstance(ctorBindingKey: string) {
      const Ctor = this.get('LoopBackRouter');
      const args = [];
      for (argMeta of Reflect.metadata for Ctor arguments) {
        args.push this.get(argMeta.inject); // .inject was set via @inject
      }
      return Ctor.apply(new what?, args);
    }

    // THE ROUTER IMPLEMENTATION
    class SwaggerRouter {
      constructor(
        @inject(SPEC) private spec: SwaggerObject,
        @inject('RequestParser') private parser: RequestParser) {
      }

      handle(req, res) {
        const args = parser.parseArgs(req);
        const validationResult = await parser.validateArgs(req, args);
        // etc.
      }
    }
 ```

**Function-based customization**

Raw code - clean me up please!

```ts
    // EXAMPLE of doing DependencyInjection with IoC at function-level 

    // default
    app.bind(OPERATIONS_ARGS_PARSER).toDynamic(() => SwaggerRouter.parseOperationArgs(app.get(SPEC))).memoize();
    app.bind(SPEC).onChange(() => app.bind(OPERATION_ARGS_PARSER).invalidateCache());

    // customization
    app.bind(OPERATION_ARGS_PARSER).toDynamic(() => {
      const spec = app.get(SPEC);
      const defaultParser = SwaggerRouter.createArgsParser(spec)
      return function customizeArguments => {
        const args = defaultParser(req);
        massage(args);
        return args;
      };
    });

    // PROPOSED SUGAR API
    app.rebindToDynamic(OPERATION_ARGS_PARSER, (ctx, oldGetter) => {
      // returns whatever OPERATION_ARGS_PARSER was bind to previously
      const defaultParser = oldGetter();

      return function customizeArguments(req) {
        const args = defaultParser(req);
        massage(args);
        return args;
      };
    });

    // WHAT WE ARE MISSING BTW - INJECT PARAMETERS TO DYNAMIC GETTER FUNCTIONS
    app.bind('API_VERSION').toDynamic(
      (@inject spec: SwaggerObject) => spec.info.version
    );

    // ROUTER IMPLEMENTATION
    class SwaggerRouter {
      constructor(
        @inject(SPEC) private spec: SwaggerObject,
        @inject('OPERATIONS_ARGS_PARSER') private parseArgs?: (req: Request) => Object),
        @inject(...) private validateArgs?: (req, args) => ValidationResult) {

        if (!parseArgs)
          parseArgs = SwaggerRouter.createArgsParser(spec);
        if (!validateArgs)
          validateArts = SwaggerRouter.createArgsValidator(spec);
      }

      handle(req, res) {
        const args = parseArgs(req);
        const validationResult = await validateArgs(req, args);
        // etc.
      }
    }
```

---

Full unprocessed notes from our chat:

```
const app = new Application();
    app.bind(Bindings.AUTHORIZATION).to(() => {
      const ctx = this;

      const args = ctx.get(OPERATION_ARGS);


      const role = await ctx.get('currentUser.role');

      const operation = ctx.get(OPERATION); // <====

      const acl = ctx.get('${operation.name}.acl'); // <====


      for (ctrl of acl) {

        if (ctrl.denies(role) || ctrl.denies(ctx)) return ctrl.denial(ctx);

      }

      return new Authorization(Authorization.DENY, 'you do not have permission to...');

    });


    http.createServer((req, res) => {

      app.get(OPERATION);

      router.invoke = () => {

      }

    });

http.createServer handler fn

    router.handle

    NO METADATA AVAILABLE YET

    figure out request metadata (atomic step)

    parse path & path parameters

    look up the controller & method

    parse input parameters to build args array

    METADATA FOR CTX AVAILABLE HERE

    router.invoke

    INVOKE CUSTOM EXTENSIONS

    Controller.method(args)


    LoopBackSwaggerRouter extends SwaggerRouter {

      invoke: function(Controller, method, args) {

        // enhance per-invocation context

        ctx.bind(OPERATION_ARGS, args);

        ctx.bind(OPERATION, method);

        ctx.bind(OPERATION_NAME, Controller.name + '.' + method.name);

           
        c authorize, etc.

        const result = await super.invoke(Controller, method, args);

         // perform any post-processing

      }

    }


    class LoopBackParser extends SwaggerParser {

      constructor(private swagger){}

      parseArgs(req) {

        const args = super.parseArgs(req);

        // massage args

        return args;

      }
      

      validateArgs(req, args) {

        super.validateArgs(req, args);

        // extra validation - call 3rd party postal address validation service

      }

    }


    // THIS IS WHAT WE WANT TO BIND

    app.bind('RequestParser').to(LoopBackParser);


    // SOMEWHERE IN APP/SERVER

    app.bind('LoopBackRouter').to(LoopBackRouter);

    app.bind('routerInstance').to(() => { app.createInstance('LoopBackRouter'); });


    // INSIDE CONTEXT 

    Context.createInstance(ctorBindingKey: string) {

      const Ctor = this.get('LoopBackRouter');

      const args = [];

      for (argMeta of Reflect.metadata for Ctor arguments) {

        args.push this.get(argMeta.inject); // .inject was set via @inject

      }

      return Ctor.apply(new what?, args);

    }


    // INJECT BEHAVIOUR (STRATEGY), NOT VALUES        

    class SwaggerRouter {

      constructor(@inject('RequestParser') private parser: RequestParser) {

      }

    }

  
  
  class 

    new SwaggerRouter({

      parseArgs: (req, swagger) => { // someth

    app.bind(OPERATION_ARGS).toDynamic(() => {

      // call binding function from before my customization

      // this fn may have been already customized by somebody else

      const args = await super();

      // do our customization

      massage(args, this.get('req'));

      // return the result

      return args;

    });


    -- UPDATED BY MIROSLAV --

    -- FOR THINGS WE WANT TO CUSTOMIZE: INJECT BEHAVIOUR (STRATEGY), NOT VALUES --


    // Bad - rebinding values - this cannot be injected via DependencyInjection/IoC

    // because values are not dependencies of SwaggerRouter

    // They are computed by the router as part of router's job,

    // they are intermediate output of router.

    ctx.bind(OPERATION_ARGS).to({ id: 1, name: 'Jane' });


    // Good - rebinding behaviour - this can be injected

    // Because behaviour/stragegy is what the router depends on.

    // The strategy determines how the router works under the hood

    ctx.bind(OPERATION_ARGS_PARSER).to((req) => {

      return { id: 1, name: 'Jane' };

    });

        
    // EXAMPLE of doing DependencyInjection with IoC at function-level 

    // Too many levels of inception, Miroslav prefers class-based design

    // shown a bit above

    // default

    app.bind(OPERATION_ARGS_PARSER_BUILDER).toDynamic(() => app.get('OPERATION_ARGS_PARSER'));

    app.bind(OPERATIONS_ARGS_PARSER).toDynamic(() => SwaggerRouter.parseOperationArgs(app.get(SPEC))).memoize();

    app.bind(SPEC).onChange(() => app.bind(OPERATION_ARGS_PARSER).invalidateCache());


    // customization

    app.bind(OPERATION_ARGS_PARSER).toDynamic(() => {

      return (req) => {

        const args = SwaggerRouter.parseOperationArgs(spec, req);

        massage(args);

        return args;

      };

    });

    class SwaggerRouter {

      constructor(@inject('OPERATION_ARGS_PARSER_BUILDER') private parserBuilder:

         (spec: SwaggerObject) => (req: Request) => Object {

      }

    }
```

## Request routing

![](https://raw.githubusercontent.com/strongloop/loopback-next/master/docs/img/request%20routing.png?token=AAcNlE8Eaj2TeAjYAb3OOjVOelophNrRks5Ypy5zwA%3D%3D)


**Design Time**

The design time `APIDefinition` is a super-set of the OpenAPI specification. This allows you to define your APIs using vanilla swagger, and also use additional capabilities provided by LoopBack.

 - `Find` - the name of the `Controller` method to handle the implementation of this operation (endpoint).
 - `Notes` - the response description of the data returned by the operation and how it maps to the `return` of the `Controller` method. Eg. which status code it should respond with.

**Run Time**

Requests are routed using the API definition's `baseUrl` and the operation's `verb` and `path`. In the diagram above, the `baseUrl` is `/the/notes` and the operation verb and path are `GET /`.

## New dev stack

For now this is a scratch pad to jot down notes as we are implementing/refactoring 4.x. This will likely evolve into actual documentation. For now its a way to keep track of details, pain points, pros/cons, etc of the new dev stack.

### New Stack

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

### Considerations

Candidate|Description
---|---
https://greenkeeper.io/|Keeping packages up to date


#### VS Code

 - On MacOS 10.12 (Sierra) VS Code 1.8 crashes on startup for @ritch, had to install 1.9 (dev preview). [details in this issue](https://github.com/Microsoft/vscode/issues/18521)
 - Committing `.vscode/settings.json` and `.vscode/launch.json` means we can share useful editor settings.
 - Extensions to look at:
  - gherkin syntax highlighting
  - gherkin indent (makes writing gherkin much less painful)

#### Cucumber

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

#### TypeScript Definitions

```
# just install the @types def package
npm install --save-dev @types/node
```

## Model repository controller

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

## DI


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

## Custom per request context for controllers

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

## Context design

### Current e2e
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

### Prototype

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