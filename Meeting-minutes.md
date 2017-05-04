# Sprint 36 - 2017/05/04
Blog 1
- Go through all comments and address in another commit @ritch @superkhau
- Do another review (last chance) @everyone
- Build AT for 3 stories @superkhau (@ritch will review)
- Mon, we break down those epics (given AT) into half sprint for next week @superkhau
- A/B test the component contract (start with AppConnect team) @raymond @ritch @rob
- Middleware vs your component proposal blog (interim blog post -- here is auth in LBn tut, later about this) @deepak/@rashmi
- Start design work on ACL @ritch @raymond @superkhau @miroslav @eric (from community)

# Sprint 35 - 2017/04/27
Agenda
- Router/Swagger router
- Authentication package

Minutes
- Decompose router in separate concerns (routing decision, parsing of http payload, invokation, marshalling -- map response back into the http tier)
- Router has no hook point for @authenticate
- Land per-request context PR (landed already)
- The ability to control whether a method is called or reject with the current router
- For binding resolution we should have the possibily to make that optional (hint to not throw when hinted as optional)
- Need to add @inject support `toDynamicValue`

# Sprint 34 - 2017/04/25
Agenda
- Classical middleware
- Async ctx.get
- Optimized @inject

Minutes
- Classical middleware (Decomposed router epic)
  - Port of the user model to LBn with a composition of a user MW and global MW class (new Epic @ritch)
- Async ctx.get (in some issue already)
  - TLDR; Async by default but allowed advanced users to get sync behaviour
  ```
  const binding = ctx.findById('b')
  binding.isSync()   // true when bound to a value synchronously
  binding.getSync()  // returns value direct
  ctx.getSync()      // throws unless sync
  ctx.get()          // get the promise
  ```
  - Optimize inject to use getSync for you.

---

- How to compose the chain of action
  - Must be able to define actions at 5 levels (global/app+controller levels)
  - Must be able to compose or chain together
  - Must be able to customize (vs current style, which is not as flexible)
- Figure out answers in subsequent meeting for:
  - [ ] We need agreement on architecture and terminology
  - [ ] We need agreement on the routing resolution/middleware construct
  - [ ] How to compose the chain of action
    - Event registration
    - Cascading (Koa MW/Interceptors, go to next, come back)
    - One way (Express MW, do pass forget)
  - [ ] We need agreement on prioritizing enterprise vs open-source terminology (ie. MW vs Interceptor)