### Announcing LoopBack Next

 - some history on loopback and its principals, what we've learned
   - open source framework
   - make data more freely available
   - extensible
   - integration

#### History

3 and 1/2 years ago, LoopBack started as the joining of several efforts ([Deployd](http://deployd.com), Free-Lunch) [to create a Backend-as-a-Service](https://strongloop.com/strongblog/announcing-loopback-an-open-source-mobile-backend-as-a-service-based-on-node-js/). We listened closely to our users and quickly learned that what they needed wasn't a service itself, but a framework to build those kind of services. We based the framework on open standards and specifications to ensure compatibility. We developed it in the open to ensure extensibility but also so we could pay close attention to the problems faced by members of the LoopBack community.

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
