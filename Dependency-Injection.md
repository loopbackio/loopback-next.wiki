## Introduction

[Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) is a technique where the construction of dependencies of a class or function is separated from its behavior, in order to keep the code [loosely coupled](https://en.wikipedia.org/wiki/Loose_coupling).

For example, the Sequence Action `authenticate` supports different authentication strategies (e.g. HTTP Basic Auth, OAuth2, etc.). Instead of hard-coding some sort of a lookup table to find the right strategy instance, `authenticate` uses dependency injection to let the caller specify which strategy to use.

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

Dependency Injection makes the code easier to extend and customize, because the dependencies can be easily rewired by the application developer. It makes the code easier to test in isolation (in a pure unit test), because the test can inject a custom version of the dependency (a mock or a stub). This is especially important when testing code interacting with external services like a database or an OAuth2 provider. Instead of making expensive network requests, the test can provide a lightweight implementation returning pre-defined responses.


## Flavors of Dependency Injection

LoopBack supports two kinds of dependency injection:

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

Property injection is usually used for optional dependencies which are not required for the class to function or for dependencies that have a reasonable default.

```ts
class InfoController {
  @inject('logger')
  logger: Logger = ConsoleLogger();

  status() {
    this.logger.info('Status endpoint accessed.');
    return {pid: process.pid};
  }
```

## Additional resources

 - [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) on Wikipedia
 - [Dependency Inversion Principle](https://en.wikipedia.org/wiki/Dependency_inversion_principle) on Wikipedia

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Context) | [Next](https://github.com/strongloop/loopback-next/wiki/Repositories)