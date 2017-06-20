An Operation is the mapping between your API endpoints and your JavaScript implementation. It tells LoopBack which function to `invoke()` given an HTTP request.

## Creating Operations

```js
// a basic operation implementation
function greet(sequence) {
  const {name} = sequence.parseParams();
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

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Sequence) | [Next](https://github.com/strongloop/loopback-next/wiki/Controllers)