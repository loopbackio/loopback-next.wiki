# Background

[LoopBack](http://loopback.io) is an open source Node.js framework built for API and Microservice developers. Its primary goal is to help create APIs from existing services/databases and expose them as endpoints for client applications. LoopBack connects the dots between accepting API requests and interacting with backend resources and establishes itself as the API composition layer to differentiate from other frameworks, such as [Express](https://expressjs.com), [Hapi](https://hapijs.com), and [Sails](http://sailsjs.com). 

The current version of LoopBack (2.x & 3.x) is built on top of the popular [Express framework](https://expressjs.com/). In retrospect, that was the right and wise decision we made three and half years ago when LookBack was born. LoopBack not only can focus on adding values without reinventing the wheel but also benefits from the Express ecosystem, especially around middleware modules from NPM and valuable knowledge/support from the community. 

Behind the scene, LoopBack uses Express middleware as the plumbing to build its flavor of request/response pipeline for API use cases, such as authentication, authorization, and routing. Beyond the inbound HTTP processing, LoopBack also provides integration facilities such as models, datasources and connectors to allow API logic to interact with various backend systems, including databases, REST APIs, SOAP Web Services and gRPC Microservices. Such outbound interactions can be contained within Express and we had to introduce our own ways to make it happen.

Here are the gaps between what Express supports and what LoopBack needs for its own offering and ecosystem.

- Lack of extensibility

Express does not expose a registry or provide APIs to manage internal services, such as handlers or routers. For its purpose, Express only deals with middleware-like extensions that intercept http requests/responses. 

LoopBack needs much more extension points and extensions. 
  - Remote hooks
  - CRUD operation hooks
  - Connector hooks
  - Connectors
  - Datasources
  - Models
  - Middleware
  - Components

- Lack of composability

For example, `app.use()` is the only way to register a middleware. The order of middleware is determined by the order of `app.use`. This simplistic approach works for a single monolithic application where all middleware are known and arranged ahead of time. But it does not support the case that middleware from other components need to be added between existing ones. LoopBack has to introduce phase based extension and hack the Express to allow so.    

- Lack of declarative support

In Express, everything is done by JavaScript code as it works exactly as the web site claims: `Fast, unopinionated, minimalist web framework for Node.js`. On contrast, LoopBack is designed to facilitate API creations and compositions with conventions, patterns as best practices. More types of constructs are introduced.   

- Lack of dependency management

- Lack of configuration management

# Why a new core

- Extensibility
- Composability
- Pluggability

# What's in the core

## Service Registry/Container
## Dependency Injection
## Component as the packing model for extensions 

# Rebuilding LoopBack on top of the new core

## Sequence and actions

# Rebuilding a Hello application with LoopBack Next
## Hello-Extension

## Hello-World