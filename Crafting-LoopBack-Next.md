# Background

[LoopBack](http://loopback.io) is an open source Node.js framework built for API and Microservice developers. Its primary goal is to help create APIs from existing services/databases and expose them as endpoints for client applications. LoopBack connects the dots between accepting API requests and interacting with backend resources and establishes itself as the API composition layer to differentiate from other frameworks such as Express, Hapi, and Sails. 

The current version of LoopBack (2.x & 3.x) is built on the popular Express framework. That was the right decision we made three and half years ago when LookBack was born. LoopBack has been benefitting from the Express ecosystem (including middleware and knowledge) along the way as LoopBack grows its own community. To some extent, Express is the core foundation for current version of LoopBack and Express middleware is underlying extension points. But the limitation starts to bug us and slow us down as LoopBack introduces more capabilities.

- Lack of extensibility
- Lack of composability
- Lack of declarative support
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