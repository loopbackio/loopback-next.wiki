- [What is LoopBack.next](https://github.com/strongloop/loopback-next/wiki/Overview#what-is-loopbacknext)
- [Framework architecture](https://github.com/strongloop/loopback-next/wiki/Overview#framework-architecture)
  - [Application](https://github.com/strongloop/loopback-next/wiki/Overview#application)

# What is LoopBack.next?

A development environtment consisting of a Node.js framework, related tooling and best practices that make it easy to build modern applications that require complex integrations.

- Fast, small, powerful, extensible core
- Generate real APIs with a single command
- Define your data and endpoints with OpenAPI
- No maintenance of generated code

Built on [Node.js](https://nodejs.org/en/) and [TypeScript](https://github.com/strongloop/loopback-next/wiki/FAQ#why-typescript).

# Framework architecture

![](https://github.com/strongloop/loopback-next/blob/master/docs/img/domain.png?raw=true&token=AAcNlHPiOHbo8zybUU4Q3XVZLdNe28Q4ks5YpfN5wA%3D%3D)

```
+--------------------------
|Application
| +------------------------
| |Server(s)
| | +----------------------
| | |API specification(s)
| | | +--------------------
| | | |Controller(s)
| | | | +------------------
| | | | |Repository(s)
| | | | | +----------------
| | | | | |Model(s)
| | | | | | +--------------
| | | | | | |DataSource(s)
| | | | | | | +------------
| | | | | | | |Connector(s)
```

- (TODO) Short explanation of diagram and how some of the constructs link together



Contruct|Definition
:--|:--
[[Application]]|(TODO) and Servers?
[[API specification]]|An artifact that describes the API provided by the application.
[[Controller]]|A resource for handling HTTP requests/responses.
[[Repository]]/Collection|A resource for handling DB access.
[[Model]]|Represents a schema.
[[DataSource]]|A named configuration for a connector instance.
[[Connector]]|Implementing a set of operations to interact with its underlying backend.

> The architecture is completely redesigned from the ground up when compared to older versions of LoopBack, see [[LoopBack 3 vs LoopBack 4]] and [[Migration guide]] for details

---

Next: [[Installation]]