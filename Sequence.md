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

```js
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

Sequence Actions are JavaScript functions that only accept or return values in the list above (Action Interfaces). Conforming to the Action Interface standard allows you to easily compose Sequence Actions into complex `Sequences`. Below is an example that uses several built-in Sequence Actions:

```js
class MySequence extends Sequence {
  async run() {
    const route = this.findRoute();
    const params = this.parseParams(route);
    const result = await this.invoke(route, params);
    await this.send(result);
  }
}
```

## Using a Sequence

The contract of a `Sequence` is simple: it must produce a response to a request. Creating your own `Sequence` gives you full control over how your `Application` handles requests and responses. The default `Sequence` looks like this:

```js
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

Most use cases can be accomplished with the default `Sequence` or by slightly customizing it.

```js
class MySequence extends Sequence {
  log(msg) {
    console.log(msg);
  }
  async run() {
    this.log('before request');
    await this.super.run();
    this.log('after request');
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

```js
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