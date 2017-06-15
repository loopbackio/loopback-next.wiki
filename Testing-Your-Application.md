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
