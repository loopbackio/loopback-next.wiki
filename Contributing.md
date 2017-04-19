- Join the team
- Guidelines

- [Package management](https://github.com/strongloop/loopback-next/wiki/Contributing#package-management)
- [Running tests](https://github.com/strongloop/loopback-next/wiki/Contributing#running-tests)

---

# Ideas / Requests

 - Ideas are great (code is better ;) - see below on how to get started)
 - Try and find an existing loopback issue before opening a new discussion

# Committing

 - [Create an issue](https://github.com/strongloop/loopback-next/issues) to discuss your refactor / feature / etc. Mention [@ritch](http://github.com/ritch)
 - Make PRs (make them small, get them reviewed)
 - All code should have tests and documentation! Details TBD
 - All code must conform to automated linting

# Package management

Regular NPM install at the package root and use lerna to install submodule dependencies.

```
npm i -D mocha
lerna bootstrap
```

*You DO NOT need to install in the submodules as Lerna figures it out for you.*

# Running tests

```shell
git clone https://github.com/strongloop/loopback-next.git
cd loopback-next
npm install
lerna bootstrap
npm run test
```

## Commands

Run all tests (unit, then integration, then acceptance) for all packages:

```shell
lerna run test
```

Run acceptance tests for all packages:

```shell
lerna run acceptance
```

Run acceptance tests for one package:

```shell
lerna run acceptance --scope loopback
```

Replace `acceptance` with `integration` or `unit` accordingly.