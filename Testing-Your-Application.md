- We use [TDD](https://en.wikipedia.org/wiki/Test-driven_development) and [BDD](https://en.wikipedia.org/wiki/Behavior-driven_development).
- We opinionate our practices and standards through @loopback/testlab (a library that make testing LBN apps easy)

Before we being, we encourage writing tests from a few perspectives, mainly [black-box testing](https://en.wikipedia.org/wiki/Black-box_testing) (acceptance) and [white-box](https://en.wikipedia.org/wiki/White-box_testing) (integration and unit).

>Software testing is much more broad than this and we show just enough to keep everything simple and easy to learn. We highly recommend you to look into other aspects of software testing beyond what we show you here. See https://en.wikipedia.org/wiki/Software_testing#Testing_types for some inspiration.

# Acceptance testing

- Black-box
- Can be though of as an "outside-in" approach (you do not know about the internals of the system, just simply do what you intend to do in a production app and verify the results returned by the system under test)

Let's start with a simple example:

```
const Application = require('@loopback/core').Application;
app = new Application();
expect(app.handleHttp).to.be.a('function');
```

In this case, we expect the `app.handleHttp` to return a function. We don't really care about how that happens, but as long as an executable function is returned, we're happy.

# Unit testing

- White-box
- 

# Integration testing

# Setting up the env and running a basic smoke test

- Create a new project
- Install a test runner (mocha)
- Install testlab (includes testing helpers such as an assertion library, spies, stubs, mocking, etc)
  - Maybe link to should.js + sinon here
- Run our first test

```
mkdir loopback-next-quick-start
cd loopback-next-quick-start
npm init -y
npm install -D mocha
npm install -D testlab
```

We now have an empty project with a basic `package.json`, run `npm test` and we should see an error:

```
> loopback-next-quick-start@1.0.0 test .../loopback-next-quick-start
> echo "Error: no test specified" && exit 1
```

Open up `package.json`, you should see our NPM `test` script is not connected to a test runner:

```
{
  ...
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1" // no test runner set up by default
  },
  ...
}
```

Let's install one:

```
npm install -D mocha
```

Then edit the `test` script in package.json:

```
"scripts": {
  "test": "mocha"
},
```

Now try running the tests again via `npm test` and you should see:

```
> loopback-next-quick-start@1.0.0 test .../loopback-next-quick-start
> mocha

Warning: Could not find any test files matching pattern: test
No test files found
```

Great! The test runner is working now, but we don't have any tests to run. First create a directory to store the tests:

```
mkdir test // mocha automatically looks in $PROJECT_ROOT/test for test files
```

Let's create a basic [smoke-test](https://en.wikipedia.org/wiki/Smoke_testing_(software)) to make sure the runner is working. First, install some testing helpers provided by @loopback/testlab:

```
npm install -D @loopback/testlab
```

Then create a file in the `test` directory named `smoke.js`:

```
// .../loopback-next-quick-start/test/smoke.js
const expect = require('@loopback/testlab').expect;

describe('smoke test', () => {
  it('passes', () => {
    expect(1).to.equal(2);
  });
});
```

Notice we say "expect 1 to equal 2" in the actual contents of the test. It is recommended to start with a failing test. In typical [red-green-refactor](https://en.wikipedia.org/wiki/Test-driven_development#Test-driven_development_cycle) fashion, let's make this pass by changing the following:

```
expect(1).to.equal(1); // 2 has been changed to 1
```

Run the tests again via `npm test`, you should see:

```
> loopback-next-quick-start@1.0.0 test /Users/simonho/tmp/loopback-next-quick-start
> mocha

  smoke test
    ✓ passes

  1 passing (7ms)
```

Give yourself a pat on the back, you've now set up your first test environment and run your first test!


// TODO(superkhau) lb new-project should scaffold most of the above automatically

# Making it work with a LoopBack-next Typescript project





