The [playground]() (missing) allows you to try out LoopBack.next without installing anything. If you want to try it out locally follow the instructions on the [[Installation]] guide.

Below is the most basic LoopBack.next application.

```js
import {Application} from '@loopback/core';

const app = new Application();
app.sequence((sequence, request, response) => {
  sequence.send(response, 'hello world'));
});

async function start() {
  await app.start();
  console.log(`The app is running on port ${app.getSync('http.port')}`);
}

start();
```

The example above creates an `Application` that responds to all HTTP requests with the text "Hello World".

In the following guides we will slowly introduce the fundamental concepts of LoopBack.next required to build scalable, maintainable and consistent APIs.

---

[Prev](https://github.com/strongloop/loopback-next/wiki/Installation) | [Next](https://github.com/strongloop/loopback-next/wiki/Sequence)