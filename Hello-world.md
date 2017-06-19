This is the simplest LoopBack.next application

# Try it Out (WIP)

Easiest way to get started is to run the "Hello World" example in the playground (missing). The playground allows you to try out LoopBack.next without installing anything. If you want to try it out locally follow the instructions on the [[Installation]] guide.

Below is the most basic LoopBack.next application.

```js
import {Application} from '@loopback/core';

const app = new Application();
app.sequence(sequence => sequence.send('hello world'));

async function start() {
  await app.start();
  console.log(`The app is running on port ${app.getSync('http.port')}`);
}

start();
```

The example above creates an `Application` that responds to all http requests with the text "Hello World".

Combining LoopBack.next's building blocks allows you to build scalable, maintable, and consistent APIs. In the following guides we will slowly introduce these concepts and how to effectively use them together.
