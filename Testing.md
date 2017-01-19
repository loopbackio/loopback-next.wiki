# Architecture

Test types (acceptance, functional, integration, unit, etc) are always ambiguous categories and what falls under what always ends up being different depending on who you're speaking to. To simplify the organization for developer scalability reasons, we structure the `test` directory into two directories: `test/black-box` and `test/white-box` which are unambiguous.

- Black box: when you care about the internals -- tests written inside-out
- White box: when you don't care about the internals -- testing written outside-in

## Interface

- :checkered_flag: Use TDD interface (suite/suiteSetup/setup/test/teardown/suiteTeardown) for black-box testing ?
- :checkered_flag: Use BDD interface (describe/context/before/beforeEach/it/after/afterEach) for white-box testing ?

## Runner

- :checkered_flag: mocha

## Assertion Library

- :checkered_flag: chai
- :checkered_flag: dirty-chai

## Linter

- ? eslint
- ? tslint

# Infrastructure

- Travis for Mac/Linux
- AppVeyor for Windows

Both free for open source projects. Best to use since they are freely scalable and do not require a CI team to maintain for us. In addition, the infrastructure settings can be configured from simple manifests that are version controlled along with the project (ie. travis.yml, etc).