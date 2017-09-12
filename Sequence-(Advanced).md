## DO NOT EDIT: Moved to [loopback.io](http://loopback.io/doc/en/lb4) as of 12 Sept 2017

## Custom Routing

Custom `Sequence`s allow you to control exactly how requests are routed to endpoints such as `Controller` methods, plain JavaScript functions, express applications, etc. 

This example demonstrates determining which endpoint (controller method) to invoke based on an API specification.

```ts
import {findRoute} from '@loopback/core'

const API_SPEC = {
  basePath: '/',
  paths: {
    '/greet': {
      get: {
        'x-operation-name': "greet",
        responses: {
          200: {
            description: "greeting text",
            schema: { type: "string" }
          }
        }
      }
    }
  }
};

class MySequence extends DefaultSequence {
  async run(request) {
    const {methodName} = this.findRoute(request, API_SPEC);
    await this.sendResponse(methodName); // => greet
  }
}
```

## Using Sequence Actions

How to use non-core Sequence Actions (authenticate, authorize, log, debug, etc).

## Query String Params (TBD)

How to get query string param values.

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

