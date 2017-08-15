LoopBack is the easiest way to build complex and scalable APIs. It is a core component of various projects at IBM.

LoopBack is more than just a framework, it's an ecosystem that encourages developers to follow best practices through predefined standards. Let's walk through the following guidelines by building an API for a catalog of products using LoopBack.

- [Define your API](https://github.com/strongloop/loopback-next/wiki/Thinking-in-LoopBack#define-your-api)
- [Smoke test your API input/output](https://github.com/strongloop/loopback-next/wiki/Thinking-in-LoopBack#smoke-test-your-api)
- [Write acceptance tests for your business logic](https://github.com/strongloop/loopback-next/wiki/Thinking-in-LoopBack#write-acceptance-tests-for-your-business-logic)
- [Implement your business logic](https://github.com/strongloop/loopback-next/wiki/Thinking-in-LoopBack#implement-your-business-logic)
- [Wire everything together to meet the acceptance criteria](https://github.com/strongloop/loopback-next/wiki/Thinking-in-LoopBack#wire-everything-together-to-meet-the-acceptance-criteria)
- [Preparing your API for consumption](https://github.com/strongloop/loopback-next/wiki/Thinking-in-LoopBack#preparing-your-api-for-consumption)
- [Closing thoughts](https://github.com/strongloop/loopback-next/wiki/Thinking-in-LoopBack#closing-thoughts)

## Define your API

### Start with data
Sketch out some example API response data:
```js
const products = [
  {name: 'Headphones', price: 29.99, category: '/categories/accessories', available: true, deals: ['50% off', 'free shipping']},
  {name: 'Mouse', price: 32.99, category: '/categories/accessories', available: true, deals: ['30% off', 'free shipping']},
  {name: 'yPhone', price: 299.99, category: '/categories/phones', available: true, deals: ['free shipping']},
  {name: 'yBook', price: 5999.99, category: '/categories/computers', available: true}
];
```

Using the example above, separate the data into individual proper nouns:
- `CatalogItem` - Each object in the array above
- `Category` - Has a URL, and more information about the category
- `Product` - The name, price and other product information
- `Inventory` - The product availability
- `Deals` - Information about promotions on a group of products

### Outline the API
This is where we choose how fine or coarse grain our API will be by deciding which proper nouns above will be available as Resources. The easiest way to figure out which Resources are needed is by sketching out the URLs (without verbs) for your API:
 - `/products?{query}` - Search for products in the catalog
 - `/product/{slug}` - Get the details for a particular product
 - `/deals?{query}` - Search for deals
 - `/categories` - List all categories
 - `/category/{slug}` - Get the details for a particular category
 - `/category/{slug}/products?{query}` - Search for products in a particular category

### Break down the data into resources
Given these URLs, you'll need three resources:
 - `ProductResource`
 - `DealResource`
 - `CategoryResource`

This is where it's useful to determine similarities between our Resources (eg. the `ProductResource` and `DealResource` both have the same URL structure):

 - `/{pluralName}?{query}` - search with a query and the resource plural name
 - `/{name}/{slug}` - get details about the resource

### Using patterns to reduce duplication
To promote reusability in our API implementation, we can define a resource types with the following patterns:
```js
const SearchableResource = (resource) => ({
  paths: {
    [`/${resource.searchPath}`]: { // pattern
      parameters: [{ name: `${resource.name}`, type: "string", in: "query" }],
      get: {
        'x-operation-name': 'search',
        'x-controller-name': resource.controller,
        responses: {
          200: {
            description: "successful response",
            schema: resource.searchItemSchema
          }
        }
      }
    },
    [`/${resource.path}/{slug}`]: { // pattern
      parameters: [{ name: "slug", type: "string", in: "path" }],
      get: {
        'x-operation-name': 'getDetails',
        'x-controller-name': resource.controller,
        },
        responses: {
          200: {
            description: "successful response",
            schema: resource.detailSchema
          }
        }
      }
    }
  }
});
```

Now that we have a reusable resource we need to define the unique aspects of each actual Resource:

```shell
npm install --save deep-assign
```

```js
import deepAssign = require('deep-assign');
const BaseSchema = {
  type: "object",
  "properties": {
    "id": {
      "description": "The unique identifier for a product",
      "type": "integer"
    },
    "name": {
      "type": "string"
    },
    "slug": {
      "type": "string"
    }
  }
};

const ProductBaseSchema = deepAssign({}, BaseSchema, {
  "properties": {
    "price": {
      "type": "number",
      "minimum": 0,
      "exclusiveMinimum": true
    }
  }
});

const ProductSearchItemSchema = deepAssign({}, ProductBaseSchema, {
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

const ProductDetailSchema = deepAssign({}, ProductBaseSchema, {
  "properties": {
    "description": {
      "description": "the product description",
      "type": "string"
    }
  }
});

const DealSearchItemSchema = deepAssign({}, BaseSchema, {
  "properties": {
    "label": {
      "type": "string",
    },
    "endDate": {
      "type": "date"
    }
  }
});

const DealDetailSchema = deepAssign({}, BaseSchema, {
  "properties": {
    "label": {
      "type": "string",
    },
    "endDate": {
      "type": "date"
    }
  }
});

const CategoryListItemSchema = deepAssign({}, BaseSchema, {
  "properties": {
    "shortDescription": {
      "type": "string"
    }
  }
});

const CategoryDetailSchema = deepAssign({}, BaseSchema, {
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
  controller: 'Controller',
  searchItemSchema: ProductSearchItemSchema,
  detailSchema: ProductDetailSchema,
  searchPath: '/products',
  path: '/product',
  name: 'ProductResource'
});

const DealResource = SearchableResource({
  controller: 'Controller',
  searchItemSchema: DealSearchItemSchema,
  detailSchema: DeailescriptionSchema,
  searchPath: '/deals',
  path: '/deal',
  name: "DealResource"
});

const CategoryResource = SearchableResource({
  controller: 'Controller',
  searchItemSchema: ProductSearchItemSchema,
  detailSchema: {},
  searchPath: '/category/{slug}/products',
  path: '/category',
  name: "CategoryResource"
});

spec = deepAssign({}, spec, DealResource);
spec = deepAssign({}, spec, CategoryResource);
spec = deepAssign({}, spec, ProductResource);
```

The `spec` object above is a fully defined OpenAPI specification that LoopBack
can now use to build Routes to our Controllers.

### Outline your API

Our API outline is a high level specification of our API that only defines the
differences of each resources. This allows for us to build patterns and templates
that keep our implementation and specification free of duplication.


## Validate your API

## Smoke test your API input/output

Smoke test IO/ for my API (200) for every URL in the spec:
  - Define all the required inputs (category slugs, product slugs, example search queries)
  - Write a function that generates tests for each url in the `spec`
  - Run the smoke tests and watch them fail with 404 (this is a list of things to implement)

## Validating the API specification

At this point, we have an API specification generated by our API outline.
In order to ensure this specification is valid, we can use the validator provided by LoopBack Next testlab.

```js
import * as SwaggerParser from 'swagger-parser';
import {OpenApiSpec} from '@loopback/openapi-spec';

export async function validateApiSpec(spec: OpenApiSpec): Promise<void> {
  const opts: SwaggerParser.Options = { ... }

  await SwaggerParser.validate(spec, opts);
}
```

## Testing

We should run our validation code alongside other automated tests. Here is an example using validateApiSpec with `mocha`:

```js
import validateApiSpec from '@loopback/testlab';
import {OpenApiSpec} from '@loopback/openapi-spec';

describe('validate api spec', () => {
  // let spec: OpenApiSpec;

  it('api spec is valid', async () => {
    await validateApiSpec(spec);
  });
});
```

Once we confirm the specification of our API is valid, LoopBack has enough information to help generate acceptance tests for your API.

```shell
lb generate-tests acceptance|unit # (re)generates tests based on your API spec
```

> I think we should put generated tests alongside the standard dir structure (ie. test/acceptance/generated, test/unit/generated, etc).

```js
function generateTests(resources) {
  // generate tests
}

function testRequest(verb, path, operation) {
  // TBD
  const url = toRealUrl(path, operation.params);
  const body = buildBody(operation.params); // missing
  const qs = buildQuery(operation.params); // missing
  const fullUrl = buildFullUrl(url, qs); // missing
  return client[verb](fullUrl, body);
}
```

> I don't think we need above, the lb command should generate the static files so that when `npm test` is run normally, all the generated tests fail.

Let's try running the generated tests.

```shell
npm test # mocha
```

You should see many failures:

```
0 passing
```

With your definition, LoopBack is smart enough to give you basic smoke tests for your API (ensure expected input values are accepted and output values are returned). At this point, we are ready to make these tests pass by coding up your business logic.

# Write acceptance tests for your business logic
- Writing acceptance tests
 - for each smoke test you need an acceptance test

# Implement your business logic

- Implement controllers and unit tests (Test your controller in isolation) - mocking or stubbing the return values
  - Write a failing unit test for a controller
  - Create the Controller for the unit tests with hard coded return values until the unit tests and related smoke tests pass
  - (introduce spy/stubbing/mocking)
- Implement hard coded repos and services
  - Write a failing unit test for repos/services
  - Create the repos/services for the unit tests with hard coded return values until the unit tests pass


> Open up `test/acceptance/generated/searchable-resource.js` to see how the tests will be run.

Let's take care of the first failing resource in our tests. Let's start by creating a Product controller:

```js
import {Service} from '@loopback/service';
import {Repository} from '@loopback/repository';
import {DATASOURCE_CONFIG} from './config';

class ProductController {
  constructor() { // DI Service and Repository and DataSource
    this.productSearchService = new Service({
      url: 'http://search.acme.com/search'
    });
    this.products = new Repository('products', new DataSource(DATASOURCE_CONFIG));
  }
  async search(query) {
    const formattedQuery = formatQuery(query);
    const results = await this.productSearchService.search(formattedQuery);
    return results.map({
      productId, price, category, available
    } => {{
      id: productId, price, category, available
    }});
  }
  getDetails(slug) {
    const product = this.products.findOne({where: {slug: slug}});
    return {id: product.productId, ...product};
  }
}
```

## Introducing dependency injection

Notice how our Controller knows how to build the product `Service` and `Repository`?
This makes our Controller harder to test in isolation. Instead we can inject these dependencies.

## Mocking Controller dependencies

Before we wire up this Controller, let's test it in isolation via some unit testing. Let's start by testing the constructor:

```js
import expect from '@loopback/testing';
import ProductController from '../../controllers/product';

describe('ProductController', () => {
  let ProductController;

  describe('constructor', () => {
    it('registers provided dependencies correctly', () => {
      class Service {}
      const mockService = new Service(); // mock service
      class Repository {}
      const mockRepo = new Repository(); // mock repo
      ProductController = new ProductController(mockService, mockRepository);
      expect(ProductController.services.length).to.equal(2);
      expect(ProductController.services[0].name).to.equal(Service);
      expect(ProductController.services[0].name).to.equal(Repository);
    });
  });

  describe('search', () => {
    before(createProducts);

    it('returns the correct result for the given string', async () => {
      const query = {where: {name: 'Air freshener'}};
      const results = await productController.search(query);
      expect(results.length).to.equal(4);
    });

    function createProducts() {
      // use fake repo above and register some product instances
    }
  });

  describe('getDetails', () => {
    before(createProduct);

    it('returns the correct product for the given slug', () => {
      const slug = '/air-fresheners';
      const results = productController.getDetails(slug);
      expect(results.length).to.equal(1);
    });

    function createFakeProduct() {}
  });
});
```

## Mocking with dependency injection
 - now we need a mock app
 - providers for the dependencies above

# TODO
 - scaffold your app and configure it
 - organize operations into controllers
 - write failing controller unit tests
 - make them pass by implementing controller methods
 - customize your sequence to add app wide functionality

# Wire everything together to meet the acceptance criteria
- Replace hardcoded return values using services / repos (integration test)
    - Services (with connector) for third party
    - Test Service in isolation via unit test
    - Repositories (with DS and connectors)
    - run smoke tests

# Preparing your API for consumption
- Documentation
- Public endpoint for the swagger spec (for discovery)
- more?

# Closing thoughts
- Congrats, you now have an API that is fully tested (conclusion)
  - takeaways
  - where to go from here
  - tell us what you think at ...