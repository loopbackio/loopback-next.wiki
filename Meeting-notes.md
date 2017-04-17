# Sprint 34 - 2016 April 20

# Sprint 33 - 2016 April 13 - Next

Topics:

- Event-driven vs cascading style for extensible for core/component registration*

Action items: 

- Build out authentication middleware

---

Todos authentication package

- how do we build our own ecosystem that is comparible to express/koa MW ecosystem without MW
  - build up a pipeline with a chain of actions, end chain with router figuring out which controller/method to invoke
  - lifecycle hook points 
  - koa interop
  - express interop
  - agree on signature for koa/middleware
- all the component constructs that need register