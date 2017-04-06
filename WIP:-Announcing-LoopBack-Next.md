### Announcing LoopBack Next

 - some history on loopback and its principals, what we've learned
   - open source framework
   - make data more freely available
   - extensible
   - integration

#### History

3 and 1/2 years ago, LoopBack started as the joining of several efforts ([Deployd](http://deployd.com), Free-Lunch) [to create a Backend-as-a-Service](https://strongloop.com/strongblog/announcing-loopback-an-open-source-mobile-backend-as-a-service-based-on-node-js/). We listened closely to our users and quickly learned that what they needed wasn't a Backend-as-a-Service itself, but a framework to build those kind of services. We based the framework on open standards and specifications to ensure compatibility. We developed it in the open to ensure so we could pay close attention to the problems faced by members of the LoopBack community.

Over the past year, the core team has been discussing what the next chapter should be in the LoopBack story. What we should do beyond our commitment to maintaining the framework. There are specific features you, our users, are asking for. Such as [ES6 classes](https://github.com/strongloop/loopback/issues/2083), [TypeScript](https://github.com/strongloop/loopback/issues/1692), and [GraphQL](https://github.com/strongloop/loopback/issues/1841).

These and other issues and features aren't easy, and in some cases not possible to fix given our current codebase. Also as we are onboarding new developers to the project, it is becoming more difficult to maintain code consistency and effectively educate everyone about the nuances of certain areas of the source.

Besides things you are asking us for, we also have ideas on how to make developing with LoopBack better. Improved tooling, better integration with Swagger/OpenAPI, significant performance improvements to name a few.

We came to the conclusion that the best way to achieve this was to rewrite LoopBack core using the lessons we've learned over the past 3 and 1/2 years. Our goal is to create a small, focused, and solid core that acts as a foundation that anyone can effortlessly extend to solve new and old problems.

Although we are rewriting the core code and tooling, we are still committing to the following:

 - maintaining the same simple API creation UX

 - we are announcing the next chapter of the framework
   - rewriting the core framework in typescript
   - keeping support for all connectors and juggler
   - enabling a new style of collab. and development (api design driven development)
   - you will still be able to easily generate an api in a few steps
   - features we are keeping, features that are going to move to eco system
   - high level roadmap
     - call for contributors
     - initial release of new loopback core with support for juggler@3.x
     - later release of new juggler

 - why are we doing this?
   - we need to do some re-architecting to support some features folks want
     - https://github.com/strongloop/loopback/issues/2083
   - we need a more scalable codebase
     - metrics on the codebase
     - typescript helps do this for us and for you
 
 - what can you look forward to?
   - https://github.com/strongloop/loopback/issues/2083
   - https://github.com/strongloop/loopback/issues/1692
   - https://github.com/strongloop/loopback/issues/1841

 - building an ecosystem
   - swagger router / controller
   - container/registry based extensions
   - repository
