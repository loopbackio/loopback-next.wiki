Below is the most basic LoopBack.next application.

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

In the following guides we will slowly introduce the fundamental concepts of LoopBack.next required to build scalable, maintainable and consistent APIs.

If you want to try it out locally follow the instructions on the [[Installation]] guide next, then [[Take the tutorial]].  Let's go!

> NOTE: See also [[Getting started tutorial]].  Anything useful to copy over from there?

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Home) | [Next](https://github.com/strongloop/loopback-next/wiki/Installation)