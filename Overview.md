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

> The architecture is completely redesigned when compared to older versions of LoopBack, see [[LoopBack 3 vs LoopBack 4]] and [[Migration guide]] for details.

## Note about JavaScript

LoopBack.next itself is written in [TypeScript](https://www.typescriptlang.org) (that compiles to JavaScript), but it supports applications written in both TypeScript and JavaScript. The documentation assumes you have a basic understanding of the JavaScript language; and when it says "JavaScript" it is understood to mean ES6.

Some of the examples use EcmaScript version 6 (ES6) syntax. We encourage you to get familiar with ES6 constructs such as arrow functions, classes, template literals, let, and const statements. 
