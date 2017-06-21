- an abstraction of all the dependencies in your application
- context is how loopback "manages" everything (registry of all artifacts, state, dependencies, classes, etc)
- like a global registry for anything and everything in your app

Why is it important to you?
- Anytime you want "something" in any of your classes, you can ask LoopBack to get it for you
- You can use the context as a way to give loopback more "info" so that other dependencies in your app may retrive it (ie. a centralized place/global builtin/in-memory storage mechanism)
- LoopBack supports two types of context: Application-level and Sequence-level.

### Application level context (global)
- stores all the initial and modified app state throughout the entire life of the app (while the process is alive)
- Generally configured when the application is created (though other things may modify things in the context while alive/running)

Here is a simple example:

```
const Application = require('@loopback/core').Application;
const app = new Application(); // `app` is a "Context"
class MySequence { ... }
app.sequence(MySequence);
```

In this case, you are using our sequence sugar/helper to register a new default sequence. The important point to note is `MySequence` is actually registered into the Application Context (`app` is a [[Context]]).

### Sequence level context (request)
- dynamically created for each incoming server request
- extends the application level context (to give you access to application level dependencies during the request/response lifecycle)
- is garbage collected once the response is sent

Let's see this in action:

```
class MySequence extends Sequence() {
  run(request, response) { // we provide the value for convenience
    const req = this.ctx.getSync('http.request'); // but it is still available in the sequence/request context
  }
}
```

As you can see from the example above, LoopBack's context makes it easy to store and fetch data and references to your application's dependencies. 

## Bindings

- Concept of keys
- Tags when binding

## Finding

- Get
- GetSync
- Get Binding
- Glob support
- Finding by key (find)
- Finding by tag

## Injection

Not sure if we should go into this yet

- Binding allows us to do fancy things like DI via the provided metadata

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Hello-World) | [Next](https://github.com/strongloop/loopback-next/wiki/Routes)