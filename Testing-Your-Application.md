# Setup

## Setup with `loopback-cli`

If you are just getting started with LoopBack, we recommend using `loopback-cli`. It's ready to use and Create React App. It is ready to use and ships with Jest! You don't need to do any extra steps for setup, and can head straight to the next section.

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

Let's create an acceptance test for a basic LoopBack application with a simple endpoint.

```
// index.ts
import {Application} from '@loopback/core';
import {Client, expect} from '@loopback/testlab';

describe('basic acceptance test', () => {
  let app;
  let client;
  before(createApp);
  before(createClient);

  it('returns "hello world", async () => {
    const res = await client.get('/');
    expect(res).to.equal({
      statusCode: 200,
      body: 'hello world'
    });
  });

  function createApp() {
    app = new Application();
    // THIS
    class MySequence extends Sequence {
      run() {
        this.sendResponse(200, 'hello world');
      }
    }
    app.sequence(MySequence);
    // OR THIS
    app.sequence(sequence => sequence.sendResponse('hello world'));
  }
  function createClient() {
    client = new Client(app);
  }
});
```