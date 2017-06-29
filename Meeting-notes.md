# Jun 29, 2017
- Unblock @bajtos on findRoute design issues (parsing pathParams + route are coupled)
  - Discussed whether to decompose findRoute, ended up with passing in ParsedRequest into the sequence (parsing earlier on to normalize the request input
  - See https://github.com/strongloop/loopback-next/issues/400#issuecomment-312016873
- Unblocked @mahesh on when to run api doc generation (prepublish instead of in build)

# June 01, 2017
- Went over @bajtos's sequence design, LGTM
- Raymond went over the possibility of autogenerating sequence based on contextual info + metadata provided by user in the controller by using a graph/table to determine the dependencies required to build up the sequence
- Discussed some issues with code coverage reporting results, @bajtos is on it
- Try to land @bajtos's PR to move forward

# May 09, 2017
- Independent versioning instead of 4.0.0-alpha.X (ie. @loopback testlab 0.1.0 for example)

# May 04, 2017
- Go through all comments and address in another commit @ritch @superkhau
- Do another review (last chance) @everyone
- Build acceptance tests (AT) for 3 stories @superkhau (@ritch will review)
- Mon, we break down those epics (given AT) into half sprint for next week @superkhau
- A/B test the component contract (start with AppConnect team) @raymond @ritch @rob
- Middleware vs your component proposal blog (interim blog post -- here is auth in LBn tut, later about this) @deepak/@rashmi
- Start design work on ACL @ritch @raymondfeng @superkhau @miroslav @eric (from community)

# April 27, 2017
- Router/Swagger router
- Authentication package
- Decompose router in separate concerns (routing decision, parsing of http payload, invokation, marshalling -- map response back into the http tier)
- Router has no hook point for @authenticate
- Land per-request context PR (landed already)
- The ability to control whether a method is called or reject with the current router
- For binding resolution we should have the possibily to make that optional (hint to not throw when hinted as optional)
- Need to add @inject support `toDynamicValue`

# April 25, 2017
- Classical middleware
- Async ctx.get
- Optimized @inject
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