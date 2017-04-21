### 1. What’s the vision behind LoopBack.next?
 - Make it even easier to build apps that require complex integrations
 - Enabling an ecosystem of extensions
 - Small, fast, flexible, powerful core
 - Suitable for small and large teams
 - Minimally opinionated, enforce your team's opinions instead

### 2. What’s the timeline for LoopBack.next?

See the [[Upcoming releases]].

### 3. When can we see a demo?

Look at the [loopback-next-example](https://github.com/strongloop/loopback-next-example)

### 4. What are the planned features for LoopBack.next?

 - 100% promise-based APIs and async and await as first-class keywords.
 - Being able to choose to use JavaScript or TypeScript.
 - Better extensibility, ability to override any aspect of the framework (for example, no more built-in User  - model pain, easily replace parts of ACL with your own).
 - Define APIs / remote methods with OpenAPI (Swagger).
 - Organize business and other logic into controllers with their own opinionated API or generate an PersistedModel style API.
 - Better routing performance
 - React SDK
 - Create GraphQL based APIs
 - GraphQL => juggler integration
 - Advanced declarative caching support
 - New DSL for defining APIs / Models
 - Completely new tooling w/ Visual Studio Code integration
 - and more... [create an issue](https://github.com/strongloop/loopback-next/issues)

# Why TypeScript?

Start here: [isssue #6](https://github.com/strongloop/loopback-next/issues/6) and most notably [this comment](https://github.com/strongloop/loopback-next/issues/6#issuecomment-272205289)

# Does JavaScript still work?

- Yes + brief explanation of how we plan on supporting it

# LoopBack 3 vs LoopBack 4

In Loopback (2.x/3.x), models were responsible for both accessing data in other systems (databases, SOAP services, etc.) and providing the application's external REST API. This made it easy to quickly build a REST interface for an existing database, but difficult to customize the REST API and fine-tune it to the needs of application clients.

LoopBack v4 is moving to the well-known Model-(View-)Controller pattern, where the code responsible for data access and manipulation is separated from the code responsible for implementing the REST API.

In loopback-next-example we demonstrate this loose coupling. Facade is our the top level service that serves the account summary api, and is dependent on the three Account, Customer and Transaction services. But the facade only aggregates the call to the three services, and not tighly coupled with the service implementation, and thats why it can vary independent of the three services. We can define the apis in facade the way we want. Thus code responsible for data access and manipulation is seperated from the code responsible for implementing client side APIs.
