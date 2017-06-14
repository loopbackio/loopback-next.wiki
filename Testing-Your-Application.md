- We use [TDD](https://en.wikipedia.org/wiki/Test-driven_development) and [BDD](https://en.wikipedia.org/wiki/Behavior-driven_development).
- We opinionate our practices and standards through @loopback/testlab (a library that make testing LBN apps easy)

Before we being, we encourage writing tests from a few perspectives, mainly [black-box testing](https://en.wikipedia.org/wiki/Black-box_testing) (acceptance) and [white-box](https://en.wikipedia.org/wiki/White-box_testing) (integration and unit).

>Software testing is much more broad than this and show just enough to keep everything simple and easy to learn. We highly recommend you to look into other aspects of software testing beyond what we show you here. See https://en.wikipedia.org/wiki/Software_testing#Testing_types for some inspiration.

# Setup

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
mkdir test // mocha automatically looks in $PROJECT_ROOT/test for tests
```



// TODO(superkhau) lb new-project should scaffold everything above automatically


# Your first test

# Acceptance testing

- Black-box
- Can be though of as an "outside-in" approach (you do not know about the internals of the system, just simply do what you intend to do in a production app and verify the results returned by the system under test)

Let's start with a simple example of creating a LoopBack-next app:

```


```

# Unit testing

# Integration testing
