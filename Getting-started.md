Here is the most basic LoopBack.next application:

```js
import {Application} from '@loopback/core';

const app = new Application();
app.handler((sequence, request, response) => {
  sequence.send(response, 'hello world'));
});

(async function start() {
  await app.start();
  console.log(`The app is running on port ${app.getSync('http.port')}`);
})();
```

The example above creates an `Application` that responds to all HTTP requests with the text "Hello World".

To see what the complete application looks like, see [loopback-next-hello-world](https://github.com/strongloop/loopback-next-hello-world/).

The following guides introduce the fundamental concepts of LoopBack.next required to build scalable, maintainable, and consistent APIs.

If you want to try it out locally follow the instructions on the [[Installation]] guide.  Let's go!

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Home) | [Next](https://github.com/strongloop/loopback-next/wiki/Installation)

## Outline

> From page written by Simon.  Use this for final tutorial (?)

- What are the basic building blocks?
  - Link to domain model
- How to work with the basic building blocks (components) of LoopBack-next

#**Learning objectives**

- Defining the application requirements
  - Feature files, etc
- How to install the command line utility
- Using the utility to scaffold the skeleton app
- Test-driven development
- Running the app (node ., npm start)
- How to test a running app
  - Basic health check test
    - Basic Acceptance test
    - Basic Integration test
    - Basic Unit test
- Creating your first API
  - Acceptance testing (should fail here)
  - Creating a Controller
  - Creating a custom route
  - Testing the custom route via integration testing
- Creating a Repository
  - Defining models
  - Defining data sources
  - Integration testing between Router/Controller + Repository
- Using the `Client` to make a request to your `Application`
  - Acceptance testing (pass here)

**Steps**

- [Installation](#installation)
- [Scaffolding the application](#scaffolding-the-application)
  - How to use loopback-cli
- Testing up front
  - Acceptance testing
- Creating a LoopBack Application
  - Using builtin Server
- Creating a Controller (HelloWorld?)
  - Defining the API
  - Defining a custom route routes for custom business logic
- Creating a Repository
  - Defining models
  - Defining data sources
  - Using the `Client` to make a request to your `Application`
