### Announcing LoopBack Next

#### History

In 2013 LoopBack started as the joining of several efforts ([Deployd](http://deployd.com), Free-Lunch) [to create a Backend-as-a-Service](https://strongloop.com/strongblog/announcing-loopback-an-open-source-mobile-backend-as-a-service-based-on-node-js/). We listened closely to our users and quickly learned that what they needed wasn't a Backend-as-a-Service itself, but a framework to build those kind of services. We based LoopBack on open standards and specifications to ensure compatibility. We developed LoopBack in the open to ensure so we could pay close attention to the problems faced by LoopBack users.

#### What's Next?

LoopBack's very active user base means that the core team gets many feature requests. LoopBack users have asked for support for features such as [ES6 classes](https://github.com/strongloop/loopback/issues/2083), [TypeScript](https://github.com/strongloop/loopback/issues/1692), and [GraphQL](https://github.com/strongloop/loopback/issues/1841) and many others.

The core code has reached a point in complexity which makes these sort of features hard or impossible to add. This complexity also makes it difficult to add new contributors to the project.

We also have ideas about how to make developing with LoopBack faster and easier. We're working on adding improved tooling, better integration with OpenAPI (Swagger), as well as making significant performance improvements.

The core LoopBack team has talked to thousands of people about LoopBack over the past three and a half years. What we've learned has changed our thinking about what users need and how frameworks like LoopBack should be built. 

The basic goal of LoopBack remains the same: to make your data usable. With LoopBack.next, our goal is to take the solid foundation of LoopBack and make it effortlessly extensible. 


#### What's Changing?

We plan on adding some important new features:

 - 100% promise based APIs + `async` and `await` as first class keywords
 - Being able to choose to use JavaScript or **TypeScript**
 - Better extensibility, ability to override any aspect of the framework (eg. no more built in User model pain, easily replace parts of ACL with your own)
 - Define APIs / remote methods with OpenAPI (Swagger)
 - Organize business and other logic into controllers with their own opinionated API or generate an PersistedModel style API
 - Better routing performance / using new Trie-based router
 - plus other user driven features

#### What's The Same? 

We are committed to providing the same features and user experience as in previous versions of LoopBack. We are aware that migrating major versions can suck, and we will work to make upgrading to LoopBack.next as easy as possible.

 - You'll still be able to automatically generate APIs based on a model
 - You'll still be able to use the DataSource Juggler and connectors from 3.x
 - You'll still be able to use the same query syntax

 #### Get Involved

 We've been lucky that the users of LoopBack have created an active ecosystem around the framework. With LoopBack.next, there will be even more ways for users to extend, expand, and augment LoopBack functionality. Although there's a long way to go before the first release of LoopBack.next, that means the time to get involved is now. 

As Jennifer Pahlka (of Code for America) likes to say, "Decisions are made by those who show up." Want to help decide what happens in LoopBack.next? All you have to do is show up. Take a look at where we are at now with the project in [the loopback-next repo](github.com/strongloop/loopback-next) and follow the project on GitHub to get updates on changes. Create issues to start conversations about what you care about.

Want to get involved but not sure where to start? Try one of these:

 - [Take a look at the LoopBack.next Overview](https://github.com/strongloop/loopback-next/wiki/Overview)
 - [Join the LoopBack.next contributors list](https://github.com/strongloop/loopback-next/issues/110)
 - [Chime in on the Controllers MegaThread](https://github.com/strongloop/loopback-next/issues/111)
 - [Read more about whats on the Roadmap](https://github.com/strongloop/loopback-next/wiki/Roadmap)
 - <!-- Place this tag where you want the button to render. -->
<a class="github-button" href="https://github.com/strongloop/loopback-next" data-style="mega" data-count-href="/strongloop/loopback-next/stargazers" data-count-api="/repos/strongloop/loopback-next#stargazers_count" data-count-aria-label="# stargazers on GitHub" aria-label="Star strongloop/loopback-next on GitHub">Star</a>
