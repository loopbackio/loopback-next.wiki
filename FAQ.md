# What’s the vision behind LoopBack.next?
- Make it even easier to build apps that require complex integrations
- Enabling an ecosystem of extensions
- Small, fast, flexible, powerful core
- Suitable for small and large teams
- Minimally opinionated, enforce your team's opinions instead

# What’s the timeline for LoopBack.next?
See [[Upcoming releases]].

# When can we see a demo?
See [loopback-next-example](https://github.com/strongloop/loopback-next-example).

# What are the planned features for LoopBack.next?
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
- and more at [[Feature proposals]]

Add your feature requests at [loopback-next/issues/new](https://github.com/strongloop/loopback-next/issues/new).

# Why TypeScript?
See [#6](https://github.com/strongloop/loopback-next/issues/6) and most notably [this comment](https://github.com/strongloop/loopback-next/issues/6#issuecomment-272205289).

# Does JavaScript still work?

## Note about JavaScript

LoopBack.next itself is written in [TypeScript](https://www.typescriptlang.org) (that compiles to JavaScript), but it supports applications written in both TypeScript and JavaScript. The documentation assumes you have a basic understanding of the JavaScript language; and when it says "JavaScript" it is understood to mean ES6.

Some of the examples use EcmaScript version 6 (ES6) syntax. We encourage you to get familiar with ES6 constructs such as arrow functions, classes, template literals, let, and const statements. 

# LoopBack 3 vs LoopBack 4

See https://github.com/strongloop/loopback-next/wiki/LoopBack-3-vs-LoopBack-4.
