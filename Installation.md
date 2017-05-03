Make sure you have the following installed:

- [Node.js](https://nodejs.org/en/download/) >= 7.0.0
- [TypeScript](https://www.typescriptlang.org/index.html#download-links) >= 2.0.0 `npm i -g typescript`

Then add LoopBack.next as a dependency to your Node.js project:

```shell
npm install -S @loopback/core
```

# JavaScript projects

Create `index.js`:

```
// index.js
const Application = require('@loopback/core').Application;

const app = new Application();
app.bind('hello').to('world');
app.get('hello').then(value => {
  console.log(value);
});
```

Then run `index.js`:

```
node index.js // world
```

# TypeScript projects

In your `tsconfig.json` `compilerOptions` configuration, add `"target": "es6"`:

```
{
  "compilerOptions": {
    ...
    "target": "es6" <-- Add setting here
  }
}
```

Create `index.ts`:

```
// index.ts
import {Application} from '@loopback/core';

const app = new Application();
app.bind('hello').to('world');
app.get('hello').then(value => {
  console.log(value);
});
```

Run `index.ts`:

```
ts-node index.ts // world
```

See our [Quick start](https://github.com/strongloop/loopback-next-quick-start) for more info.