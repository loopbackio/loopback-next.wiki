App dev XP - ritch/superkhau/bajtos
Extension dev XP - raymond/bajtos/ritch

*Installation
 Publishing
   Extension dev XP
     Decomposed router
       writing middleware + bindings + flow control
       how do you contribute an extension
         + blog
     acceptance
     debugging

This is a staging ground for feature files.

## Applications

 - No more boot scripts (providers)
 - Application States
  - cold
  - defining dependencies
  - starting
  - listening
  - crashing
  - crashed
  - stopped

## Controllers

## Dependencies

 - Value providers instead of boot scripts / no app

## Context

## Collections

 - Stand alone use
 - Simple collection + controller binding

## Models

 - Define data structure with JSON schema

## Data Sources

 - Named connection pools
 - Connector binding

## REST Endpoints

 - Describing endpoint to controller binding with OpenAPI 3 syntax + semantics

## Open API Generation

 - Generating tooling friendly Open API Specifications

## Workspace

 - Structurally agnostic
 - YAML Support
 - $ref Support / compose files how you like

## Docs

 - Framework api documentation generation
 - Application api documentation generation
 - API Explorer
 - Model Relationship diagram generation

---

# Sprint 33 - 2016 April 13
Agenda
- Strong-pubsub integration pub/sub - kv - sql/nosql
- Integrating an express middleware
- Open API spec 3.0 support in LoopBack-current
  - Integrate new swagger-ui that supports 3.0 spec, etc
  - How to support loopback swagger command to support OAS 3.0
  - Open API spec 3.0 support in LoopBack-current
  - [Generating OAS 3.0](https://github.com/strongloop-internal/scrum-asteroid/issues/62)
  - Blog
  - OAS 3 support in LBN
- Project templates, CLI tooling for adding new entities (at minimum: add a new Controller)
  1. A CLI command to create a new lb-next project. After it finishes, one can run `node .` (or `ts-node .`) to start the server.
  2. A CLI command to add a new Controller to the project

- When code-generating a new controller for a persisted model, code generate all the endpoint methods for you including swagger, so that when you go to step 2 to customize your rest API, delete those methods from your generated code, edit/do what you want

# Sprint 34 - 2016 April 20
# Sprint 33 - 2016 April 13 - Next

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
- CI
  - General - Make sure all repos have Travis and AppVeyor (Not so critical as we still cis-jenkins ATM)
  - Loopback-Next needs to be open have CI configured ASAP (Critical)
- Transpilation pipelines (beginning of GS1)
  - Relying too much on ts-node
  - Already finding bugs that might bite us in the future
    - ie. require('testlab') versus require('@loopback/testlab')
  - tests should be testing real shipped code, not ts-node code
- Start publishing loopback-next packages to npmjs.org as `-alpha.X` versions
  - Just an idea to consider: `@loopback/next` as the top-level package people will `require()`. When we get closer to beta/RC status, we can switch the name to `loopback` if desired. This will also allow us to release a new major version from LB 3.x code line if needed.
- Loading artifacts/entities into app/IoC container automatically based on LoopBack project conventions (e.g. `controllers/*.spec.yaml` and `controllers/*.{ts,js}`).
- Repo(s) for governance and meeting minutes (github.com/loopback-next) -- repos based on groups of people maintaining the changes/FAs/squads, etc
- [ ] CI (@bajtos confirm with @ritch) -- MUST BECAUSE IS PUBLIC SOON, NEED TO VERIFY CONTRIBUTIONS
- [ ] Transpilation + modify test infrastructure to run against production (transpiled) code - @bajtos
- [ ] NPM publish - @bajtos
- [ ] [Decomposing Router](https://github.com/strongloop/loopback-next/issues/113) - @bajtos
  - [ ] Sync up with @bajtos to go over no Router/Context-first (ASAP, weds, apr 12) - @ritch
- [ ] Acceptance for validate input parameters - @bajtos
  - [ ] [Validate input parameters](https://github.com/strongloop/loopback-next/issues/118) - @bajtos
- [ ] [First cut of Juggler integration](https://github.com/strongloop-internal/scrum-asteroid/issues/76)
- [ ] Support authorization via pluggable authorization @ritch/@superkhau
  - Should be able to customize our ACL system
  - Example of testing the user-defined AAA
- [ ] [Speedy router](https://github.com/strongloop/loopback-next/issues/98)


Minutes
- N/A

# Sprint 34 - 2016 April 20

# Sprint 33 - 2016 April 13 - Next

Topics:

- Event-driven vs cascading style for extensible for core/component registration*

Action items: 

- Build out authentication middleware

---

Todos authentication package

- how do we build our own ecosystem that is comparible to express/koa MW ecosystem without MW
  - build up a pipeline with a chain of actions, end chain with router figuring out which controller/method to invoke
  - lifecycle hook points 
  - koa interop
  - express interop
  - agree on signature for koa/middleware
- all the component constructs that need register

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