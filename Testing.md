- [Architecture](https://github.com/strongloop/loopback-next/wiki/Testing#architecture)
- [Infrastructure](https://github.com/strongloop/loopback-next/wiki/Testing#infrastructure)

# Architecture

Test types (acceptance, functional, integration, unit, etc) are always ambiguous categories and what falls under what always ends up being different depending on who you're speaking to. To simplify the organization for developer scalability reasons, we structure the `test` directory into two directories: `test/black-box` and `test/white-box` which are unambiguous.

- Black box: when you don't care about the internals -- testing written outside-in
- White box: when you care about the internals -- tests written inside-out

## Interface

To make the intent obvious, we write tests for `black-box/white-box` using different testing interfaces:

- [x] Use TDD interface (suite/suiteSetup/setup/test/teardown/suiteTeardown) for white-box testing
- [x] Use BDD interface (describe/context/before/beforeEach/it/after/afterEach) for black-box testing

## Runner

- [x] mocha
- TDD interface for black-box tests
- BDD interface for white-box tests
- [ ] cucumber - rejected
- Too alpha (documentation not updated to latest version, not enough examples/real world usage for latest version etc)
- Extra complexity in hooking up feature files to step definition feels is WOT, we really just need flushed out requirements up front
- Keep the concept of feature files (user stories with scenarios up front), but simply write our tests in mocha instead (flush requirements in feature files, but skip the wiring to step defs and manually write tests using BDD interface provided in mocha)
- Keep feature files alongside tests (organized into the same dirs for reference)
- [x] mocha-gherkin
- Simple, works great
- 1 star, someone's side project
- May end up creating our own, but for now this is good enough
- May end up creating a reverse feature file generator to print out features for stakeholder discussions (might be able to do this is .only flags and io redirection to flat files with the current lib)
- Keep using to flush what we require from a bdd lib/runner

## Assertion Library

- [x] chai
- [x] dirty-chai
- [ ] chai-as-promised

## Linter

- [?] eslint
- [?] tslint

# Infrastructure

- [?] Travis for Mac/Linux
- [?] AppVeyor for Windows

Both free for open source projects. Best to use since they are freely scalable and do not require a CI team to maintain for us (we need to build expertise in our own CI system). In addition, the infrastructure settings can be configured from simple manifests that are version controlled along with the project (ie. travis.yml, etc).

## Edge cases

Of course we will need some servers for cases where travis alone is not enough. We should dogfood bluemix (and possibly the tools to help us deploy to bluemix to scaffold cloud instances in those cases) and set up our own managed servers.