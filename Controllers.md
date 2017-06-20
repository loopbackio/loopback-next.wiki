A `Controller` is a class that group methods that implement related business logic. `Controllers` only operate on processed input and abstractions of backend services / databases.


# Controller Method Operations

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

You should use Controllers to group related functionality into a single class.

# Routing to Controllers

There are several ways to define `Routes` to Controller methods. The first example defines a route to the Controller without any magic.

```js
app.route('/greet', {params: {name: 'string', source: 'query'}}, MyController, 'greet');
```

Decorators allow you to annotate your Controller methods with routing metadata, so LoopBack can call the `app.route()` function for you.

```js
class MyController {
  @get('/greet', {params: {name: 'string', source: 'query'}})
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
        params: {name: 'string', source: 'query'}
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
        params: {name: 'string', source: 'query'}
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

# Decorators
- A way to give LBN hints to your intent when executing a delegate fn/controller method

For example, if you need authentication for certain operations (controller method invocations):

```
class HelloController {
  @authenticate // delegate fn/controller method metadata
  secureGreet(name) {
    return `secure hello ${name}`;
  }
}
```

The above route tells LBN, this route should use authentication by "hinting" with the `@authenticate` decorator. We recommend using TS (or Babel) to get decorator support (just set up your [TS]()/[Babel]() config accordingly).

If you are stuck with ES5, you can still use decorators in a less-fancy way:

```
const api = require('@loopback/core').api;
const spec = require('./controllers/my-controller.spec');

api(spec);
class HelloController {
  ...
}
```

The exhaustive list of decorators can be found in the [[decorators glossary]].

# Controller methods
- When writing up your business logic, you may need information only available from the req context (eg. routes, params, etc). LBN provides these to do you dynamically when invoke() is called in the Sequence so you can use the data from the elements in your business logic.

```
class HelloController {
  greet(name) {
    return `hello ${name}`; // name (data from the params element) is provided by loopback
  }
}
```

Notice there is only business logic in the controller methods. We recommend keeping controller methods decoupled from pre/postprocessing code (which should be in the sequence instead) to make things easy to test.

# `async/await`

- optional/situational, you can use it if you want or not (eg. await invoke() vs invoke()) depending on what your controller method does
- 

## Decorators
- typescript or babel
- @get
- @api
- @authenticate

## Other Stuff
- writing controller methods
  - params, route
  - when to use async
- using the sequence that invoked your controller

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Routes)