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