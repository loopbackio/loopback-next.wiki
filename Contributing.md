# Join the team

Leave a message at https://github.com/strongloop/loopback-next/issues/110.

# Current list of contributors

- @ritch
- @superkhau
- @raymondfeng
- @bajtos
- @deepakrkris
- @crandmck
- @mpatsute
- @rashmihunt
- @siddhipai 
- @jannyHou
- @davidcheung
- @loay
- @0candy
- @kjdelisle
- @jonathan-casarrubias 
- @doublemarked
- @karthicktv 
- @carlosroec
- @jcurlier 
- @jesperbruunhansen
- @rajivramv
- @jonathanfoster

See https://github.com/strongloop/loopback-next/issues/110#issuecomment-295336980

# Guidelines

- Ideas are great (code is better ;) - see below on how to get started)
- Try and find an existing loopback issue before opening a new discussion

## Committing

- [Create an issue](https://github.com/strongloop/loopback-next/issues) to discuss your refactor / feature / etc. Mention [@ritch](http://github.com/ritch)
- Make PRs (make them small, get them reviewed)
- All code should have tests and documentation! Details TBD
- All code must conform to automated linting
- All commit messages must conform to commit message guidelines below

### Commit Message Guidelines
We follow the [Conventional Commit](https://conventionalcommits.org/) style for our commit messages. This leads to readable commit messages that are easy to follow in the project history. These guidelines also allow us to automatically generate individual CHANGELOG's for each package.

#### Format
Each commit message consists of a **header**, an optional **body** and an optional **footer**. The header has a special format that includes a **type**, an optional **scope** and a **description**:
```
<type>(<optional scope>): <description>
<BLANK LINE>
<optional body>
<BLANK LINE>
<optional footer>
```
The **header** is required. Any line of the commit message cannot be longer 100 characters! This allows the message to be easier to read on GitHub as well as in various git tools.

#### Type
Type is required and can be one of the following values:
- **feat** :     A new feature
- **fix** :      A bug fix
- **docs**:      Documentation only changes
- **style**:     Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc.)
- **refactor**:  A code change that neither fixes a bug nor adds a feature
- **perf**:      A code change that improves performance
- **test**:      Adding missing tests or correcting existing tests
- **build**:     Changes that afffect the build system or external dependencies (example scopes: gulp, broccoli, npm)
- **ci**:        Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
- **chore**:     Other changes that don't modify src or test files
- **revert**:    Reverts a previous commit

#### Scope
Scope must be in brackets and can take on the value of any package that was modified. Scope is optional but preferred.

*Note:* If multiple packages are affected by a PR, don't list the scopes as the commit linter currently only supports only one scope being listed at most. The `CHANGELOG` for each affected package will still show the commit. _Commit linter will be updated to allow listing of multiple affected scopes. Issue [#581](https://github.com/strongloop/loopback-next/issues/581)_

#### Description
A succinct description of the change written in present-imperative tense. Paragraphs or bullet points are ok (must not exceed 100 characters per line). Typically a hyphen or asterisk is used for the bullet, followed by a single space, with blank lines in between, but conventions vary here.

Examples of present-imperative tense:
- 'Fix bug' instead of 'Fixed bug' or 'Fixes bug'
- 'Change' instead of 'Changed' or 'Changes'

#### Footer
The footer should contain any information about Breaking Changes and is also the place to [reference GitHub issues that this commit Closes](https://help.github.com/articles/closing-issues-using-keywords/).

### Tools to help generate a commit message
This repository has [commitizen](https://github.com/commitizen/cz-cli) support enabled. Commitizen can help you
generate your commit messages automatically. You must install it globally as
follows: 
```
npm i -g commitizen
```

And to use it, simply call `git cz` instead of `git commit`. The tool will help you generate a commit message that follows the above guidelines. 

## Package management

Regular NPM install at the package root and use lerna to install submodule dependencies.

```
npm i -D mocha
lerna bootstrap
```

*You DO NOT need to install in the submodules as Lerna figures it out for you.*

## Running tests

```shell
git clone https://github.com/strongloop/loopback-next.git
cd loopback-next
npm install
lerna bootstrap
npm run test
```

### Commands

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