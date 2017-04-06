### Announcing LoopBack Next

#### History

3 and 1/2 years ago, LoopBack started as the joining of several efforts ([Deployd](http://deployd.com), Free-Lunch) [to create a Backend-as-a-Service](https://strongloop.com/strongblog/announcing-loopback-an-open-source-mobile-backend-as-a-service-based-on-node-js/). We listened closely to our users and quickly learned that what they needed wasn't a Backend-as-a-Service itself, but a framework to build those kind of services. We based the framework on open standards and specifications to ensure compatibility. We developed it in the open to ensure so we could pay close attention to the problems faced by members of the LoopBack community.

#### What's Next?

Recently the core team has been discussing what the next chapter should be in the LoopBack story. What we should do beyond our commitment to maintaining the framework. There are specific features you, our users, are asking for. Such as [ES6 classes](https://github.com/strongloop/loopback/issues/2083), [TypeScript](https://github.com/strongloop/loopback/issues/1692), and [GraphQL](https://github.com/strongloop/loopback/issues/1841).

The core code has gotten a little long in the tooth. Features aren't easy to add and in some cases not possible given our current code-base. As we are on-boarding more developers onto the project, it has become more difficult to maintain code consistency and effectively educate everyone about the nuances of certain areas of the source.

We also have new ideas on how to make developing with LoopBack better. Improved tooling, better integration with Swagger/OpenAPI, significant performance improvements to name a few.

We came to the conclusion that the best way to achieve all of what is mentioned above is to rewrite LoopBack core and the relevant tooling using the lessons we've learned over the past 3 and 1/2 years. Our goal is to create a small, focused, and solid core that acts as a foundation that anyone can effortlessly extend to solve new and old problems.

#### Changes

Although we are rewriting the core code and tooling, we are still committed to providing the same features and user experience as in previous version of LoopBack. We are aware that migrating major versions can suck, and we will try to make that as easy as possible. We're keeping support for all connectors and the DataSource Juggler, which means any connector written against the 3.x API will continue to work in the next version of LoopBack (eg. 4.x).

We plan on adding some important new features:

 - 100% promise based APIs + `async` and `await` as first class keywords
 - being able to choose to use JavaScript or **TypeScript**
 - Define APIs / remote methods with Swagger/OpenAPI
 - Better extensibility, ability to override any aspect of the framework (eg. no more built in User model pain, easily replace parts of ACL with your own)
 - organize business and other logic into controllers with their own opinionated API or generate an PersistedModel style API
 - better routing performance / using new Trie-based router
 - and a lot more...

 #### A Call to Action

 This is just the beginning. We want you to be closely involved in this next chapter of the LoopBack story. We need your help. We want to hear your thoughts on the direction of the framework and what is important to you.

 Take a look at where we are at now with the project in [the loopback-next repo](github.com/strongloop/loopback-next) and follow the project on GitHub to get updates on changes. Create issues to start conversations about what you care about.