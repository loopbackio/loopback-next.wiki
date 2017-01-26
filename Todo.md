- [ ] Implement the feature files
- [ ] Spike on build system candidates
- Output is wiki page for thoughts, reasoning candidates

## Sprint 28

#170126
- [x] Integrate test double library (sinon) -- Simon
- [x] Integreate mocha-gherkin sugar APIs (Feature, Scenario, Given, When, Then, etc) -- Simon
- [x] Reorganize test setup
- [x] Fix importing via `baseUrl` in `tsconfig.json` -- Simon
- Fix tsconfig inheritance + baseUrl settings
- Bug in `ts-node`, doesn't work with TS's `baseUrl/path properties`, see https://github.com/TypeStrong/ts-node/issues/138
  - Got it working 3rd party dep `tsconfig-paths`
- [ ] Write features files -- Ritchie
- containers
- repositories
- controllers
- models
- [ ] Confirm feature files with everyone (ie. Raymond/stakeholders) -- Ritchie

#170125
- [x] Landed bootstrapping feature + tests -- Ritchie/Simon
- [x] Fix build speed via --fast flag for ts-node -- Ritchie/Simon