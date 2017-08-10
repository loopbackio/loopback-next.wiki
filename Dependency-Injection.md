## What is Dependency Injection?

[Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) is a technique where the construction of dependencies of a class or function is separated from its behavior, in order to keep the code [loosely coupled](https://en.wikipedia.org/wiki/Loose_coupling).

For example, the Sequence Action `authenticate` supports different authentication strategies (e.g. HTTP Basic Auth, OAuth2, etc.). Instead of hard-coding some sort of a lookup table to find the right strategy instance, `authenticate` uses dependency injection to let the calling code to specify the strategy to use.

```ts
class AuthenticationProvider {
  constructor(@inject('authentication.strategy') strategy) {
    this.strategy = strategy;
  }

  value() {
    // this is the function invoked by "authenticate()" sequence action
    return async (request) => {
      const adapter = new StrategyAdapter(this.strategy);
      const user = await adapter.authenticate(request);
      return user;
    }
  }
}
```

Dependency Injection make the code easier to extend and customize, because the dependencies can be easily rewired by the application developer.

## Why and when to use it?

TBD

## Flavors of Dependency Injection

LoopBack supports to kinds of dependency injection:

 1. constructor injection: the dependencies are provided as arguments of the class constructor.
 2. property injection: the dependencies are stored in instance properties after the class was constructed.

### Constructor injection

This is the most common flavor that should be your default choice. 

```js
class ProductController {
  constructor(@inject('repositories.Product') repo) {
    this.repo = repo;
  }

  async list() {
    return await this.repo.find({where: {available: true}});
  }
}
```
  
### Property injection

Property injection is usually used for optional dependencies which are not required for the class to function, or for dependencies that have a reasonable default.

```ts
class InfoController {
  @inject('logger')
  logger: Logger = ConsoleLogger();

  status() {
    this.logger.info('Status endpoint accessed.');
    return {pid: process.pid};
  }
```

## HOWTOs

TBD