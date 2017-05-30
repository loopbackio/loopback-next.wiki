Make sure you have the following installed:

- [Node.js](https://nodejs.org/en/download/) >= 7.6.0
- [TypeScript](https://www.typescriptlang.org/index.html#download-links) >= 2.0.0 `npm i -g typescript`

Then add LoopBack.next as a dependency to your Node.js project:

```shell
npm install -S @loopback/core
```

# JavaScript projects

Create `index.js`:

```js
const Application = require('@loopback/core').Application;

const app = new Application();
app.bind('hello').to('world');
app.get('hello').then(value => {
  console.log(value);
});
```

Then run `index.js`:

```shell
node index.js // world
```

# TypeScript projects

In your `tsconfig.json` `compilerOptions` configuration, add `"target": "es6"`:

```json
{
  "compilerOptions": {
    ...
    "target": "es6" <-- Add this
  }
}
```

Create `index.ts`:

```ts
import {Application} from '@loopback/core';

const app = new Application();
app.bind('hello').to('world');
app.get('hello').then(value => {
  console.log(value);
});
```

Then run `index.ts`:

```shell
ts-node index.ts // world
```

> You will need to `npm install -g ts-node` to run `ts-node`. You can also compile `index.ts` via `tsc index.ts` and run the compiled JavaScript output file via `node index.js` if preferred.

See our [Quick start](https://github.com/strongloop/loopback-next-quick-start) for more info.