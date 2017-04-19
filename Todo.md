- Ability to use either JavaScript or TypeScript.
- Better extensibility, ability to override any aspect of the framework (for example, no more built-in User model pain, easily replace parts of ACL with your own).
- [Standards] 100% promise-based APIs and async and await as first-class keywords.
- Define APIs / remote methods with OpenAPI (Swagger).
- Organize business and other logic into controllers with their own   opinionated API or generate an PersistedModel style API.
- Better routing performance (new Trie-based router).
- Plus other user-driven features. Propose your ideas on GitHub.
- Compatibility with Express middleware
- Support existing Juggler

---

- Verify input parameters acceptance - @ritch/superkhau
- [New DSL for defining APIs / Models](https://github.com/strongloop/loopback-next/issues/120) - @ritch/@superkhau

```
lang
 5 dsl GET /account/summary/{id} => AccountSummary
 6 js - first class, we gotta compile
   const loopback = require('loopback-next');
   loopback.Application
   loopback.Server
 4 tsc - first class (typescript itself)
 7 ts-node
   import * as 'loopback' from 'loopback-next'
   import {Application, Server} from 'loopback-next'
   import loopback = require('loopback-next');
gs
 6 vscode - acceptance
 4 cli - or acceptance
   3 workspace abstraction -> do after above acceptance
ext/lifecycle/phases

4 lb - help
4 lb app - create app
4 lb api - create an api from 3 simple questions

---builtin

4 lb model
4 lb datasource
4 lb repo
4 lb remote-method

---ext
7 lb ext npm|github/lb-acl-passport (custom extension)
 list of in models
7 lb acl (builtin extension)
7 lb relation

@request-extension
function aclPassp(ctx) {
   ctx.bind('allowed', () => {
       return true;
   });
}
```

- Availability (Release to NPM)
  - Release Notes
  - Roadmap/timeline
- Social
  - Call for Contributors (Blog posts)
  - The Beta
  - GA
  - Conversation with community
- Education
  - Getting Started
  - Testing Your Application
  - The State of the Request
  - Setting up Routes
              Application Logic
              Persisting Data with Respositories
              Repository Composition
              Installing Connectors
              Migration
              Extensions
                  By StrongLoop
                      Orchestrating REST and SOAP Services
                      Defining Who Can Access What
            Extensible Core
              Application
              Controller
              Context
              Decorators
              Repository
              Tools
                CLI
                Visual Studio Code extensions

- Architecture meeting topics
  - Talk about Strong-pubsub integration pub/sub - kv - sql/nosql
  - integrating an express middleware
- Open API spec 3.0 support in LoopBack-current
  - Integrate new swagger-ui that supports 3.0 spec, etc
  - How to support loopback swagger command to support OAS 3.0
  - Open API spec 3.0 support in LoopBack-current
  - [Generating OAS 3.0](https://github.com/strongloop-internal/scrum-asteroid/issues/62)
  - Blog
  - OAS 3 support in LBN

## Themes

- Replace lb-next ex with lb-ex-facade
  - Integration lb-ex-facade
  - May involve dumping ump GitHub example
    - Migration of current code to facade ex
    - force us to figure swagger connector soon
    - juggler will have to work
  - Replace lb-next ex with Facade example
- Documentation  

**Items are listed in priority order, do not shift items around without speaking to @ritch**

###### Alpha Docs

 - [ ] Initial Project Announcement
  - Goals, what we are trying to accomplish
 - [ ] Decent Readme 
 - [ ] Cleanup Wiki, remove out of date and irrelevant pages
 - [ ] Create custom sidebar
 - [ ] API Documentation
  - [ ] `Application`
  - [ ] `Server`
  - [ ] `Context`
  - [ ] decorators
 - [ ] Getting Started

###### Application
- Artifact loading
- Artifact writer
- Dependency Injection with Context
  - Define feature files
- Multiple servers
  - HTTP + HTTPS
  - Bootstrapping
  - Shutdown
- Ensure app can compile via `tsc` in addition to `ts-node`
- Make it easy to create a new context from an existing one - @bajtos
  - That way a controller can say, I want "MyContext" type, and DI/IoC framework can create/inject one from the generic "Context" instance provided by LB
  - The first step may be to create that `HttpContext` that I mentioned in a comment in one of your PRs
```
class MyContext extends Context {
  constructor(ctx) {
    super(ctx);
    // pull extra fields and store them
  }
 
  get myField() { return super.get('myField'); }
}
```

###### Coding standards

- Add [editor config](https://github.com/strongloop/loopback-next/issues/44)

###### Community
- Document feature based workflow in wiki article - @superkhau

###### Marketing
- Initial blog/announcment - @raymondfeng
  - High level from the programming model
  - Defer till next sprint (noted on Feb. 7)
- Blog post for VS Code task integration/as first-class citizen in LoopBack next - @superkhau
  - How it came about
  - The decisions that drove it
  - This should happen AFTER @raymondfeng release his blog

###### Testing
- When I run tests from VS Code, I want the assertion failures to be clickable, so that I can quickly move from the error to the source code which produced the error.
- Travis integration (is a blocker to other production grade dev such as application.js)
- Travis setup (blocked, repo needs to be public)
- Mocha/Tap/Tape benchmark spike - @bajtos
- Test watcher integration (spike) - @superkhau
- Spike on build system candidates such as gulp/webpack (gulp/webpack), take notes in wiki
- Appveyor integration/setup
- Setup Coveralls integration for continuous code coverage (maybe not?)
- Setup Codacy integration for style checks reported to GitHub pull requests (https://support.codacy.com/hc/en-us/articles/207994735-Supported-Languages, maybe not?)

###### Examples

- Come up with a e2e / real world example (@ritch)
- Implement first draft of e2e example (@ritch)
- Review e2e with @raymondfeng / @superkhau / @bajtos (@ritch)

# Timeline (dated = done)

# Sprint 30 - Prototype router plus e2e story minus Repository

- @bajtos Hello world (takes some query args) controller with minimal annotation using the prototype router, 
  - min 2 versions annotations + plain js version (see router feature file)
- @bajtos Prototype router implementation
- @ritch Create `packages/examples/code-hub` user controller
- @ritch Code-hub testing example with mocking / DI use cases
- @superkhau Refactor `Server` / `Application` to support `packages/examples/code-hub`
- @superkhau Initial impl of `@inject` (including feature files, depends on code-hub testing example)
- Make some design choices around ORM, end with design doc - @raymondfeng
- Production grade implementation of application/context - @ritch+@superkhau

## 2017-02-27
- @superkhau Landed [refactored locked bindings](https://github.com/strongloop/loopback-next/pull/76)

## 2017-02-22
- @bajtos Created detailed examples of Controllers to discuss the design before starting the implementation work.
  See https://github.com/strongloop/loopback-next/pull/69
- @superkhau Add tagged bindings

## 2017-02-21

- @superkhau Add dynamic bindings

# Sprint 29 - Application/Context

## 2017-02-20
- Finish spike on Multiple module loading - models/repositories and type inheritance. See https://github.com/strongloop/loopback-next/pull/54 - @bajtos

## 2017-02-17
- [Add "Context bindings - Unlocking bindings"](https://github.com/strongloop/loopback-next/pull/58) - @superkhau
- [Add "Context bindings - Resolving bindings"](https://github.com/strongloop/loopback-next/pull/59) - @superkhau
- [Add "Context bindings - Creating bindings"](https://github.com/strongloop/loopback-next/pull/60) - @superkhau
- [Add "Context bindings - Finding bindings"](https://github.com/strongloop/loopback-next/pull/61) - @superkhau

## 2017-02-16
- Multiple module loading and controllers/decorators. See [#54](https://github.com/strongloop/loopback-next/pull/54). - @bajtos
  - Multiple module version loading
  - Need to spike a somewhat complex app with multiple versions of the same module to see how it works
- [Add "Context bindings - Locking bindings"](https://github.com/strongloop/loopback-next/pull/56) - @superkhau

## 2017-02-15
- Fix up some failing unit test VS Code tasks - @superkhau

## 2017-02-14
- PTO - @bajtos
- Split out large feature file into smaller feature files - @superkhau

## 2017-02-13
- PTO - @bajtos
- Holiday - @superkhau

## 2017-02-10
- Feature files for bindings, router - @ritch
- Design doc for router - @ritch
- Initial implementation of Context bindings - @superkhau

## 2017-02-09
- [Update current codebase](https://github.com/strongloop/loopback-next/pull/43) to use fastest approach from test run benchmark spike - @superkhau
- Figure out how to sync miroslav/raymond into the workflow - @superkhau
  - https://github.com/strongloop/loopback-next/wiki/Workflow-considerations
  - @bajtos Feel free to edit that page with your ideas on async workflow
- Add domain model image to wiki - @ritch
- Silence root NPM test script - @superkhau
- Clean up Todo Wiki - @superkhau

## 2017-02-08
- Spike for test run benchmarks - @superkhau
- Verify @rmg's temp CI setup - @superkhau

## 2017-02-07
- Setup TSLint checks, see https://github.com/strongloop/loopback-next/pull/35 - @bajtos
- Talk to @rmg regarding temporary private Travis/cis-jenkins - @bajtos
- TSLint, especially https://palantir.github.io/tslint/rules/no-unused-expression/ - @bajtos

# Sprint 28 - Prototype

## 170206
- Create feature files for Context - @ritch+@superkhau

## 170203
- Create a prototype (strawman) implementation of context+application - @ritch+@superkhau
- Update domain model with context + req context - @ritch
- Discuss/pair program domain model - @ritch+@superkhau
- Individual (scoped) tasks for VS Code for each package - @superkhau

## 170202
- Refactor test setup - @superkhau
  - [Use LB3 setup with test/acceptance+integration+unit+support](https://github.com/strongloop/loopback-next/pull/30)
- Discuss spike outcome - @ritch+@superkhau
  - Decided to scrap inversify as we don't need all the features
  - Going to roll our own container-like structure named "context" (to prevent confusion with DI containers)
    - Very basic subset of DI/service locator-like features to manage object lifecycle (bind*/get/set/list)
- Update lerna to 2.0.0-beta.36 - @superkhau

## 170201
- Spike on inversify + application.js - @superkhau
- Make tests pass - @superkhau

## 170131
- Meeting with @ritch+@raymond on design - @superkhau
- More debates - @ritch+@superkhau

## 170130
- Create working prototype - @ritch
- Go over prototype design - @ritch+@superkhau

## 170128
- Lengthy discussion/pairing session with @ritch on artifacts and container scopes - @superkhau
  - Decided to continue thinking over the weekend and come back at it on monday
  - Debating on the current list of artifacts and how they tie together
    - Application
    - Controllers
    - Models
    - Collections
    - Services
    - Connectors

## 170127
- Write features files - @ritch+@superkhau
  - Containers
  - Repositories
  - Controllers
  - Models
- Confirm feature files with stakeholders - @ritch

## 170126
- Integrate test double library `sinon` - @superkhau
- Integrate `mocha-gherkin` sugar APIs (Feature, Scenario, Given, When, Then, And) - @superkhau
- Refactor test setup - @superkhau
- Fix importing via `baseUrl` in `tsconfig.json` - @superkhau
  - Bug in `ts-node`, doesn't work with TS's `baseUrl/path properties`
  - Got it working with 3rd party dep `tsconfig-paths`
  - See https://github.com/TypeStrong/ts-node/issues/138  

## 170125
- Landed bootstrapping feature and tests - @ritch+@superkhau
- Fix build speed via `--fast` flag for `ts-node` - @ritch+@superkhau