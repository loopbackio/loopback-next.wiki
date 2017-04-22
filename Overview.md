LoopBack.next is a development kit consisting of a Node.js framework, related tooling and best practices that make it easy to build modern applications that require complex integrations.

- Fast, small, powerful, extensible core
- Generate real APIs with a single command
- Define your data and endpoints with OpenAPI
- No maintenance of generated code

Built on [Node.js](https://nodejs.org/en/) and [TypeScript](https://github.com/strongloop/loopback-next/wiki/FAQ#why-typescript).

# Framework architecture

![](https://github.com/strongloop/loopback-next/blob/master/docs/img/domain.png?raw=true&token=AAcNlHPiOHbo8zybUU4Q3XVZLdNe28Q4ks5YpfN5wA%3D%3D)

- (TODO) Short explanation of diagram and how some of the constructs link together

Contruct|Definition
:--|:--
[[Application]]|A container for Bindings, [Controllers](https://github.com/strongloop/loopback-next/wiki/Controller), [Repositories](https://github.com/strongloop/loopback-next/wiki/Repository), and [Models](https://github.com/strongloop/loopback-next/wiki/Model).
[[API specification]]|An [OpenAPI](https://www.openapis.org) document containing metadata (verbs, paths, headers, etc) a client needs to make a valid request to the API.
[[Controller]]|The implementation of API endpoints.
[[Service]]|Operations implemented in an external system.
[[Repository]]|A type of [[Service]] representing a collection of data within a DataSource.
[[Model]]|Defines your application data and how it is connected to other data.
[[DataSource]]|A named configuration for data that exists in an external system.
[[Connector]]|An interface that abstracts underlying backend systems (ie. database, web service, etc).

> The architecture is completely redesigned when compared to older versions of LoopBack, see [[LoopBack 3 vs LoopBack 4]] and [[Migration guide]] for details.

---

Next: [[Installation]]