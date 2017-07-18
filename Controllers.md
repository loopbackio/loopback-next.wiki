A `Controller` is a class that group methods that implement related business logic. `Controllers` only operate on processed input and abstractions of backend services / databases.


# Operations

In the previous Operation example, the `greet()` operation was defined as a plain JavaScript function. The example below shows this as a Controller method.

```js
// plain function Operation
function greet(name) {
  return `hello ${name}`;
}

// Controller method Operation
class MyController {
  greet(name) {
    return `hello ${name}`;
  }
}
```

# Routing to Controllers

This is a basic API Specification used in the following examples.

```js
const spec = {parameters: [{name: 'name', type: 'string', in: 'query'}]};
```

There are several ways to define `Routes` to Controller methods. The first example defines a route to the Controller without any magic.

```js
app.route('get', '/greet', spec, MyController, 'greet');
```

Decorators allow you to annotate your Controller methods with routing metadata, so LoopBack can call the `app.route()` function for you.

```js
class MyController {
  @get('/greet', spec)
  greet(name) {
  }
}
```

# Specifying Controller APIs

For larger LoopBack applications, you can organize your routes into API Specifications using the OpenAPI specification.

```js
app.api({
  baseURL: '/',
  paths: {
    '/greet': {
      get: {
        parameters: [
          {name: 'string', type: 'string', in: 'query'}
        ],
        'x-operation-name': 'greet',
        'x-controller': 'MyController'
      }
    }
  } 
});
app.controller(MyController);
```

The `@api` decorator allows you to annotate your Controller with a specification, so LoopBack can call the `app.api()` function for you.

```js
@api({
  baseURL: '/',
  paths: {
    '/greet': {
      get: {
        parameters: [
          {name: 'string', type: 'string', in: 'query'}
        ],
        'x-operation-name': 'greet',
        'x-controller': 'MyController'
      }
    }
  } 
})
class MyController {
  greet(name) {
  }
}
```

# Writing Controller Methods

Below is an example Controller that uses several built in helpers (decorators). These helpers give LoopBack hints about the Controller methods.

```js
class HelloController {
  constructor() {
    this.messages = new Repository('messages');
  }
  @get('/messages')
  @param.query.number('limit')
  list(limit = 10) {
    if (limit > 100) limit = 100; // your logic
    return this.messages.find({skip, limit});
  }
}
```

- A `Repository` is LoopBack's database abstraction. See here for more.
- `@post('/messages')` creates the `Route` for the Operation using `app.route()`.
- `@param.query.number` adds a `number` param with a source of `query`.

> Change above example to use @inject instead, ie. store some messages in app.bind('message').to('something');
>
> Then we can talk about Context next.

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Routes) | [Next](https://github.com/strongloop/loopback-next/wiki/Context)