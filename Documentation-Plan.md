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
