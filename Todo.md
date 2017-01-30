- [ ] ci.appveyor integ
- [ ] ci.appveyor setup
- [ ] impl the feature files
- [ ] spike on build system candidates such as gulp/webpack (gulp/webpack), take notes in wiki
- [ ] ci.travis integ
- [ ] ci.travis setup (blocked, repo needs to be public)
- [ ] test watcher integ (spike)
- [ ] impl container feature
- [ ] tslint integ
- [ ] individual black-box/white-box tasks for vscode for each package/cross package
- [ ] setup Coveralls integration for continuous code coverage (maybe not?)
- [ ] setup Codacy integration for style checks reported to GitHub pull requests (https://support.codacy.com/hc/en-us/articles/207994735-Supported-Languages, maybe not?)

## Sprint 28

# 170128

- Lengthy discussion/pairing session with Ritch on artifacts and container scopes
  - Decided to continue thinking over the weekend and come back at it on monday
  - Debating on the current list of artifacts and how they tie together
    - Application
    - Controllers
    - Models
    - Collections
    - Services
    - Connectors

# 170127
- [ ] Write features files -- Ritchie
- containers
- repositories
- controllers
- models
- [ ] confirm feature files with stakeholders -- Ritchie

# 170126
- [x] integ test double library (sinon) -- Simon
- [x] integ mocha-gherkin sugar APIs (Feature, Scenario, Given, When, Then, And) -- Simon
- [x] refac test setup
- [x] fix importing via `baseUrl` in `tsconfig.json` -- Simon
- bug in `ts-node`, doesn't work with TS's `baseUrl/path properties`
- got it working with 3rd party dep `tsconfig-paths`
- see https://github.com/TypeStrong/ts-node/issues/138  

# 170125
- [x] landed bootstrapping feature + tests -- Ritchie/Simon
- [x] fix build speed via --fast flag for ts-node -- Ritchie/Simon