A `Sequence` controls how an `Application` produces responses for requests by composing "actions". 

```js
app.sequence((sequence) => {
  const spec = {params: {name: 'string', source: 'query'}};
  const params = sequence.parseArgs(spec);
  sequence.send(`hello ${params.name}`);
});
```

This is an example `Sequence` that responds to every HTTP request with `hello $name` (eg. `GET /?name=bob => 'hello bob'`).

`Sequences` can also be implemented as classes that extend the default `Sequence` class.

```ts
class MySequence extends Sequence {
  run() {
    const spec = {params: {name: 'string', source: 'query'}};
    const params = this.parseArgs(spec);
    this.send(`hello ${params.name}`);
  }
}
``` 

## Action Interfaces

In the example above, `spec` conforms to the `APISpecification` interface. When building sequences, you should only be using values that conform to the Action Interfaces defined by LoopBack:

 - `Route`
 - `Request`
 - `Response`
 - `OperationRetVal`
 - `Params`
 - `OpenAPISpec` (spec) 

## Sequence Actions

Sequence Actions are JavaScript functions that operate on a standard set of objects that conform to LoopBack's Action Interfaces. This means you can compose simple Sequence Actions into complex `Sequence`s. Below is an example that uses several built in Sequence Actions:

```ts
class MySequence extends Sequence {
  async run() {
    const route = this.findRoute();
    const params = this.parseParams(route);
    const result = await this.invoke(route, params);
    await this.send(result);
  }
}
```

 - `findRoute()`
 - `parseArgs()`
 - `invoke()`
 - `sendResponse()`

Sequence Actions must accept or return one or more of these value types. This ensures that Sequence Actions can easily compose into complex `Sequences`.


## Using a Sequence

The contract of a `Sequence` is simple: it must produce a response to a request. How it produces that response is up to your implementation. This allows you to compose Sequence Actions to produce responses specific to your
 requirements. For trivial use cases you can use the default `Sequence`, shown below.

```ts
class DefaultSequence extends Sequence {
  async run(request, response) {
    try {
      const {controllerName, methodName, spec, pathParams} = this.findRoute(request);
      const args = this.parseArgs(spec, request, pathParams);
      const result = await this.invoke(controllerName, methodName, args);
      await this.sendResponse(result);
    } catch(err) {
      await this.sendError(err);
    }
  }
}
```

## Custom Sequences

By default, the `Application` provides a default sequence for simple use cases. Below is an example of how to use a custom `Sequence`.

```js
import {Application} from '@loopback/core';

const app = new Application({
  sequence: MySequence // see example above
});
```

This example shows a basic `Sequence` implementation:

```ts
class MySequence extends Sequence {
  async run(request, response) {
    console.time('request time');
    await super.run(); // see run() from DefaultSequence above
    console.timeEnd('request time'); // => request time: 0.155ms
  }
}
```

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Context) | [Next](https://github.com/strongloop/loopback-next/wiki/Routes)