LoopBack.next is a development environment consisting of a Node.js framework, related tooling and best practices that make it easy to build modern applications that require complex integrations.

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

Contruct|Definition
:--|:--
[[Application]]|A container for `Bindings`, `Controllers`, `Repositories`, and `Models`
[[API specification]]|An [OpenAPI](https://www.openapis.org) document containing metadata (verbs, paths, headers, etc) a client needs to make a valid request to the API
[[Controller]]|A resource for handling HTTP requests/responses
[[Repository]]|A resource for handling DB access
[[Model]]|Represents a schema
[[DataSource]]|A named configuration for a connector instance
[[Connector]]|Outbound connection to other systems

- (TODO) Short explanation of diagram and how some of the constructs link together

> The architecture is completely redesigned from the ground up when compared to older versions of LoopBack, see [[LoopBack 3 vs LoopBack 4]] and [[Migration guide]] for details

---

Next: [[Installation]]