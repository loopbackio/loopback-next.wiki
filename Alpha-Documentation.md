As of writing, LoopBack.next is in alpha and in process of being documented. Anyone interested in the documentation should read this brief guide to understand how to contribute to it or how to consume the documentation.

### Source of Truth

Until we release beta, **the docs will act as the source of truth or specification for LoopBack.next**. If examples in the documentation fail to run it is likely that something is not yet implemented. These items should be marked with **missing** or **not implemented**.

We are documenting the project this way because we need a concrete specification for how all the moving parts work together from an end user perspective. Once we move to beta, this approach will certainly change to a more standard: code is the source of truth, documentation reflects the code.

**Caveat: API Docs**

The exception is the in-source API documentation, which should always reflect the code no matter if it matches the other documentation.


### JavaScript Flavour

Like other modern JavaScript frameworks (eg. [`Angular 2`](https://angular.io/) and [`React`](https://facebook.github.io/react/)) LoopBack.next has an opinion about what flavour of JavaScript you should be using in your application. Here is the basic recipe.

The starting point of this flavour of JavaSript is [`es6`](http://www.ecma-international.org/ecma-262/6.0/). It includes a couple non standard add-ons:

 - decorators
 - `async` / `await`
 - es2015-modules

**All documentation should be written in this flavor of JavaScript.**



