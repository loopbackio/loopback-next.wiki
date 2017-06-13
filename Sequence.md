# Sequence

## What is a Sequence?

A `Sequence` allows you to control exactly how your `Application` produces responses for requests by composing "actions" provided by `@loopback/core` and other `Component`s. The simplest possible example `Sequence` responds to every request with `hello world` using the `sendResponse` action.

```ts
class MySequence extends Sequence {
  run() {
    this.writeResponse(200, 'hello world');
  }
}
``` 

## Sequence Actions

Sequence Actions are JavaScript functions that operate on a standard set of objects, allowing you to compose them together into `Sequence`s. Below is an example that uses several built in Sequence Actions:

 - `findRoute()`
 - `parseArgs()`
 - `invoke()`
 - `sendResponse()`

```ts
import {Sequence, injectInvoke, injectSendResponse, injectParseArgs, injectFindRoute} from '@loopback/core';

class MySequence extends Sequence {
  constructor(
    public @injectFindRoute() findRoute,
    public @injectParseArgs() parseArgs,
    public @injectInvoke() invoke,
    public @injectSendResponse() sendResponse
  ) {}

  async run(request, response) {
    const {controllerName, methodName, spec, pathParams} = this.findRoute(request);
    const args = this.parseArgs(spec, request, pathParams);
    const result = await this.invoke(controllerName, methodName, args);
    await this.sendResponse(result);
  }
}
```

## Using a Sequence

By default, the `Application` provides a default sequence that can be used for simple use cases. Below is an example of how to use a custom `Sequence`.

```js
import {Application} from '@loopback/core';

const app = new Application({
  sequence: MySequence // see example above
});
```

## Creating a Basic Sequence

The contract of a `Sequence` is simple. You must produce a response. How you produce that response is up to your implementation. This allows you to compose LoopBack core methods along with other `Component`s however makes sense for your application.

This example shows a basic `Sequence` implementation:

 - Determine the route / endpoint for the request
 - Parse the request into usable method arguments
 - Produce a result by invoking the controller method based on the route
 - Serialize the result to the response
 - Catch any errors along the way and serialize those errors to the response

```ts
class MySequence extends Sequence {
  constructor(
    public @injectFindRoute() findRoute,
    public @injectParseArgs() parseArgs,
    public @injectInvoke() invoke,
    public @injectSendResponse() sendResponse,
    public @injectSendError() sendError
  ) {}

  async run(request, response) {
    try {
      // Find the endpoint/route
      // Throws HttpErrors.NotFound when there is no route matching the request method and path
      const {controllerName, methodName, spec, pathParams} = this.findRoute(request);
      
      // Parse and validate the arguments (path, body, headers, etc)
      // Throws HttpErrors.UnprocessableEntity when some of 
      // the parameters are not valid.
      const args = this.parseArgs(spec, request, pathParams);
      
      // Invoke the controller method
      const result = await this.invoke(controllerName, methodName, args);
      
      // Serialize the result (typically to JSON) and write HTTP response data
      await this.sendResponse(result);
    } catch(err) {
      // Any of the steps above can fail the request
      // by throwing an Error (returning a rejected promise)
      // The Sequence must decide how to handle that error.
      await this.sendError(err);
    }
  }
}
```

## Routing **Advanced**

Custom `Sequence`s allow you to control exactly how requests are routed to endpoints such as `Controller` methods, plain JavaScript functions, express applications, etc. 

This example demonstrates determining which endpoint (controller method) to invoke based on an API specification.

```ts
import {findRoute} from '@loopback/core'

const API_SPEC = {
  basePath: '/',
  paths: {
    '/greet': {
      get: {
        'x-operation-name': 'greet'
      }
    }
  }
};

class MySequence extends Sequence {
  constructor(
    public @injectFindRoute() findRoute,
    public @injectSendResponse() sendResponse
  ) {}
  async run(request) {
    const {methodName} = this.findRoute(request, API_SPEC);
    await this.sendResponse(methodName); // => greet
  }
}
```

## Parsing Requests (WIP)

Parsing and validating arguments from the request url, headers, and body.

## Invoking controller methods (WIP)

 - How to use `invoke()` in simple and advanced use cases.
 - Explain what happens when you call `invoke()`
 - Mention caching use case
 - Can I call invoke multiple times?

## Writing the Response (WIP)

 - Must call `sendResponse()` exactly once
 - Streams?

## Sending errors

 - try/catch details

## Keeping your Sequences

 - Try and use existing actions
 - Implement your own version of built in actions
 - Publish reusable actions to npm

