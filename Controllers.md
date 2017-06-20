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

# Writing Controller Methods

- When writing up your business logic, you may need information only available from the req context (eg. routes, params, etc). LBN provides these to do you dynamically when invoke() is called in the Sequence so you can use the data from the elements in your business logic.

```js
class HelloController {
  greet(name) {
    return `hello ${name}`; // name (data from the params element) is provided by loopback
  }
}
```

Notice there is only business logic in the controller methods. We recommend keeping controller methods decoupled from pre/postprocessing code (which should be in the sequence instead) to make things easy to test.

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Routes)