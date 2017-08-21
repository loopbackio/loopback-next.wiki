**Contents**

- [What is a Sequence?](#what-is-a-sequence)
- [Elements](#elements)
- [Actions](#actions)
- [Custom Sequences](#custom-sequences)

See also [[Sequence (Advanced)]].

## What is a Sequence?

A `Sequence` is a stateless grouping of Actions that allow you to control how an `Application` produces responses for requests.  An application has exactly one sequence.

```js
app.handler((sequence, request, response) => {
  const spec = {parameters: {name: 'string', source: 'query'}};
  const params = sequence.parseParams(request, spec);
  sequence.send(response, `hello ${params.name}`);
});
```

In the following example, we define a `handler` function that uses the `Sequence` to respond to every HTTP request with `hello $name` (eg. `GET /?name=bob => 'hello bob'`).

```js
class MySequence extends DefaultSequence {
  // this is the same as using `app.handler(handle)`
  handle(request, response) {
    const spec = {params: {name: {type: 'string', in: 'query'}}};
    const params = this.parseParams(request, spec);
    this.send(response, `hello ${params.name}`);
  }
}
``` 

The contract of a `Sequence` is simple: it must produce a response to a request. Creating your own `Sequence` gives you full control over how your `Application` handles requests and responses. The `DefaultSequence` looks like this:

```js
class DefaultSequence {
  async handle(request, response) {
    try {
      const route = this.findRoute(request);
      const params = this.parseParams(request, route);
      const result = await this.invoke(route, params);
      await this.send(response, result);
    } catch(err) {
      await this.reject(response, err);
    }
  }
}
```

### Review questions

> NOTE: Below is from [[Documentation-outline-(old)#sequences]]

How to create a basic `Sequence`:
- Find controller methods based on routes / API specs.
- Parse and validate arguments from the request URL, headers, and body.
- Invoke controller method.
- Serialize the result (typically to JSON) and write HTTP response data.
- Send errors as needed.

## Elements

In the example above, `route`, `params`, and `result` are all Elements. When building sequences, you use LoopBack Elements to respond to a request:

- [`Route`](http://apidocs.strongloop.com/loopback-next/Routes) // missing API docs link
- [`Request`](http://apidocs.strongloop.com/loopback-next/Request) // missing API docs link
- [`Response`](http://apidocs.strongloop.com/loopback-next/Response) // missing API docs link
- [`OperationRetVal`](http://apidocs.strongloop.com/loopback-next/OperationRetVal) // missing API docs link
- [`Params`](http://apidocs.strongloop.com/loopback-next/Params) // missing API docs link
- [`OpenAPISpec`](http://apidocs.strongloop.com/loopback-next/OpenAPISpec) // missing API docs link
- [`OperationError`](http://apidocs.strongloop.com/loopback-next/OperationError) // (TBD) missing API docs link
- [`OperationMeta`](http://apidocs.strongloop.com/loopback-next/OperationMeta) // (TBD) missing API docs link
- [`OperationRetMeta`](http://apidocs.strongloop.com/loopback-next/OperationRetMeta) // (TBD) missing API docs link

## Actions

Actions are JavaScript functions that only accept or return `Elements`. Since the input of one action (an Element) is the output of another action (Element) you can easily compose them. Below is an example that uses several built-in Actions:

```js
class MySequence extends DefaultSequence {
  async handle(request, response) {
    // findRoute() produces an element
    const route = this.findRoute(request);
    // parseParams() uses the route element and produces the params element
    const params = this.parseParams(request, route);
    // invoke() uses both the route and params elements to produce the result (OperationRetVal) element
    const result = await this.invoke(route, params);
    // send() uses the result element
    await this.send(response, result);
  }
}
```

## Custom Sequences

Most use cases can be accomplished with `DefaultSequence` or by slightly customizing it:

```js
class MySequence extends DefaultSequence {
  log(msg) {
    console.log(msg);
  }
  async handle(request, response) {
    this.log('before request');
    await super.handle(request, response);
    this.log('after request');
  }
}
```

In order for LoopBack to use your custom sequence, you must register it when constructing your `Application`:

```js
import {Application} from '@loopback/core';

const app = new Application({
  sequence: MySequence
});

// or
app.sequence(MySequence);
```


---

[Prev](https://github.com/strongloop/loopback-next/wiki/Hello-world) | [Next](https://github.com/strongloop/loopback-next/wiki/Operations)