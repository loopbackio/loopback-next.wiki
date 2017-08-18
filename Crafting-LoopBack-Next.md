# Background

[LoopBack](http://loopback.io) is an open source Node.js framework built for API and Microservice developers. Its primary goal is to help create APIs from existing services/databases and expose them as endpoints for client applications. LoopBack connects the dots between accepting API requests and interacting with backend resources and establishes itself as the API composition layer to differentiate from other frameworks, such as [Express](https://expressjs.com), [Hapi](https://hapijs.com), and [Sails](http://sailsjs.com). 

The current version of LoopBack (2.x & 3.x) is built on the popular [Express framework](https://expressjs.com/). That was the right decision we made three and half years ago when LookBack was born. LoopBack has been benefitting from the Express ecosystem (including middleware and knowledge) along the way as LoopBack grows its own community. To some extent, Express is the core foundation for current version of LoopBack and Express middleware is underlying extension points. But the limitation starts to bug us and slow us down as LoopBack introduces more capabilities.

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