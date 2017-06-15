# Setup

## Setup with `loopback-cli`

If you are just getting started with LoopBack, we recommend using `loopback-cli`. It's ready to use and installs simply by `npm install -g loopback-cli`. You don't need to do any extra steps for setup, and can head straight to the next section.

## Setup without `loopback-cli`

If you have an existing application you'll need to install a few packages to make everything work well together. Minimally, you will need `@loopback/testlab`, `ts-node` and `mocha`.

```
npm i -D @loopback/testlab mocha
```

Your package.json should look something like:

```
// package.json
  ...
  "devDependencies": {
    "@loopback/testlab": "<current-version>",
    "mocha": "<current-version>",
    "ts-node": "<current-version>"
  },
  "scripts": {
    "test": "mocha" // add typescript configs here register/ts-node
  }
  ...
```

And you're good to go.

# Acceptance testing

Let's create a basic app that returns "hello world".

```
// application.ts
import {Application} from '@loopback/core';

export function createApp(): Application {
  const app = new Application();
  app.sequence(sequence => sequence.sendResponse('hello world'));
}
```

Let's write an acceptance test that ensures the app returns 'hello world'.

```
// test/acceptance/index.ts
import {app} from './application';
import {Client, expect} from '@loopback/testlab';

describe('basic acceptance test', () => {
  let client;
  before(createClient);

  it('returns "hello world", async () => {
    const res = await client.get('/');
    expect(res.statusCode).to.equal({statusCode: 200, body: 'hello world'});
  });

  function createClient() {
    client = new Client(app);
  }
});
```

When you run `npm test`, you should see:

```
  basic acceptance test
    ✓ returns "hello world"


  1 passing (8ms)
```