A `Context` is a ... representation of state, a place to store references to dependencies? etc. In the case of LoopBack, the first level of context/scope is at the app level. For example:

```
const app = new Application(); // Application itself a "Context"
app.bind('hello').to('world');
console.log(app.get('hello')); // => world
```

As you can see from the example above, LoopBack's context provides an easy to store and fetch data and references to your application's dependencies. 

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

[Prev](https://github.com/strongloop/loopback-next/wiki/Hello-World) | [Next](https://github.com/strongloop/loopback-next/wiki/Sequences)