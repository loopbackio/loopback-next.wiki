- [Architecture](https://github.com/strongloop/loopback-next/wiki/Testing#architecture)
- [Development](https://github.com/strongloop/loopback-next/wiki/Testing#development)
- [Infrastructure](https://github.com/strongloop/loopback-next/wiki/Testing#infrastructure)

Legend:

- [x] = Decided
- [?] = Undecided

# Principles

- When given a choice, choose the path that reduces barrier to entry
- Tests are easy to find (organized in a logical fashion that makes it easy for anyone to understand without having to refer to any form of documentation)
- Layout is consistent across all LoopBack-related packages (no individual nuances between packages unless absolutely necessary)
- Enforce best practices from the start and beyond (do not let code land that messes up test dir structure/layout, refactor ASAP for edge cases)

# Architecture

- `test/acceptance` in each package for acceptance tests
- `test/integration` in each package for integration tests
- `test/unit` in each package for unit tests

> How we organize the subdirs will be clearly documented later, still working it out through discussions.

## Language

- [x] `typescript` (all test files end with `.ts`)
- [x] `ts-node` (to support JIT compilation for development)

## Interface

- [x] `mocha`'s BDD (`describe`, `context`, `it`, etc)
- [x] `chai`'s BDD (`expect`)

## Runner

- [x] `mocha`

## Assertion Library

- [x] `chai`
- [x] `dirty-chai`
- [ ] `chai-as-promised`

# Development

## Coding standards

- [?] editorconfig
- [?] ESLint
- [?] TSLint

## IDE

- [x] VS Code as first-class citizen
- Common tasks(.json) set up OOB and with repo source code so users can simply clone and get the same experience
  - `task run install dependencies`
  - `task run install loopback|* dependencies`
  - `task run tests`
  - `task run loopback|* tests`
  - `task remove dependencies`
  - Each of the above are mapped to lerna commands

# Infrastructure

- [?] Travis for Mac/Linux
- [?] AppVeyor for Windows

Both free for open source projects. Best to use since they are freely scalable and do not require a CI team to maintain for us (we need to build expertise in our own CI system). In addition, the infrastructure settings can be configured from simple manifests that are version controlled along with the project (ie. travis.yml, etc).

## Edge cases

Of course we will need some servers for cases where travis alone is not enough. We should dogfood bluemix (and possibly the tools to help us deploy to bluemix to scaffold cloud instances in those cases) and set up our own managed servers.