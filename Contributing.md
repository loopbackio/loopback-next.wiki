- [Package management](https://github.com/strongloop/loopback-next/wiki/Contributing#package-management)
- [Running tests](https://github.com/strongloop/loopback-next/wiki/Contributing#running-tests)

---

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