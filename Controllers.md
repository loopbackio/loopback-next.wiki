# maybe prev section
- dig into what invoke does
  - ie. what invoke does -- delegates control to a fn or controller method

# start here
- control is pass off in 2 ways, if fn just run the thing and return control
- the more interesting case is to a controller method

# delegate fn vs controller method

A basic function that takes data from elements and returns an element.

```
function greet(name) {
  return `hello ${name}`;
}
```

A controller method:

```
class HelloController {
  greet(name) {
    return `hello ${name}`;
  }
}
```

Pretty much looks identical, so you can think from a high level that a controller basically helps you group/organize related business logic.

# Controllers
- a way to group/organize business logic in your lbn app
- doesn't care about preprocessing (parsing), postprocessing (writing) as much (ie. operates on results), leaves low level concerns to parser/writer (leave it to the sequence)
- a place to provide operation/delegate fn metadata (ie. this fn/controller method needs authentication)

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