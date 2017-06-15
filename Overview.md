LoopBack.next is a platform consisting of a Node.js framework, related tooling and best practices that make it easy to build modern applications that require complex integrations.

- Fast, small, powerful, extensible core
- Generate real APIs with a single command
- Define your data and endpoints with OpenAPI
- No maintenance of generated code

Built on [Node.js](https://nodejs.org/en/) and [TypeScript](https://github.com/strongloop/loopback-next/wiki/FAQ#why-typescript).

## Framework architecture

```
Component -> Application/Context -> Controller+API specification -> Services or Repository+Model -> DataSource+Connector
```

Contruct|Definition
:--|:--
[[Component]]|A resuable bundle of Bindings, [Controllers](https://github.com/strongloop/loopback-next/wiki/Controller), [Services](https://github.com/strongloop/loopback-next/wiki/Service), [Repositories](https://github.com/strongloop/loopback-next/wiki/Repository), and [Models](https://github.com/strongloop/loopback-next/wiki/Model).
[[Application]]|A container of components.
[[Context]]|An encapsulation of request and response objects provides useful values for writing web applications and APIs.
[[Controller]]|The implementation of API endpoints.
[[API specification]]|An [OpenAPI](https://www.openapis.org) document containing metadata (verbs, paths, headers, etc) a client needs to make a valid request to the API.
[[Service]]|Operations implemented in an external system.
[[Repository]]|A type of [[Service]] representing a collection of data within a DataSource.
[[Model]]|Defines your application data and how it is connected to other data.
[[DataSource]]|A named configuration for data that exists in an external system.
[[Connector]]|An interface that abstracts underlying backend systems (ie. database, web service, etc).

> The architecture is completely redesigned when compared to older versions of LoopBack, see [[LoopBack 3 vs LoopBack 4]] and [[Migration guide]] for details.

## Note about JavaScript

LoopBack.next itself is written in [TypeScript](https://www.typescriptlang.org) (that compiles to JavaScript), but it supports applications written in both TypeScript and JavaScript. The documentation assumes you have a basic understanding of the JavaScript language; and when it says "JavaScript" it is understood to mean ES6.

Some of the examples use EcmaScript version 6 (ES6) syntax. We encourage you to get familiar with ES6 constructs such as arrow functions, classes, template literals, let, and const statements. 
