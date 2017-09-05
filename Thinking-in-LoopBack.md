LoopBack is the easiest way to build complex and scalable APIs. It is a core component of various projects at IBM.

LoopBack is more than just a framework, it's an ecosystem that encourages developers to follow best practices through predefined standards. Let's walk through the following guidelines by building an API for a catalog of products using LoopBack.

- [Define your API](#define-your-api)
- [Validate your API](#validate-your-api-specification)
- [Smoke test your API input/output](#smoke-test-your-api-inputoutput)
- [Define your testing strategy](#define-your-testing-strategy)
- [Incrementally implement the features](#incrementally-implement-the-features)

To be done:

- [Custom Sequence](#custom-sequence)
- [Preparing your API for consumption](#preparing-your-api-for-consumption)
- [Closing thoughts](#closing-thoughts)

# Define your API

## Start with data

When building an API, its usually easiest to start by outlining some example data that consumers of the API will need. This can act as the first rough draft of your API specification for smaller applications / APIs. In this tutorial, we'll start by sketching out some example API response data as simple JavaScript objects:

```js
const products = [
  {name: 'Headphones', price: 29.99, category: '/categories/accessories', available: true, deals: ['50% off', 'free shipping']},
  {name: 'Mouse', price: 32.99, category: '/categories/accessories', available: true, deals: ['30% off', 'free shipping']},
  {name: 'yPhone', price: 299.99, category: '/categories/phones', available: true, deals: ['free shipping']},
  {name: 'yBook', price: 5999.99, category: '/categories/computers', available: true}
];
```

With our example data defined, we can start to get an idea of how to separate the data into individual proper nouns, which will eventually be defined in different ways. Either as resources, schemas, models, or repositories.

- `CatalogItem` - Each object in the array above
- `Category` - Has a URL, and more information about the category
- `Product` - The name, price and other product information
- `Inventory` - The product availability
- `Deals` - Information about promotions on a group of products

### Outline the API
With the proper nouns of our API defined, we can now start to think about what our API will look like.

This is where we choose how fine or coarse grain our API will be. We have to decide which proper nouns above will be available as Resources. The easiest way to figure out which Resources are needed is by sketching out the URLs (without verbs) for your API:

 - `/products?{query}` - Search for products in the catalog
 - `/product/{slug}` - Get the details for a particular product
 - `/deals?{query}` - Search for deals
 - `/deal/{slug}` - Get the details for a particular deal
 - `/categories?{query}` - Search for categories
 - `/category/{slug}` - Get the details for a particular category
 - `/category/{slug}/products?{query}` - Search for products in a particular category

### Break down the data into resources
With the URLs, defined, its easy to determine which resources we'll need.

 - `ProductResource`
 - `DealResource`
 - `CategoryResource`

This is where it's useful to determine similarities between our Resources (eg. the `ProductResource`, `DealResource`, and `CategoryResource` all have the same URL structure, with the exception of `/category/{slug}/products?{query}` path on `CategoryResource`):

 - `/{pluralName}?{query}` - search with a query and the resource plural name
 - `/{name}/{slug}` - get details about the resource

## Using patterns to reduce duplication
Determining which patterns our API should be based on is a tricky task. We'll likely want to change it in the future. In order to keep our patterns flexible, we can define these patterns via simple JavaScript functions. For our API, lets start with a `SearchableResource` pattern, since all of our resources will have support the same search and listing operations.

The `SearchableResource` pattern will define all of the semantics for API's resources that support search.

```js
const SearchableResource = (resource) => ({
  paths: {
    [`/${resource.searchPath}`]: { // pattern
      get: {
        'x-operation-name': 'search',
        'x-controller-name': resource.controller,
        parameters: [{ name: "filter", type: "string", in: "query"}],
        responses: {
          200: {
            description: "successful response",
            schema: {
              type: "array",
              items: resource.searchItemSchema
            }
          }
        }
      }
    },
    [`/${resource.path}/{slug}`]: { // pattern
      get: {
        'x-operation-name': 'getDetails',
        'x-controller-name': resource.controller,
        parameters: [{ name: "slug", type: "string", in: "path", required: true }],
        responses: {
          200: {
            description: "successful response",
            schema: items: resource.detailSchema
          }
        }
      }
    }
  }
});
```

Given the pattern function above we only need to define what is unique to each resources in the API. In our case, this is the unique `Schemas` for each resource.

```shell
npm install --save lodash
```

```js
const _ = require('lodash');
const BaseSchema = {
  type: "object",
  "properties": {
    "id": {
      "description": "The unique identifier.",
      "type": "integer"
    },
    "name": {
      "type": "string"
    }
  }
};

const ProductBaseSchema = _.merge({}, BaseSchema, {
  "properties": {
    "price": {
      "type": "number",
      "minimum": 0,
      "exclusiveMinimum": true
    }
  }
});

const ProductSearchItemSchema = _.merge({}, ProductBaseSchema, {
  "properties": {
    "category": {
      "description": "the category",
      "type": "string"
    },
    "available": {
      "type": "boolean"
    }
  }
});

const ProductDetailSchema = _.merge({}, ProductBaseSchema, {
  "properties": {
    "description": {
      "description": "the product description",
      "type": "string"
    }
  }
});

const DealSearchItemSchema = _.merge({}, BaseSchema, {
  "properties": {
    "label": {
      "type": "string",
    },
    "endDate": {
      "type": "date"
    }
  }
});

const DealDetailSchema = _.merge({}, BaseSchema, {
  "properties": {
    "label": {
      "type": "string",
    },
    "endDate": {
      "type": "date"
    }
  }
});

const CategorySearchItemSchema = _.merge({}, BaseSchema, {
  "properties": {
    "shortDescription": {
      "type": "string"
    }
  }
});

const CategoryDetailSchema = _.merge({}, BaseSchema, {
  "properties": {
    "featuredProducts": {
      "type": "array",
      "items": ProductBaseSchema.properties.id
    }
  }
});
```

## Putting together the pieces

Now that we have our patterns and the unique schemas defined, we can put together
the API Specification in outline form.

```js
let spec = {
  basePath: '/api'
};

const ProductResource = SearchableResource({
  controller: 'ProductController',
  searchItemSchema: ProductSearchItemSchema,
  detailSchema: ProductDetailSchema,
  searchPath: '/products',
  path: '/product'
});

const DealResource = SearchableResource({
  controller: 'DealController',
  searchItemSchema: DealSearchItemSchema,
  detailSchema: DealDetailSchema,
  searchPath: '/deals',
  path: '/deal'
});

let CategoryResource = SearchableResource({
  controller: 'CategoryController',
  searchItemSchema: CategorySearchItemSchema,
  detailSchema: CategoryDetailSchema,
  searchPath: '/categories',
  path: '/category'
});

// let's define the `/category/{slug}/products?{query}` path manually
const getProductsInCategory = {
  paths: {
    "/category/{categorySlug}/products?{productQuery}": {
      get: {
        "x-operation-name": "getDetails",
        "x-controller-name": "CategoryController",
        parameters: [
          { name: "categorySlug", type: "string", in: "path", required: true },
          {
            name: "productQuery",
            type: "string",
            in: "path",
            required: true
          }
        ],
        responses: {
          "200": {
            description: "successful response",
            schema: {
              type: "array",
              items: {
                type: "object",
                properties: {
                  id: {
                    description: "The unique identifier for a product",
                    type: "integer"
                  },
                  name: { type: "string" },
                  price: {
                    type: "number",
                    minimum: 0,
                    exclusiveMinimum: true
                  },
                  category: {
                    description: "the category",
                    type: "string"
                  },
                  available: { type: "boolean" },
                  description: {
                    description: "the product description",
                    type: "string"
                  },
                  label: { type: "string" },
                  endDate: { type: "string", format: "date" }
                }
              }
            }
          }
        }
      }
    }
  }
};

CategoryResource = _.merge({}, getProductsInCategory, CategoryResource);

spec = _.merge({}, spec, DealResource);
spec = _.merge({}, spec, CategoryResource);
spec = _.merge({}, spec, ProductResource);
```

The `spec` object above is a fully defined OpenAPI specification that LoopBack
can now use to build Routes to our Controllers.

# Validate your API specification

[The OpenAPI swagger editor](https://editor.swagger.io) is a handy tool for editing OpenAPI specifications which comes with a built-in validator, you may find it useful to get started with OpenAPI Spec and manually validate  your OpenAPI specification.

However, manual validation is tedious and error prone, you should use an automated solution that's run as part of your CI/CD workflow. LoopBack's `testlab` module provides a helper function for checking whether your specification conforms to OpenAPI Spec. Just add a new Mocha test calling this helper to your test suite:

```ts
// test/acceptance/api-spec.acceptance.ts

import {validateApiSpec} from '@loopback/testlab';
import {MyApp} from '../..';

describe('API specification', () => {
  it('api spec is valid', async () => {
    const app = new MyApp();
    const spec = app.getApiSpec();
    await validateApiSpec(apiSpec);
  });
});
```

## Define empty controllers

Despite the fact that our API specification is a valid OpenAPI document, our new test is failing:

```
Error: Unknown controller DealController used by "get /deals"
```

LoopBack's runtime is complaining that the specification is refering to a Controller that is not registered in the application, therefore the app does not have a way how to handle requests to such operations. This problem can be fixed by implementing empty controllers that will serve as placeholders for the future implementation.

Start by creating an empty `DealController` in `src/controllers/deal-controller.ts`:

```ts
export class DealController {
}
```

The next step is registering our new controller, which is typically done in the constructor of our custom `Application` subclass.

```ts
import {Application} from '@loopback/core';
import {DealController} from './controllers/deal.controller';

export class MyApp extends Application {
  constructor() {
    // ...

    this.controller(DealController);
  }
}
```

Repeat these two steps for all controllers referenced by your API spec.

# Smoke test your API input/output

Once we confirm the specification of our API is valid, it's time to verify that our application implements the API as we have specified it.  We use [Dredd](https://www.npmjs.com/package/dredd) in the input/output testing described below.  We use `hello-world` in this section.  Concrete sample code of `hello-world` can be found in [the hello-world tutorial](https://github.com/strongloop/loopback-next-hello-world) github.com repository.  Although the sample code includes a validated API spec and fully functional `hello-world` controller, let's pretend the controller is completely empty.  You can try it yourself cloning the `hello-world` from github.

For our input/output testing, we are going to create three parts: 1. the input data definition, 2. expected output response definition, and 3. test code.  1. and 2. are included in the API specification.  The input data is given as `x-example` as follows:
```js
            "x-example": "Ted"
```
and the expected output as `examples`:
```js
            "examples": {
              "text/plain": "Hello world Ted."
            }
```
`x-example` is reserved by `Dredd` to set the input parameter.  [`examples` object](https://swagger.io/specification/#examples-object-92) is defined in the OpenAPI standard as a map from `MIME type` to the content value.  In our case here, it's `text/plain` MIME type.  As you see, they are a pair, i.e. when you change the input value `x-example`, you need to change `examples` value as well.

The complete `hello-world` API specification is the following:
```js
export const controllerSpec =
{
  swagger: '2.0',
  basePath: '/',
  info: {
    title: 'LoopBack Application',
    version: '1.0.0',
  },
  "paths": {
    "/helloworld": {
      "get": {
        "x-operation-name": "helloWorld",
        "parameters": [
          {
            "name": "name",
            "in": "query",
            "description": "Your name.",
            "required": false,
            "type": "string",
            "x-example": "Ted"
          }
        ],
        "responses": {
          "200": {
            "description": "Returns a hello world with your (optional) name.",
            "examples": {
              "text/plain": "Hello world Ted."
            }
          }
        }
      }
    }
  }
}
```
The third piece is the test code.  To initialize the test environment, we need to create a `Dredd` instance specifying the configuration. There are two required fields in the configuration object: `server` and `options.path`.
 `localhostAndPort + \'/swagger.json\'` is the predefined end point LoopBack.Next uses for the client to access the API specification of the service API.
```js
  async function initEnvironment() {
    // By default, the port is set to 3000.
    const app: Application = new HelloWorldApp();
    // For testing, we'll let the OS pick an available port by setting
    // CoreBindings.HTTP_PORT to 0.
    app.bind(CoreBindings.HTTP_PORT).to(0);
    // app.start() starts up the HTTP server and binds the acquired port
    // number to CoreBindings.HTTP_PORT.
    await app.start();
    // Get the real port number.
    const port: number = await app.get(CoreBindings.HTTP_PORT);
    const localhostAndPort: string = 'http://localhost:' + port;
    const config: object = {
      server: localhostAndPort, // base path to the end points
      options: {
        level: 'fail', // report 'fail' case only
        silent: false, // false for helpful debugging info
        path: [localhostAndPort + '/swagger.json'], // to download apiSpec from the service
      }
    };
    dredd = new Dredd(config);
  }
```
Since the specification we created above includes definition of input data and the expected output, we have all the pieces to write the test code:
```js
describe('Api Spec End Points', () => {
  let dredd: any;
  before(initEnvironment);

  describe('input/output test', () => {

    it('passes match', done => {
      dredd.run((err: Error, stats: object) => {
        if (err) return done(err);
        expect(stats).to.containDeep({
          failures: 0,
          errors: 0,
          skipped: 0,
        });
        done();
      });
    });
  });

  async function initEnvironment() {
    //
    // see initEnvironment defined above.
    //
  });
})
```

Let's try running our first test:

```shell
$ npm test

  Api Spec End Points
    input/output test
fail: GET /helloworld?name=Ted duration: 26ms
fail: body: Real and expected data does not match.

request:
method: GET
uri: /helloworld?name=Ted
headers:
    User-Agent: Dredd/4.3.0 (Darwin 16.7.0; x64)
    Content-Length: 0
body:

expected:
headers:
    Content-Type: text/plain
body:
Hello world Ted
statusCode: 200

actual:
statusCode: 500
headers:
    date: Wed, 23 Aug 2017 00:17:48 GMT
    connection: close
    content-length: 0
body:

complete: 0 passing, 1 failing, 0 errors, 0 skipped, 1 total
complete: Tests took 27ms
```
The test report correctly shows that the input is `name=Ted` and the expected result is `Hello world Ted`, but the actual result was `statusCode: 500` which does not match the expectation.  When the `hello-world` API is implemented, the result would be something like the following:
```shell
$ npm test

  Api Spec End Points
    input/output test
complete: 1 passing, 0 failing, 0 errors, 0 skipped, 1 total
complete: Tests took 21ms
```

Note that it's a powerful proposition to use the API spec not only for API declaration but for test case declaration.  What we discussed so far paves the road to "automated controller wireframe-code generation and test-driven development" based on the OpenAPI standard.

At this point, we are ready to make these tests pass by coding up your business logic.

# Define your testing strategy

It may be tempting to overlook the importance of a good testing strategy when starting a new project. Initially, as the project is small and we mostly keep adding new code, even badly-written test suite seem to work well. However, as the project grows and matures, inefficiencies in the test suite can severely slow down the progress.

## The ideal test suite

In our experience, an ideal test suite has the following properties:

 - Speed
 - Reliability
 - Isolation of failures
 - Resilience

### Speed

The test suite should complete quickly. A fast test suite encourages short red-green-refactor cycle, which makes it easier to spot problems, because there have been only few changes made since the last test run that passed. It also shortens deployment times, making it easy to frequently ship small changes, reducing the risk of major breakages.

### Reliability

The test suite should be reliable. No developer enjoys debugging a failing test only to find out it was poorly written and failures are not related to any problem in the tested code. Flaky tests reduce the trust we have in our tests, up to point where we learn to ignore these failures, which will eventually lead to a situation when a test failed legitimately because of a bug in the application, but we did not notice.

### Isolation of failures

The test suite should make it easy to isolate the source of test failures. To fix a failing test, developers need to find the specific place that does not work as expected. When the project contains thousands of lines and the test failure can be caused by any part of the system, then finding the bug is very difficult, time consuming and demotivating.

### Resilience

The test implementation should be robust and resilient to changes in the tested code. As the project grows and matures, we often need to change existing behaviour. With a brittle test suite, each change may break dozens of tests, for example when we have many end-to-end/UI tests that rely on specificy UI layout. This makes change prohibitely expensive, up to a point where we may start questioning the value of such test suite.

## How to build a great test suite

How to create a great test suite? By thinking smaller and favouring fast, focused unit-tests over slow application-wide end-to-end tests.

Let's say we are implementing the "search" endpoint of the Product resource described earlier. We may write the following tests:

 1. One "acceptance test", where we start the application, make an HTTP request to search for a given product name, and verify that expected products were returned. This verifies that all parts of our application are correctly wired together.

 2. Few "integration tests" where we invoke `ProductController` API from JavaScript/TypeScript, talk to a real database, and verify that the queries built by the controller work as expected when executed by our database server.

 3. Many "unit tests" where we test `ProductController` in isolation and verify that the controller handles all different situations, including error paths and edge cases.

## Example workflow

Here is how your workflow may look like:

 1. Write an acceptance test demonstrating the new feature you are going to build. Watch the test fail with a helpful error message. Use this new test as a reminder of what is the scope of your current work. When the new tests passes then you are done.

 2. Think about the different ways how the new feature can be used and pick one that's most easy to implement. Consider error scenarios and edge cases that you need to handle too. In the example above, where we want to search for products by name, we may start with the case when no product is found.

 3. Write a unit-test for this case and watch it fail with an expected (and helpful) error message. This is the "red" step in Test Driven Development (TDD).

 4. Write a minimal implementation need to make your test pass. Building up on our example above, let our search method return an empty array.  This is the "green" step in TDD.

 5. Review the code you have written so far, apply refactorings to clean up the design. Don't forget to keep your test code clean too! This is the "refactor" step in TDD.

 6. Repeat the steps 2-5 until your acceptance test starts passing.

When writing new unit tests, watch out for situations where your tests are asserting on how the tested objects interacted with the mocked dependencies, while making implicit assumptions about what is the correct usage of the dependencies. This may indicate that you should add an integration test in addition to a unit test.

For example, when writing a unit test to verify that the search endpoint is building a correct database query, we would usually assert that the controller invoked the model repository method with an expected query. While this gives us confidence about the way the controller is building queries, it does not tell us whether such queries will actually work when they are executed by the database server. An integration test is needed here.

## Summary

- Pay attention to your test code, it's as important as the "real" code you are shipping to production.
- Prefer fast and focused unit tests over slow app-wide end-to-end tests.
- Watch out for integration points that are not covered by unit-tests and add integration tests to verify your units work well together.

## Further reading:

 - [Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html) by Martin Fowler

 - [The testing pyramid](http://www.agilenutshell.com/episodes/41-testing-pyramid) by Jonathan Rasmusson

 - [Just say no to more end-to-end tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html)

 - [100,000 e2e selenium tests? Sounds like a nightmare!](https://watirmelon.blog/2014/05/14/100000-e2e-selenium-tests-sounds-like-a-nightmare/)

 - [Growing Object-Oriented Software Guided by Tests](http://www.growing-object-oriented-software.com/)

# Incrementally implement the features

Let's recapitulate the status of our new project:

 - We have defined our application's API and described it in an OpenAPI Spec document.
 - We have empty controllers backing our new operations.
 - Our project has a test verifying the validity of our API spec, this test is passing.
 - Our test suite includes a smoke test to verify conformance of our implementation
   with the API spec, these checks are all failing now.

Now it's time to put our testing strategy outlined in the previous section into practice. Pick one of the new API operations, preferably the one that's easiest to implement, and get to work!

We will start with `GET /product/{slug}` in this guide.

## Write an acceptance test

> One "acceptance test", where we start the application, make an HTTP request to search for a given product name, and verify that expected products were returned. This verifies that all parts of our application are correctly wired together.

Create `tests/acceptance/product.acceptance.ts` with the following contents:

```ts
import {HelloWorldApp} from '../..';
import {CoreBindings} from '@loopback/core';
import {expect, supertest} from '@loopback/testlab';

describe('Product (acceptance)', () => {
  let app: HelloWorldApp;
  let request: supertest.SuperTest<supertest.Test>;

  before(givenEmptyDatabase);
  before(givenRunningApp);

  it('retrieves product details', async () => {
    // arrange
    const product = await givenProduct({
      name: 'Ink Pen',
      slug: 'ink-pen',
      price: 1,
      category: 'Stationery',
      description: 'The ultimate ink-powered pen for daily writing',
      label: 'popular',
      available: true,
      endDate: null,
    });

    // act
    const response = await request.get('/product/ink-pen')

    // assert
    expect(response.body).to.deepEqual({
      id: product.id,
      name: 'Ink Pen',
      slug: 'ink-pen',
      price: 1,
      category: 'Stationery',
      available: true,
      description: 'The ultimate ink-powered pen for daily writing',
      label: 'popular',
      endDate: null,
    });
  });

  async function givenEmptyDatabase() {
    // TODO
  }

  async function givenRunningApp() {
    app = new HelloWorldApp();

    app.bind(CoreBindings.HTTP_PORT).to(0);
    await app.start();

    const port: number = await app.get(CoreBindings.HTTP_PORT);
    request = supertest(`http://127.0.0.1:${port}`);
  }

  async function givenProduct(data: Object) {
    // TODO
    return Object.assign({}, data, {id: 1});
  }
});
```

Notice there are few missing pieces annotated with TODO comment, we will get back to them very soon. Remember, when practicing TDD in small steps,
the goal is to add as little test code as needed to uncover a missing piece in the production code, and then add just enough production code to
make our new test pass (while keeping all existing tests passing too).

Run the tests and watch the new test to fail:

```
  1) Product (acceptance) retrieves product details:
     Error: expected 200 "OK", got 404 "Not Found"
```

When you scroll up in the test output, you will see more information about the 404 error:

```
Unhandled error in GET /product/ink-pen: 404 Error: Controller method not found: ProductController.getDetails
```

## Write a unit-test for the new controller method

Our new acceptance test is failing because there is no `getDetails` method implemented by `ProductController`. Let's start with a unit-test to drive the implementation of this new method.

Create `tests/unit/product-controller.test.ts` with the following contents:

```ts
import {ProductController} from '../..';
import {expect} from '@loopback/testlab';

describe('ProductController', () => {
  describe('getDetails()', () => {
    it('retrieves details of a given product', async () => {
      const controller = new ProductController();
      const details = controller.getDetails('ink-pen');
      expect(details).to.containDeep({
        name: 'Ink Pen',
        slug: 'ink-pen',
      });
    });
  });
});
```

This test is clearly not describing a final solution, for example there is no Product model and repository involved. However, it's a good first increment that drives enough of the initial controller implementation.

Run `npm test` and watch the test fail with a helpful error message:

```
TSError: ⨯ Unable to compile TypeScript
test/unit/product-controller.test.ts (13,40): Property 'getDetails' does not exist on type 'ProductController'. (2339)
```

Now it's time to write the first implementation of the `getDetails` method. Modify the file `src/controllers/product-controller.ts` as follows:


```ts
export class ProductController {
  async getDetails(slug: string) {
    return {
      name: 'Ink Pen',
      slug: 'ink-pen',
    };
  }
}
```

Run `npm test` to see our new test pass. Notice that the Dredd-powered test of `/product/{slug}` is passing too, and our acceptance test is failing
with a different error now - the response does not contain all expected product properties.

While it's possible to further iterate by adding more unit tests, a more valuable next step is to write an integration test to verify that our new API is using data from our backing database.

## Write an integration test for the new controller method

Create `tests/integration/product-controller.integration.ts` with the following contents:

```ts
import {ProductController} from '../..';
import {expect} from '@loopback/testlab';

describe('ProductController (integration)', () => {
  beforeEach(givenEmptyDatabase);

  describe('getDetails()', () => {
    it('retrieves details of the given product', async () => {
      const inkPen = await givenProduct({
        name: 'Ink Pen',
        slug: 'ink-pen',
      });

      const pencil = await givenProduct({
        name: 'Pencil',
        slug: 'pencil',
      });

      const controller = new ProductController();

      const details = await controller.getDetails('pencil');

      expect(details).to.eql(pencil);
    });
  });

  async function givenEmptyDatabase() {
    // TODO
  }

  async function givenProduct(data: Object) {
    // TODO
    return Object.assign({}, data, {id: 1});
  }
});
```

Run `npm test` to see the new test fail.

```
AssertionError: expected Object { name: 'Ink Pen', slug: 'ink-pen' } to equal Object { name: 'Pencil', slug: 'pencil', id: 1 } (at name, Ahas 'Ink Pen' and B has 'Pencil')
+ expected - actual

   {
  -  "name": "Ink Pen"
  -  "slug": "ink-pen"
  +  "id": 1
  +  "name": "Pencil"
  +  "slug": "pencil"
   }
```

Let's take a closer look at our new test. In order to make it fail with the current implementation, we need to find a different scenario compared to what is covered by our unit test. We could simply change the data, but that would add only little value to our test suite. Instead, we took this opportunity to cover another requirement of "get product details" operation - it should return the details of the product that matches the "slug" parameter passed in the arguments.

The next step in front of us is bigger than is usual in incremental TDD workflow. We need to connect to our database and define classes to work with the data.


## Define Product model, repository and data-source

LoopBack is rather agnostic when it comes to accessing databases, you can choose any package from the npm module ecosystem. On the other hand, we also want LoopBack users to have a recommended solution that's covered by our support. Welcome to `@loopback/repository`, a TypeScript facade for the existing `loopback-datasource-juggler` implementation from LoopBack 3.x.

 1. Define `Product` model in `src/models/product.model.ts`

    ```ts
    import {Entity, model, property} from '@loopback/repository';

    @model()
    export class Product extends Entity {
      @property({
        description: 'The unique identifier for a product',
        type: 'number',
        id: true,
      })
      id: number;

      @property({type: 'string', required: true})
      name: string;

      @property({type: 'string', required: true})
      slug: string;

      @property({type: 'number', required: true})
      price: number;

      // Add the remaining properties yourself:
      // description, available, category, label, endData
    }
    ```

    **TODO(bajtos) Find out how to re-use ProductBaseSchema for the model definition**

 2. Define a datasource representing a single source of data, typically a database. In this text, we will be using in-memory storage. In real applications, just replace `memory` connector with the connector for your database (`postgresql`, `mongodb`, etc.).

    Create `src/datasources/db.datasource.ts` with the following content:

    ```ts
    import {juggler, DataSourceConstructor} from '@loopback/repository';

    export const db = new DataSourceConstructor({
      connector: 'memory',
    });
    ```

 3. Define `ProductRepository` in `src/repositories/product.repository.ts`

    ```ts
    import {DefaultCrudRepository, DataSourceType} from '@loopback/repository';
    import {Product} from '../models/product.model';
    import {db} from '../datasources/db.datasource';

    export class ProductRepository extends DefaultCrudRepository<
      Product,
      typeof Product.prototype.id
    > {
      constructor() {
        super(Product, db);
      }
    }
    ```

See [[Persisting Data with Repositories]] for more details on this topic.

## Update test helpers and the controller use real model and repository

Rework `givenEmptyDatabase` and `givenProduct` as follows:

```ts
async function givenEmptyDatabase() {
  await new ProductRepository().deleteAll();
}

async function givenProduct(data: Partial<Product>) {
  return await new ProductRepository().create(Object.assign({
    name: 'a-product-name',
    slug: 'a-product-slug',
    price: 1,
    description: 'a-product-description',
    available: true,
  }, data));
}
```

Notice that `givenProduct` is filling in required properties with sensible defaults. This is allow tests to provide only a small subset of properties that are strictly required by the tested scenario. This is important for multiple reasons:

 1. It makes tests easier to understand, because it's immediately clear what model properties are relevant to the test. If the test was setting all required properties, it would be difficult to tell whether some of those properties may be actually relevant to the tested scenario.

 2. It makes tests easier to maintain. As our data model evolves, we will eventually need to add more required properties. If the tests were building product instances manually, we would have to fix all tests to set the new required property. With a shared helper, there is only a single place where to add a value for the new required property.

Now that our tests are setting up the test data correctly, it's time to rework `ProductController` to make the tests pass again.

```ts
import {ProductRepository} from '../repositories/product.repository';
import {Product} from '../models/product.model';

export class ProductController {
  repository: ProductRepository = new ProductRepository();

  async getDetails(slug: string): Promise<Product> {
    const found = await this.repository.find({where: {slug}});
    // TODO: handle "not found" case
    return found[0];
  }
}
```

Run the tests again and observe few facts that may surprise you.

 1. The acceptance test is failing: the response contains some expected properties (slug, name),
   but is missing most of other properties.

 2. The API smoke test is failing with a cryptic error.

 3. The unit test is passing, despite the fact that it's not setting up any data at all!

Let's take a look at the acceptance test first. A quick review of the source code should tell us what's the problem - the test is relying on `givenEmptyDatabase` and `givenProduct` helpers, but these helpers are not fully implemented yet. Let's fix that reusing the helpers from our integration test - move the helpers to `test/helpers/database.helpers.ts` and update both the acceptance and the integration tests to import the helpers from there.

To find out why the API smoke test is failing, you can start the application via `node .` and request the tested endpoint for example using `curl`. You will see that the server responds with 200 OK and an empty response body. This is because our `getDetails` implementation returns `undefined` when no product matching the slug was found. This can be fixed by adding a `before` hook to the smoke test. The hook should populate the database with the test data assumed by the examples in the Swagger specification by leveraging existing helpers `givenEmptyDatabase` and `givenProduct`.

Now back to our first unit test. It may be a puzzle to figure out why the test is passing, although the answer is simple: our integration and acceptance tests are setting up data in the database, the unit test does not clear the database (because it should not use it at all!) and accidentally happen
to expect the same data as one of the other tests.

## Decouple Controller from Repository

This shows us a flaw in our current design of the ProductController - it's difficult to test it in isolation. Let's fix that by making the dependency on `ModelRepository` explicit and allow controller users to provide a custom implementation.

```ts
class ProductController {
  constructor(public repository: ProductRepository) {}

  // ...
}
```

_A note for people familiar with pure test-driven development: If we wanted to follow pure test-driven development, then we would define a minimal repository interface describing only the methods actually used by our controller. This will allow us to discover the best repository API that serves the need of our controller. However, we don't want to design a new repository API, we want to re-use the repository implementation provided by LoopBack. Therefore using the actual Repository class/interface is the right approach._

In traditional OOP languages like Java or C#, in order to allow the unit tests to provide a custom implementation of the repository API, the controller needs to depend on an interface describing the API, and the repository implementation needs to implement this interface. The situation is easier in JavaScript and TypeScript. Thanks to the dynamic nature of the language, it's possible to mock/stub entire classes. The [(sinon]http://sinonjs.org/), which comes bundled in `@loopback/testlab`, makes this very easy.

Here is the updated unit test leveraging dependency injection:

```ts
import {ProductController, ProductRepository} from '../..';
import {expect, sinon} from '@loopback/testlab';

describe('ProductController', () => {
  let repository: ProductRepository;
  beforeEach(givenStubbedRepository);

  describe('getDetails()', () => {
    it('retrieves details of a product', async () => {
      const controller = new ProductController(repository);
      const findStub = repository.find as sinon.SinonStub;
      findStub.resolves([
        {
          id: 1,
          name: 'Ink Pen',
          slug: 'ink-pen',
        },
      ]);

      const details = await controller.getDetails('ink-pen');

      expect(details).to.containDeep({
        name: 'Ink Pen',
        slug: 'ink-pen',
      });
      expect(findStub).to.be.calledWithMatch({where: {slug: 'ink-pen'}});
    });
  });

  function givenStubbedRepository() {
    repository = sinon.createStubInstance(ProductRepository);
  }
});
```

The new unit test is passing now, but our integration and acceptance tests are broken again!

 1. Fix the integration test by changing how the controller is created - inject `new ProductRepository()` into the repository argument.

 2. Fix the acceptance test by annotating `ProductController`'s `repository` argument with `@inject('repositories.Product')`
    and binding the `ProductRepository` in the main application file where we are also binding controllers.

## Handle product not found

When we wrote the first implementation of `getDetails`, we assumed the slug always refer to an existing product, which obviously is not always true. Let's fix our controller to correctly handle this error situation.

Start with a failing unit test:

```ts
it('returns 404 Not Found for unknown slug', async () => {
  const controller = new ProductController(repository);
  const findStub = repository.find as sinon.SinonStub;
  findStub.resolves([]);

  try {
    await controller.getDetails('unknown-slug');
    throw new Error('getDetails should have thrown and error');
  } catch (err) {
    expect(err).to.have.property('statusCode', 404);
    expect(err.message).to.match(/not found/i);
  }
});
```

Then fix `getDetails` implementation:

```ts
// ...
import {HttpErrors} from '@loopback/core';

export class ProductController {
  // ...

  async getDetails(slug: string): Promise<Product> {
    const found = await this.repository.find({where: {slug}});
    if (!found.length) {
      throw new HttpErrors.NotFound(`Slug not found: ${slug}`);
    }
    return found[0];
  }
}
```

---

**EVERYTHING BELOW THIS LINE IS TO BE DONE**

---

# Custom sequence

 - customize your sequence to add app wide functionality

# Preparing your API for consumption
- Documentation
- Public endpoint for the swagger spec (for discovery)
- more?

# Closing thoughts

Congratulations! You now have successfully created and tested an API with LoopBack Next. We hope you enjoy the test-drive. Your feedback matters and please share your thoughts with us.

We would like to remind you that this is just the beginning of the full LoopBack Next Experience. The first beta release lays out the new foundation of LoopBack for extension developers. It also demonstrates a path to create REST APIs from OpenAPI specs together with Controllers and Repositories. More and more features will be added in the coming weeks and months. Here is a sneak peek of what's coming: 

- More extension points and extensions
  - https://github.com/strongloop/loopback-next/issues/512

- Authorization component
  - https://github.com/strongloop/loopback-next/issues/538

- Fully-fledged API explorer
  - https://github.com/strongloop/loopback-next/issues/559

- Complete repository/service story for backend interactions
  - https://github.com/strongloop/loopback-next/issues/419
  - https://github.com/strongloop/loopback-next/issues/537
  - https://github.com/strongloop/loopback-next/issues/522

- Declarative support for various constructs
  - https://github.com/strongloop/loopback-next/issues/441
  - https://github.com/strongloop/loopback-next/issues/461

- Alignment of microservices and cloud native experience
  - https://github.com/strongloop/loopback-next/issues/442
  - https://github.com/strongloop/loopback-next/issues/25

- Tooling
  - https://github.com/strongloop/loopback-next/issues/361

- Plain JavaScript
  - https://github.com/strongloop/loopback-next/issues/560

The train is moving and welcome on board. Your participation and contribution will make LoopBack Next an even more powerful framework and greater community/ecosystem. The team is very excited about the new journey. We look forward to working with you on more ideas, more pull requests, and more extension modules. Let's make LoopBack Next rock together.
