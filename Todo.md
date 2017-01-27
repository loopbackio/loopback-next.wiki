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

## Sprint 28

#170127
- [ ] Write features files -- Ritchie
- containers
- repositories
- controllers
- models
- [ ] Confirm feature files with everyone (ie. Raymond/stakeholders) -- Ritchie

#170126
- [x] Integrate test double library (sinon) -- Simon
- [x] Integreate mocha-gherkin sugar APIs (Feature, Scenario, Given, When, Then, And) -- Simon
- [x] Reorganize test setup
- [x] Fix importing via `baseUrl` in `tsconfig.json` -- Simon
- Fix tsconfig inheritance + baseUrl settings
- Bug in `ts-node`, doesn't work with TS's `baseUrl/path properties`, see https://github.com/TypeStrong/ts-node/issues/138
  - Got it working 3rd party dep `tsconfig-paths`

#170125
- [x] Landed bootstrapping feature + tests -- Ritchie/Simon
- [x] Fix build speed via --fast flag for ts-node -- Ritchie/Simon