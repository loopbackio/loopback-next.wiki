- Testing is important to ensure your apps work as expected (before deployment)
- Prevent regressions for new features/bug fixes (code introductions and refactorings) (after deployment)
- Help new and existing users understand different parts of the codebase (knowledge sharing)
- Speed up development over the long run (the code writes itself!)
- And much more, see [benefits of software testing](http://lmgtfy.com/?q=benefits+of+software+testing)

We encourage writing tests from a few perspectives, mainly [black-box testing](https://en.wikipedia.org/wiki/Black-box_testing) (acceptance) and [white-box testing](https://en.wikipedia.org/wiki/White-box_testing) (integration and unit). Tests are usually written using typical patterns such as [`act/arrange/assert`](https://msdn.microsoft.com/en-us/library/hh694602.aspx#Anchor_3) or [`given/when/then`](https://martinfowler.com/bliki/GivenWhenThen.html). While both styles work well, just pick one that you're comfortable with and start writing tests! Let's compare some types of software testing you'll encounter when building LoopBack-next apps:

# Acceptance testing

- Black-box
- Can be thought of as an "outside-in" approach (you do not know about the internals of the system, just simply do what you intend to do in a production app and verify the results returned by the system under test)

```
// arrange
const Application = require('@loopback/core').Application;
const http = require('http');
const request = require('request');
const app = new Application();
http.createServer(app.handleHttp).listen(3000);
// act
request.get('/hello-world').on('response', (response) => {
  // assert
  expect(response.statusCode).to.equal(200);
});
```

In this case, we set up all things need to get a server up an running, then make a request to the server, and ensure the response is equal to what we expect. We do not care about how the application returns the response, as long as the response is what we expect (ie. HTTP 200).

# Unit testing

- White-box
- Can be thought of as an "inside-out" approach (you know all about the internals and control all the variables of the system under test)
- Used to test independent parts of an application in isolation
- [Test doubles](https://en.wikipedia.org/wiki/Test_double) are typically used to help ensure the isolation

```
// my-controller.js - an independent "unit" we want to test in insolation
class MyController {
  helloWorld() {
    return 'Hello world!';
  }
}
// arrange
const myController = require('my-controller');
// act
const myController = new Controller();
// assert
expect(myController.helloWorld()).to.equal('Hello world!');
```

When unit testing, we usually want to test the smallest piece of code possible in isolation. This is to ensure other variables and state changes are not polluting our results. In this case, we are simply ensuring that a controller we created returns `Hello world!` when the controller's `helloWorld()` method is called. In this case, we know all about the internals of the controller and should modify the internal code to match our expectations to get the test to pass.

# Integration testing

- White-box
- Can be thought of an "inside-out" approach that tests compatibility between multiple units.
- Test double are also typically used to isolate the units under test from external variables/state

```
// two "units" we want to make sure work together with each other properly
class Home {
  registerOwner(firstName, lastName) {
    this.owner = new Person(firstName, lastName);
  }
}
class Person {
  constructor(firstName, lastName) {
    this.firstName = firstName;
    this.lastName = lastName
  }
  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  }
}
// arrange
const Home = require('home');
const home = new Home();
//act
const home.registerOwner('John', 'Doe');
expect(home.owner).to.be.type(Person);
expect(home.owner.fullName()).to.equal('John Doe');
```

As you can see here, we're testing two separate units to make sure that Home and Person classes work together. When a home owner is registered, a new Person should be instantiated and we should be able to get relevant information about the home owner (ie. `home.owner.fullName`). 

# What to use what?

The entire process consists of:

1. Write a failing acceptance test(s)
1. Write a failing unit test(s)
1. Write just enough code to make the failing unit test(s) pass
1. Run the unit test(s)
1. Write more unit tests until satisfied
1. Write write some integration tests if you have multiple units to test together
1. Write just enough code to make the integration tests pass
1. Run the integration tests(s)
1. Write more integration tests until satisfied
1. Run the acceptance test(s) (should pass if all the tests in your unit/integration tests pass)

The unit tests ensure each individual piece of code in the system works correctly in isolation. The acceptance tests ensure the system works together as a whole to return the correct result. Integration tests can be added on anytime to ensure compatiblity between units.

# How many tests to write?

The more tests you have, the more confident you can be with your solution. We typically recommend "enough" to ensure the app works the way you expect. A good guideline to follow is the "[Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html)", where you have a lot of unit tests, less integration and even less acceptance (ie. %50 unit, %30 integration, 20% acceptance, etc). You decide the split that works for your situation.

# How to write tests for a LoopBack.next Application

Now that you have a good feel for writing tests, we have another guide to go into the details of how to write tests for you LoopBack-next application. See [[Testing your application (Advanced)]].

---

>Software testing is very broad and we show you just enough to keep things simple and easy to learn. We highly recommend you to look into other aspects of testing beyond what is shown here. See https://en.wikipedia.org/wiki/Software_testing#Testing_types for some inspiration.