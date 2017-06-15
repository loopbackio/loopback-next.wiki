### Official documentation

- [Quick start](https://github.com/strongloop/loopback-next/wiki/Hello-World)
- [[Take the tutorial]]

Getting started
- app dev
  - design + function concerns
    HELLOW
    - design the api (rest mapping, signature, data model)
    - connect the design with the impl
      - top down (introduce the notion of an api spec up front) - swagger
        - map operations to node.js impls
      - bottom up (start at controller)
    HELLOW
    - impl of business logic
      - juggler + connectors for interactions OOB CRUD
      - integration tier
        - top down
          - establish your vocab in models (lb model)
          - migration (migration the model def from lb into db)
        - bottom up
          - something exists (third party api, db, soap webservices)
          - discovery
          - introspect db schema/wsdl (reflect the knowledge)
   - non-functional concerns (security, rate limiting)
     - components (@auth, @role, etc)
       - legacy dbs, custom logging, etc
     - sequences
       - customize the req/res lifecycle

// controller
//@path('/hello')
class HelloWorld {
  @get('/world')
  hello(@query('name') name: string): string {
    return `Hello ${name}`;
  }
}

// persistence (model + repo)
class Todo {
}
Repository concept
Service integration concept

- ext dev
- platform dev

Getting started
- [[Overview]]
- [[Installation]]
- [[Hello World]]
- [[Sequence]]
- [[Decorators]]
- [[Using Components]]
- [[Controllers]]
- [[Routes]]
- [[Repository]]
- [[Model]]
- [[DataSources]]
- [[Databases]]
- [[Calling other APIs and Web Services]]
- [[Writing Components]]
- [[Testing Your Application]]

In-depth guide
- [[Sequence (Advanced)]]
- [[Testing Your Application (Advanced)]]

References
- [[FAQ]]
- [[Tutorials and Examples]]
- [[Upcoming releases]]

Contributing
- [[Contributing]]