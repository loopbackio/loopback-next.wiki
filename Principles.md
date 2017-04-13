- [x] Decided
- [ ] Undecided

---

# Project level
- [x] Code over debates
  - Less talk, more code early on
  - Discuss after trying out a concept
- [x] Facts first
  - Do not bother debating without knowing the facts
  - Get the facts first (ie. like benchmarks for example), then debate over the results of the findings
- [x] Community/Contributor-first
  - Reduce barrier to entry
  - Choose end-user UX over other considerations when possible
- [ ] We only focus on APIs
  - No SPAs, etc.

# Coding level
- [ ] No coding style/preferences, only rules that can be enforced via automation should be respected
- [ ] Linear Git history
  - Squash all commits before landing on master so we don't get extra merge commits
- [ ] Use a similar convention to another large project (ie. Mircrosoft, Angular, etc)
  - Intentional small committee of 3 people for final decision for TSLint configs to prevent long debates
- [ ] No classes unless necessary
  - No useless wrapper classes just to make things work
- [ ] Promote compile time errors over run time errors when possible
- Separate the IOC complexity from the simple parser, router behavior
- Everything the router / parser outputs should be bind-able
- `ctx` complexity should not prevent simple debugging / code navigation