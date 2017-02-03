# Spike: LoopBack + Native TypeScript

This wiki entry documents our findings during the spike to rewrite / introduce TypeScript into LoopBack as a `first class citizen`. We will outline the experience we had doing so below and provide suggestions for next steps.

## **To native or not to native that is the question.**

When adopting TypeScript we have two choices:

 - native - or rewrite LoopBack in TypeScript
 - userland - document and support TypeScript in user apps


### **Native**

Pros
 - Dog fooding / practice what we preach
 - Easier for everyone to grok source code
 - Forces us to recommend and use the same best practices
 - Prior art for Dependency Injection
 - Documentation improvements with ts doc generation
 - Could still support vanilla JS without much effort
 - Take advantage of new features without compilation (see: `ts-node`)
 - Intellisense everywhere (eg. in all loopback modules and userland apps)
 - Dev time checking everywhere (eg. typeos checked, linting ensured without tooling)
 - `async` and `await` everywhere 
 - annotations


Cons
 - Learning curve for TypeScript and its env's (eg. VS: Code)
 - Introducing large breaking changes
 - New programming model (eg. much more of a focus on OO)
 - Not so common in node.js
 - Major refactor / rewrites required
 - Some tooling is flaky (eg. vs code on mac os sierra)
 - Sooooo many classes / much more Java like (in the bad sense)
 - Missing typings for `dirty-chai` - see https://github.com/prodatakey/dirty-chai/issues/21

Additional concerns from https://github.com/strongloop/loopback-next/issues/6

 - [ ] We want 3rd party packages to be able to contribute models/controllers. How to handle access to base Model/Class from those packages? See https://github.com/strongloop/loopback-next/issues/6#issuecomment-272437653
 - [ ] Are static methods inherited in ES6/TypeScript classes? In the current design, most data-access methods are static, i.e. MyModel.create, and inherited from base PersistedModel.
 - Performance impacts: Promises seems to add 2x runtime overhead to callbacks. Async/await adds 3-5x overhead on top of raw Bluebird promises.

### **Userland**

Pros
 - Allows us to claim another language
 - Much simpler to implement (mostly documentation and ts def file generation)
 - No major refactor required


Cons
 - The typescript support would only be for the framework, not your app.
 - Users have to be aware that TypeScript isn't natively supported
 - Users need to figure out how to use TypeScript on your own (with help of docs)
 - Users need to figure out a complex build setup
 - Documentation will likely be lacking as we won't be thinking about TS use cases
 - Only surface deep advantages (eg. code completion for loopback methods)
 - No help with building your application / best practices
 - Large manual documentation effort (examples in javascript + typescript)

