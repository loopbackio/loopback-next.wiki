LoopBack.next is a platform consisting of a Node.js framework, related tooling and best practices that make it easy to build modern applications that require complex integrations.

- Fast, small, powerful, extensible core
- Generate real APIs with a single command
- Define your data and endpoints with OpenAPI
- No maintenance of generated code

Built on [Node.js](https://nodejs.org/en/) and [TypeScript](https://github.com/strongloop/loopback-next/wiki/FAQ#why-typescript).

# Framework architecture

```
.
├── index.ts               # The application entry point
├── package.json           # Contains a list of components
├── datasources.ts         # A list of external systems available to the app
├── todo                   # An example component
    ├── TodoController.ts  # A class implementing all todo end points
    ├── TodoModel.ts       # The properties and validations of a single todo
    ├── TodoRepository.ts  # A collection of todos in a database table
    ├── bindings.ts        # A list of bindings for the component
    ├── index.ts           # The component entry point
    └── test               # Container for component tests
         └── todo.test.ts  # An example component test
```

```
Component -> Application/Context) -> Controller+API specification -> Services or Repository+Model -> DataSource+Connector
```

Contruct|Definition
:--|:--
[[Component]]|A resuable bundle of Bindings, [Controllers](https://github.com/strongloop/loopback-next/wiki/Controller), [[Services]], [Repositories](https://github.com/strongloop/loopback-next/wiki/Repository), and [Models](https://github.com/strongloop/loopback-next/wiki/Model).
[[Application]]|A container of components.
[[Context]]|An encapsulation of request and response objects provides useful values for writing web applications and APIs.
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