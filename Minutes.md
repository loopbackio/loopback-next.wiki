# Sprint 34 - 2016 April 20 - Next TBD
Agenda
- Item 1

Minutes
- Item 1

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