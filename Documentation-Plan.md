- [Overview](#overview)
- [API Documentation](#api-documentation)
- [Documentation Outline](#documentation-outline)
- [Loose Ends](#loose-ends)

## Overview

LoopBack.next is currently in alpha release and in process of being documented. Read this brief guide to understand how to contribute to docs or how to consume the documentation.

### Source of Truth

Until beta release, **the docs will act as the "source of truth" or specification for LoopBack.next**. If examples in the documentation fail to run it is likely that something is not yet implemented. These items should be marked with **missing** or **not implemented**.

We are documenting the project this way because we need a concrete specification for how all the moving parts work together from an end user perspective. Once we move to beta, this approach will certainly change to a more standard: code is the source of truth, documentation reflects the code.

**Caveat: API Docs**

The exception is the in-source API documentation, which should always reflect the code no matter if it matches the other documentation.

### JavaScript Flavour

Like other modern JavaScript frameworks (eg. [`Angular 2`](https://angular.io/) and [`React`](https://facebook.github.io/react/)) LoopBack.next has an opinion about what flavour of JavaScript you should be using in your application. Here is the basic recipe.

The starting point of this flavour of JavaSript is [`es6`](http://www.ecma-international.org/ecma-262/6.0/). It includes a couple non standard add-ons:

 - decorators
 - `async` / `await`
 - es2015-modules

**All examples and snippets in the documentation should use this flavor of JavaScript.**

## API Documentation

We will use [TypeDoc](http://typedoc.org/) for API documentation.

General plan is to have app like apidocs.strongloop.com that calls TypeDoc or .ts modules and strong-docs for .js modules.

**Temporary API Reference (until we publish to npm/apidocs.strongloop.com)**

*   [authentication](https://strongloop.github.io/loopback-next-apidocs/pac-auth/index.html)
*   [context](https://strongloop.github.io/loopback-next-apidocs/pac-context/index.html)
*   [core](https://strongloop.github.io/loopback-next-apidocs/pac-core/index.html)
*   [openapi-spec](https://strongloop.github.io/loopback-next-apidocs/pac-open-api-spec/index.html)
*   [openapi-spec-builder](https://strongloop.github.io/loopback-next-apidocs/pac-open-api-spec-builder/index.html)
*   [repository](https://strongloop.github.io/loopback-next-apidocs/pac-repository/index.html)

## Documentation Outline

- Homepage @ritch @superkhau
- Hello World @superkhau
- Sequences @ritch @rashmi
- Decorators @ritch @deepak/@siddhi
- Using Components @superkhau / @rashmi
- Controllers @bajtos
- Routes @bajtos
- Schemas @bajtos
- Model @raymondfeng @ritch
- DataSources @raymondfeng @ritch
- Databases @raymondfeng @ritch
- Calling other APIs and Web Services @ritch @raymondfeng @rashmi
- Writing Components @superkhau @deepak
- Testing Your Application @superkhau @bajtos

### Homepage
- Tagline
- Get started guide link
- Take the tutorial link
- The simple pitch for LoopBack.next
  - How does LoopBack.next make it easy to build APIs?
    - 1 paragraph on what it does
    - 1 paragraph on why it makes it easy
  - How does LoopBack.next help you follow best pracitces?
    - 1 paragraph on what it does
    - 1 paragraph on how it helps you follow best practices
  - Why is it worth learning LoopBack.next?
    - 1 paragraph on what it does
    - 1 paragraph on why it makes it easy

### Hello World
- The smallest possible to use LoopBack.next
  - A simple hello world sequence (no controllers or decorators)
  - Here is how you try it out
- What is an application?
  - A container of a single sequence, and zero or more components
- An Application has one sequence (more on this later)
- A note on typescript
  - We assume you understand JavaScript - see mozilla for more info
  - We assume you understand TypeScript - see msft for more info
  - We use es6 / es7 and TypeScript we encourage you to familiarize yourself with those
 - Next section 

### Sequences
- What is a `Sequence`?
   - Allows you to do exactly what you want during the request / response lifecycle
   - Simplest possible example of a sequence with just `this.sendResponse()`
   - No decorators
- An application has one sequence
- How to create a basic `Sequence`
  - Finding controller methods based on routes / api specs
  - Parsing and validating arguments from the request url, headers, and body
  - Invoking controller method
  - Serialize the result (typically to JSON) and write HTTP response data
  - Sending errors

### Decorators
- What is a decorator
  - A decorator allows you annonate your classes with metadata.
  - simple example `@authenticate`
- How to use decorators (what are the features)
  - Define routes (@api)
  - Define access controls
  - Compose and customize decorators
- Note: you have to use babel or typescript for decorator support

### Using Components
- What is a component?
  - Its a library of LoopBack classes, functions, and decorators
- How do I use components?
  - Simple example using a component and `@inject`
- Using npm to install packages
- List of @loopback packages
  - `@loopback/core`
  - `@loopback/authentication`
- Example of defining an `Application` that uses [x,y,z] components

### Controllers
- What is a `Controller`?
  - Simplest possible example of a Controller
    - app.controller()
    - a few methods
    - no usage of @api
  - What does the controller help you do
    - Grouping / organizing of related business logic
  - How to create a basic `Controller` (beyond the hello world)
    - Using DI (@inject)
    - Using annotations (eg. @authenticate)
    - Defining routes via sugar annoations (@get, @post, @all)
    - Errors
    - Using `async` / `await` and `Promise`s

### Routes
- What is an API Specification?
  - Defines the routes your application can handle
  - How to:
    - Defining routes via API Specification (@api)
    - Defining arguments via API Specification (@api)
    - Defining responses via API Specification (@api)
    - Defining schemas/definitions (aka Models) via API Specification (@api)
controller

### Schemas
- What is a Schema?
- How to:
  - Define a schema for a route response
  - Define a model with a schema

### Model
- What is a model?
  - Simple example of a model
- How to:
  - Define validation rules
  - Use JSON Schema to define
  - Share schemas between models and controller api specifications

### DataSources
- What is a DataSource?
- What is a Connector?
- Two basic use cases:
  - databases
  - integrating with other APIs and Services

### Databases
- What is a Repository?
- How to:
  - Setting up a Repository
  - Using repositories with controllers
  - reusing models between services and controllers

### Calling other APIs and Web Services
- What is a Service?
- What is a DataSource?
- What is a Connector?
- How to:
  - Setting up a Service
  - Using services with controllers
  - reusing models between services and controllers

### Writing Components
- What is a Provider?
  - Simple example of a Provider
- How to write components
  - Providers
  - Decorators
  - Advance Context Usage

### Testing Your Application
- What is testlab?
  - Simple example testing a controller
- How to:
  - test your api
  - test your sequence
  - test your controllers
  - test your repositories
  - test your services
  - validating api specs
  - creating mocks
  - creating stubs
  - creating spys

## Loose Ends

The following pages exist in the wiki, but are not in the navigation sidebar.  They should either be consolidated with other pages, added to the sidebar, deleted, or included in the docs in some other way.  Most importantly, they should not be forgotten!

- [[Introduction to LoopBack Next development]] (original draft of Tetsuo's blog)
- [[Persisting Data with Repositories]] - Can this be consolidated with [[Repositories]]?

These are "stub pages with little or no content - need to either delete or complete:
- [[API Specification]]
- [[Application]]
- [[Connector]]
- [[DataSource]]
- [[Model]]
- [[Server]]
- [[Services]]
- [[Tools]]
- [[Images]] (this looks superfluous - confirm)


