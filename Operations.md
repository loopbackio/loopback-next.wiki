An Operation is the mapping between your API endpoints and your JavaScript implementation. It tells LoopBack which function to `invoke()` given an HTTP request.

## Defining Operations

The example below defines an operation that will be invoked for `GET /`.

```js
const app = new Application();

const spec = {params: {name: 'string', source: 'query'}};
const operation = new Operation('get', '/', spec, (sequence) => {
  const {name} = sequence.parseParams();
  sequence.send(`hello ${name}`);
});
app.operation(operation);

app.start();
```

## Defining Operations with API Specifications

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
}

function greet(sequence) {
  const {name} = sequence.parseParams();
  sequence.send(`hello ${name}`);
}

app.api(spec);
```

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Sequence) | [Next](https://github.com/strongloop/loopback-next/wiki/Controllers)