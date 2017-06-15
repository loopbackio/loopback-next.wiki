# Setup

## Setup with `loopback-cli`

If you are just getting started with LoopBack, we recommend using `loopback-cli`. It's ready to use and installs simply by `npm install -g loopback-cli`. You don't need to do any extra steps for setup, and can head straight to the next section.

## Setup without `loopback-cli`

If you have an existing application you'll need to install a few packages to make everything work well together. Minimally, you will need `@loopback/testlab` and `mocha`.

```
npm i -D @loopback/testlab mocha
```

Your package.json should look something like:

```
// package.json
  ...
  "devDependencies": {
    "@loopback/testlab": "<current-version>",
    "mocha": "<current-version>"
  },
  "scripts": {
    "test": "mocha"
  }
  ...
```

And you're good to go.

# Acceptance testing

Let's write an acceptance test that ensures the application we're creating returns "hello world". Create the `test` directory and a file inside that looks like:

```
// test/acceptance.js
const app = require('./application');
const Client = require('@loopback/testlab').Client;
const expect = require('@loopback/testlab').expect;

describe('acceptance test', () => {
  let client;
  before(createClient);

  it('returns "hello world"', async () => {
    const res = await client.get('/');
    expect(res.statusCode).to.equal({statusCode: 200, body: 'hello world'});
  });

  function createClient() {
    client = new Client(app); // missing
  }
});
```

A few things to note here:

1. `@loopback/testlab` provides some utilities to help us with writing tests (`Client`, `expect`).
2. We don't have a `../application` file to import yet.

Either way, let's try running it first to see what happens. In your console, run `npm test` and you should see:

```
...
Error: Cannot find module '../application'
```

Let's create this file at the project root:

```
// application.js
const Application = require('@loopback/core'); // npm install -S @loopback/core

exports.createApp = () => {
  const app = new Application();
  app.sequence(sequence => sequence.sendResponse('hello world')); // missing
}
```

When you run `npm test`, you should see:

```
  acceptance test
    ✓ returns "hello world"


  1 passing (8ms)
```

We created test, watched the test fail, created the minimal code (the application) to make the test pass, reran the tests to verify the application we created returns the expected outcome from the original test (without modifying the original acceptance criteria/test). These are the basic necessities of an acceptance test.

The code for this example is available at [[examples/acceptance-testing]].