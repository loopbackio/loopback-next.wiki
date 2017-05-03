Make sure you have the following installed:

- [Node.js](https://nodejs.org/en/download/) >= 7.0.0


Add LoopBack.next as a dependency to your Node.js project:

```shell
npm install -S @loopback/core
```

# JavaScript projects

In your Node.js project, create `index.js`:

```
// index.js
const Application = require('@loopback/core').Application;
const app = new Application();
```

# TypeScript projects

- [TypeScript](https://www.typescriptlang.org/index.html#download-links) >= 2.0.0 `npm i -g typescript`
In your `tsconfig.json` `compilerOptions` configuration, add `"target": "es6"`:

```
{
  "compilerOptions": {
    ...
    "target": "es6" <-- Add setting here
  }
}
```

```
// index.ts
import {Application} from '@loopback/core';

class MyApplication extends Application {
  info() {
    console.log('hello world');
  }
}

const app = new MyApplication();
app.info(); // hello world
```

See our [Quick start](https://github.com/strongloop/loopback-next-quick-start) for more info.