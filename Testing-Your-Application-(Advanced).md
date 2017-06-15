- Setting up the project and running a basic smoke test
- Setting up the tests to recognize TypeScript
- Your first LoopBack.next app test

---

- We use [TDD](https://en.wikipedia.org/wiki/Test-driven_development) and [BDD](https://en.wikipedia.org/wiki/Behavior-driven_development).
- We opinionate our practices and standards through @loopback/testlab (a library that make testing LBN apps easy)


# Setting up the project and running a basic smoke test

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

