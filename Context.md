- an abstraction of all state and dependencies in your application
- Context is what LB uses to "manage" everything
- A global registry for anything/everything in your app (all configs, state, dependencies, classes, etc)

Why is it important to you?

- You can use the context as a way to give loopback more "info" so that other dependencies in your app may retrive it (ie. a centralized place/global builtin/in-memory storage mechanism)
- LoopBack can help "manage" your resources automatically (through [[Dependency Injection]] and decorators)
- You have full access to updated/real-time application+request state at all times

LoopBack supports two types of context: Application-level and Sequence-level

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
  run(request, response) { // we provide these value for convenience (taken from the Context)
    const req = this.ctx.getSync('http.request'); // but it is still available in the sequence/request context
    this.send(`hello ${req.params.name}`)';
  }
}
```

- this.ctx is available to your sequence
- allows you to craft your response using resources from the app in addition to the resources available to the request in real-time (right when you need it)
- `getSync` is one way to get stuff out of the context, there are many others, see [[Retrieve items from the context]]

## Storing and retrieving items from a Context

Items in the Context are indexed via a key and bound to a [[ContextValue]]. A [[ContextKey]] is simply a string value and is used to look up whatever you store along with the key. For example:

```
// app level
const app = new Application();
app.bind('hello').to('world'); // ContextKey='hello', ContextValue='world'
console.log(app.getSync('hello')); // => 'world'
```

In this case, we bind the 'world' string ContextValue to the 'hello' ContextKey. When we fetch the ContextValue via `getSync`, we give it the ContextKey and it returns the ContextValue that was initially bound. The process of registering a ContextValue into the Context is known as [[Binding]]. Sequence level bindings work the same way (shown 2 examples before).

## Dependency Injection

- you add many configs during app boot time

Not sure if we should go into this yet

- Binding allows us to do fancy things like DI via the provided metadata

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Controllers) | [Next](https://github.com/strongloop/loopback-next/wiki/Repostories)