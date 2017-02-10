**Items are listed in priority order, do not shift items around without speaking to @ritch**

###### Application
- [ ] Artifact loading
- [ ] Artifact writer
- [ ] Multiple servers
- HTTP + HTTPS
- Bootstrapping
- Shutdown
- [ ] Ensure app can compile via tsc in addition to ts-node

###### Coding standards

- Add [editor config](https://github.com/strongloop/loopback-next/issues/44)

###### Community
- [ ] Document feature based workflow in wiki article -- @superkhau

###### Marketing
- [ ] Initial blog/announcment -- @raymondfeng
- High level from the programming model
- Defer till next sprint (noted on Feb. 7)
- [ ] Blog post for VS Code task integration/as first-class citizen in LoopBack next -- @superkhau
  - This should happen AFTER @raymondfeng release his blog

###### Testing
- [ ] When I run tests from VS Code, I want the assertion failures to be clickable, so that I can quickly move from the error to the source code which produced the error.
- [ ] Travis integration (is a blocker to other production grade dev such as application.js)
- [ ] Travis setup (blocked, repo needs to be public)
- [ ] Mocha/Tap/Tape benchmark spike - @bajtos
- [ ] Test watcher integration (spike) - @superkhau
- [ ] Spike on build system candidates such as gulp/webpack (gulp/webpack), take notes in wiki
- [ ] Appveyor integration/setup
- [ ] Setup Coveralls integration for continuous code coverage (maybe not?)
- [ ] Setup Codacy integration for style checks reported to GitHub pull requests (https://support.codacy.com/hc/en-us/articles/207994735-Supported-Languages, maybe not?)

---

# Sprint 29 - Application/Context
- Multiple module version loading -- @bajtos
  - Need to spike a somewhat complex app with multiple versions of the same module to see how it works
- Context bindings -- @ritch+superkhau
- Routing/controllers -- @bajtos
- Make some design choices around ORM, end with design doc -- @raymondfeng
- Production grade implementation of application/context -- @ritch+superkhau

## 2017-02-10
- [Update current codebase](https://github.com/strongloop/loopback-next/pull/43) to use fastest approach from test run benchmark spike - @superkhau
- Figure out how to sync miroslav/raymond into the workflow -- @superkhau
  - https://github.com/strongloop/loopback-next/wiki/Workflow-considerations
  - @bajtos Feel free to edit that page with your ideas on async workflow
- Add domain model image to wiki -- @ritch

## 2017-02-09
- Spike for test run benchmarks - @superkhau
- Verify @rmg's temp CI setup - @superkhau

## 2017-02-08
- Setup TSLint checks, see https://github.com/strongloop/loopback-next/pull/35 - @bajtos
- Talk to @rmg regarding temporary private Travis/cis-jenkins - @bajtos
- TSLint, especially https://palantir.github.io/tslint/rules/no-unused-expression/ - @bajtos

# Sprint 28 - Prototype

## 170206
- [x] Create feature files for Context - @ritch+@superkhau

## 170203
- [x] Create a prototype (strawman) implementation of context+application - @ritch+@superkhau
- [x] Update domain model with context + req context - @ritch
- [x] Discuss/pair program domain model - @ritch+@superkhau
- [x] Individual (scoped) tasks for VS Code for each package - @superkhau

## 170202
- [x] Refactor test setup - @superkhau
  - [x] Convert current setup to LB3 setup with test/acceptance+integration+unit+support
  - https://github.com/strongloop/loopback-next/pull/30
- [x] Discuss spike outcome - @ritch+@superkhau
  - Decided to scrap inversify as we don't need all the features
  - Going to roll our own container-like structure named "context" (to prevent confusion with DI containers)
    - Very basic subset of DI/service locator-like features to manage object lifecycle (bind*/get/set/list)
- [x] Update lerna to 2.0.0-beta.36 - @superkhau

## 170201
- Spike on inversify + application.js - @superkhau
- Make tests pass - @superkhau

## 170131
- Meeting with @ritch+@raymond on design - @superkhau
- More debates - @ritch+@superkhau

## 170130
- [x] Create working prototype - @ritch
- [x] Go over prototype design - @ritch+@superkhau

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
- [x] Write features files - @ritch+@superkhau
- Containers
- Repositories
- Controllers
- Models
- [x] Confirm feature files with stakeholders - @ritch

## 170126
- [x] Integrate test double library `sinon` - @superkhau
- [x] Integrate `mocha-gherkin` sugar APIs (Feature, Scenario, Given, When, Then, And) - @superkhau
- [x] Refactor test setup - @superkhau
- [x] Fix importing via `baseUrl` in `tsconfig.json` - @superkhau
- Bug in `ts-node`, doesn't work with TS's `baseUrl/path properties`
- Got it working with 3rd party dep `tsconfig-paths`
- See https://github.com/TypeStrong/ts-node/issues/138  

## 170125
- [x] Landed bootstrapping feature and tests - @ritch+@superkhau
- [x] Fix build speed via `--fast` flag for `ts-node` - @ritch+@superkhau

# Sprint 27 - Inception