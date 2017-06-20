An Operation is the mapping between your API endpoints and your JavaScript implementation. It tells LoopBack which function to `invoke()` given an HTTP request.

## Creating Operations

```js
// a basic operation implementation
function greet(sequence) {
  const route = sequence.parseRoute(request);
  const {name} = sequence.parseParams(request, route);
  sequence.send(`hello ${name}`);
}
```

The example below defines an operation that will be invoked for `GET /`.

```js
const app = new Application();

const spec = {params: {name: 'string', source: 'query'}};
const operation = new Operation('get', '/', spec, greet);
app.operation(operation);

app.start();
```

## Declaring Operations with API Specifications

Below is an example [Open API Specification]() that defines the same operation as the example above. This a declarative approach to defining operations.

```js
const spec = {
  baseURL: '/',
  paths: {
    '/': {
      get: {
        params: {name: 'string', source: 'query'},
        'x-operation': greet
      }
    }
  }
};

app.api(spec);
```

## Routing with Sequences

This example breaks down how `Sequences` determine and execute the right operation for the request.

```js
class MySequence extends Sequence {
  async run(request, response) {
    // this route is determined by searching all operations
    const route = this.findRoute(request);

    // params is created by parsing the request using the route (and spec)
    const params = this.parseParams(request, route);

    // invoke() uses both route and params to execute the function specified by the operation
    const result = await this.invoke(route, params);
    
    await this.send(response, result);
  }
}
```

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Sequence) | [Next](https://github.com/strongloop/loopback-next/wiki/Controllers)