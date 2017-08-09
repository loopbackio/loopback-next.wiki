A `Route` is the mapping between your API specification and an Operation (JavaScript implementation). It tells LoopBack which function to `invoke()` given an HTTP request.

## Operations

Operations are JavaScript functions that accept Parameters. They can be implemented as plain JavaScript functions or as methods in [[Controllers]].

```js
// greet is a basic operation
function greet(name) {
  return `hello ${name}`;
}
```

## Parameters

`name`, in the example above, is a Parameter. Parameters are values, usually parsed from a `Request` by a `Sequence`, passed as arguments to an Operation. Parameters are defined as part of a `Route` using the OpenAPI specification. They can be parsed from the following parts of the `Request`:

 - `body`
 - `query` string
 - `header`
 - `path` (url)

## Creating Routes

The example below defines a `Route` that will be matched for `GET /`. When the `Route` is matched, the `greet` Operation (above) will be called.

```js
const app = new Application();

const spec = {
  swagger: '2.0',
  info: {
    title: 'greetSpec',
    version: '1.0'
  },
  paths: {
    '/': {
      get: {
        'x-operation-name': greet,
        parameters: [{name: 'name', in: 'query', type: 'string'}],
        responses: {
          '200': {
            description: 'greeting text',
            schema: {type: 'string'},
          }
        }
      }
    }
  }
};
const route = new Route('get', '/', spec, greet);
app.route(route);

app.start();
```

## Declaring Routes with API Specifications

Below is an example [Open API Specification]() that defines the same operation as the example above. This a declarative approach to defining operations.

```js
const spec = {
  swagger: '2.0',
  info: {
    title: 'greetSpec',
    version: '1.0'
  },
  paths: {
    '/': {
      get: {
        'x-operation-name': greet,
        parameters: [{name: 'name', in: 'query', type: 'string'}],
        responses: {
          '200': {
            description: 'greeting text',
            schema: {type: 'string'},
          }
        }
      }
    }
  }
};

app.api(spec);
```

## Invoking Operations using Routes

This example breaks down how `Sequences` determine and call the matching operation for any given request.

```js
class MySequence extends DefaultSequence {
  async handle(request, response) {
    // find the route that matches this request
    const route = this.findRoute(request);

    // params is created by parsing the request using the route
    const params = this.parseParams(request, route);

    // invoke() uses both route and params to execute the operation specified by the route
    const result = await this.invoke(route, params);
    
    await this.send(response, result);
  }
}
```

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Sequence) | [Next](https://github.com/strongloop/loopback-next/wiki/Controllers)