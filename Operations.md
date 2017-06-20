An Operation is the mapping between your API endpoints and your JavaScript implementation. It tells LoopBack which function to `invoke()` given an HTTP request.

Operations consist of:
 - a url
 - a set of OpenAPI params
 - a verb
 - a set of OpenAPI responses
 - a function to execute

## Defining Operations without Controllers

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

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Sequence) | [Next](https://github.com/strongloop/loopback-next/wiki/Controllers)